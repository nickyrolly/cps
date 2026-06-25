# CPS — Centralized Payment Service
### System Design & Foundation Document
**Version**: 0.1 (Pre-Implementation)
**Last Updated**: 2026-06-25
**Owner**: Tech Lead — Growth Engineering

---

## 1. Background & Problem Statement

### Kondisi Saat Ini (As-Is)

Setiap internal service (order-service, subscription-service, dll) melakukan integrasi langsung ke payment provider secara masing-masing:

```
order-service ──────────────────────► Paylabs
subscription-service ───────────────► Paylabs
[service lain] ─────────────────────► Midtrans
```

**Masalah yang ditimbulkan:**
- **Duplikasi integrasi** — setiap service mengimplementasikan logika yang sama (signature, retry, error handling)
- **Tidak ada centralized audit trail** — sulit melacak history transaksi secara end-to-end
- **High maintenance cost** — perubahan di sisi provider (API update, credential rotation) harus dilakukan di banyak tempat
- **Tidak ada standar notifikasi** — setiap service handle callback dari provider dengan cara berbeda
- **Sulit scaling** — tidak ada single point untuk monitoring & alerting transaksi

### Solusi yang Diinginkan (To-Be)

Satu service terpusat yang menjadi **single point of integration** ke payment provider:

```
order-service ──────────────────────►
                                      CPS ──────────────────────► Paylabs
[internal service N] ───────────────►
```

---

## 2. Goals & Non-Goals

### Goals (In Scope)
- ✅ Menyediakan single API untuk internal service melakukan payment request
- ✅ Menangani callback dari Paylabs (QRIS & VA)
- ✅ Meneruskan notifikasi payment status ke internal service via NSQ
- ✅ Retry otomatis dengan circuit breaker (max 3 attempts)
- ✅ Dead Letter Queue (DLQ) untuk failed notifications
- ✅ Recovery job (DLQ Cron) yang berjalan tengah malam
- ✅ Centralized audit trail untuk seluruh transaksi
- ✅ Provider-agnostic design (mudah tambah Midtrans di masa depan)
- ✅ Observability via Prometheus

### Non-Goals (Out of Scope — v1)
- ❌ Reconciliation dengan Paylabs (tidak ada mekanisme rekonsiliasi)
- ❌ Support Midtrans (direncanakan masa depan)
- ❌ Support service selain order-service
- ❌ Refund flow
- ❌ Alerting (Slack, PagerDuty, dll)
- ❌ Payment method selain VA & QRIS

---

## 3. Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Internal Services                            │
│                         (order-service)                             │
└───────────────────────────────┬─────────────────────────────────────┘
                                │ REST (API Key auth)
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          Backend API                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │   Checkout   │  │  Tx Status   │  │  Callback Handler        │  │
│  │   Endpoint   │  │  Endpoint    │  │  (QRIS / VA SNAP)        │  │
│  └──────┬───────┘  └──────────────┘  └──────────────┬───────────┘  │
│         │                                            │              │
│         ▼                                            ▼              │
│  ┌──────────────┐                          ┌────────────────────┐   │
│  │   Paylabs    │                          │    NSQ Producer    │   │
│  │   Client     │                          │                    │   │
│  └──────┬───────┘                          └────────┬───────────┘   │
│         │                                           │               │
└─────────┼───────────────────────────────────────────┼───────────────┘
          │                                           │
          ▼                                           ▼
    ┌──────────┐                              ┌──────────────┐
    │  Paylabs │                              │     NSQ      │
    │  (VA /   │                              │   (Queue)    │
    │   QRIS)  │                              └──────┬───────┘
    └──────────┘                                     │
                                                     ▼
                                    ┌─────────────────────────────────┐
                                    │         Worker Service          │
                                    │  ┌────────────────────────────┐ │
                                    │  │  NSQ Consumer              │ │
                                    │  │  - Circuit Breaker (3x)    │ │
                                    │  │  - Notify order-service    │ │
                                    │  │  - DLQ on failure          │ │
                                    │  └────────────────────────────┘ │
                                    └─────────────────────────────────┘
                                                     │ Failed after 3x
                                                     ▼
                                    ┌─────────────────────────────────┐
                                    │         DLQ Consumer            │
                                    │  (cron @ midnight)              │
                                    │  - Re-trigger failed messages   │
                                    └─────────────────────────────────┘
```

### Komponen

| Komponen | Deskripsi | Repository |
|---|---|---|
| **backend-api** | API server utama, terima request dari internal service & callback dari Paylabs | `cps/backend-api` |
| **worker-service** | NSQ consumer, forward notifikasi ke internal service, handle retry | `cps/worker-service` |
| **dlq-consumer-service** | Cron job recovery, jalankan ulang pesan yang masuk DLQ | `cps/dlq-consumer-service` |

---

## 4. Transaction Lifecycle

### State Machine

```
                         ┌─────────────┐
                         │             │
                  ───────►   PENDING   │
                         │             │
                         └──────┬──────┘
                                │
              ┌─────────────────┼──────────────────────┐
              │                 │                      │
    Callback: processing  Callback: suspect      (expiry_time
    (payment in progress) (anomaly detected)      terlampaui)
              │                 │                      │
              ▼                 ▼                      │
     ┌──────────────┐   ┌─────────────┐               │
     │              │   │             │                │
     │  ON_PROCESS  │   │   SUSPECT   │        ┌──────▼──────┐
     │              │   │             │        │             │
     └──────┬───────┘   └──────┬──────┘        │   EXPIRED   │
            │                  │               │  (derived,  │
     Callback: paid            │               │  not in DB) │
            │                  ▼               └─────────────┘
            │      ┌───────────────────────┐
            │      │  Paylabs Verification │
            │      │       API Check       │
            │      └──────────┬────────────┘
            │                 │
            │      ┌──────────┴────────────┐
            │      │                       │
            │  Tx found & paid         Tx not found
            │  di Paylabs              / not paid
            │      │                       │
            ▼      ▼                       ▼
     ┌──────────┐                    ┌──────────┐
     │          │                    │          │
     │   PAID   │                    │  FAILED  │
     │          │                    │          │
     └──────────┘                    └──────────┘
```

| Konstanta | Nilai String | Disimpan ke DB | Trigger | Keterangan |
|---|---|---|---|---|
| `StatusPending` / `TransactionStatusPending` | `PENDING` | ✅ Ya | Checkout berhasil dibuat di Paylabs | Payment instruction sudah digenerate, menunggu pembayaran |
| `TransactionStatusOnProcess` | `ON_PROCESS` | ✅ Ya | Callback dari Paylabs: payment sedang diproses | Pembayaran sedang dalam proses (e.g. transfer masuk, menunggu konfirmasi final) |
| `StatusSuccess` / `TransactionStatusSuccess` | `PAID` | ✅ Ya | Callback dari Paylabs: payment confirmed | Pembayaran berhasil dikonfirmasi provider |
| `StatusFailed` / `TransactionStatusFailed` | `FAILED` | ✅ Ya | Callback dari Paylabs: payment gagal | Pembayaran ditolak atau dibatalkan |
| `TransactionStatusSuspect` | `SUSPECT` | ✅ Ya | Anomali terdeteksi (e.g. amount mismatch, double callback) | CPS otomatis call **Paylabs Verification API** — jika transaksi ditemukan & lunas → `PAID`; jika tidak ditemukan atau tidak lunas → `FAILED` |
| `StatusExpired` | `EXPIRED` | ❌ Tidak | `expiry_time` sudah terlampaui, belum ada callback PAID | Derived/computed — dikalkulasi saat query, tidak di-persist ke DB |

> **Note**: `EXPIRED` tidak disimpan ke DB. Status ini dihitung secara dinamis: jika status masih `PENDING` dan `expiry_time < now()`, maka transaksi dianggap expired saat di-query.
>
> `SUSPECT` resolution bersifat **otomatis** — tidak perlu intervensi manual. CPS memanggil Paylabs Verification API untuk double-check keberadaan transaksi, lalu memutuskan status final.
>
> Tidak ada mekanisme rekonsiliasi umum di v1. Satu-satunya verifikasi aktif ke Paylabs adalah di alur `SUSPECT` ini.

---

## 5. Component Details

### 5.1 Backend API

**Tanggung jawab:**
- Menerima request checkout dari internal service
- Meneruskan request ke Paylabs (buat VA / QRIS)
- Menyimpan data transaksi ke PostgreSQL
- Menerima callback dari Paylabs & update status transaksi
- Mempublish event ke NSQ setelah status transaksi berubah
- Menyediakan endpoint untuk query status transaksi

**Endpoints (High-Level):**

| Method | Path | Auth | Keterangan |
|---|---|---|---|
| `POST` | `/v1/checkout` | API Key | Initiate payment — buat transaksi baru |
| `GET` | `/v1/transaction/status` | API Key | Query status transaksi by order ID |
| `GET` | `/v1/payment-options` | API Key | Daftar payment method yang tersedia |
| `POST` | `/v1/callback/paylabs/qris` | Paylabs Signature | Callback QRIS dari Paylabs |
| `POST` | `/v1/callback/paylabs/va-snap` | Paylabs Signature | Callback VA SNAP dari Paylabs |

**Authentication:**
- Internal service → CPS: **API Key** (header: `X-Api-Key`)
- Paylabs → CPS (callback): **Request Signature** yang divalidasi menggunakan **private key** yang disimpan CPS

### 5.2 Worker Service

**Tanggung jawab:**
- Consume pesan dari NSQ topic transaksi
- Forward notifikasi status ke order-service (REST POST ke callback URL yang terdaftar)
- Implementasi **circuit breaker** dengan batas 3 retry
- Jika semua retry gagal, publish ke **NSQ DLQ topic**
- Log setiap attempt ke `webhook_log`

**Retry Strategy:**

```
Attempt 1 ──► Gagal ──► Delay ──► Attempt 2 ──► Gagal ──► Delay ──► Attempt 3
                                                                           │
                                                              Gagal ───────►  DLQ
                                                              Sukses ──────►  Done
```

| Attempt | Delay Sebelumnya |
|---|---|
| 1 | Langsung |
| 2 | 30 detik (rekomendasi) |
| 3 | 60 detik (rekomendasi) |

> **Open Question**: Delay antar retry belum ditentukan final — perlu disepakati tim.

### 5.3 DLQ Consumer Service

**Tanggung jawab:**
- Berjalan sebagai **Kubernetes CronJob** setiap tengah malam
- Baca seluruh pesan di DLQ NSQ topic
- Re-publish ke main NSQ topic untuk di-retry oleh worker-service
- Log hasil recovery

> **Catatan**: Tidak ada batas maksimum retry untuk DLQ recovery di v1 — jika terus gagal, akan masuk DLQ lagi dan di-recover di malam berikutnya. Perlu mekanisme manual intervention di masa depan.

---

## 6. Data Model

### 6.1 Tabel Utama

#### `transactions`
Menyimpan data audit setiap transaksi payment.

| Column | Type | Keterangan |
|---|---|---|
| `transaction_id` | `BIGINT PK` | Internal ID transaksi CPS |
| `cps_order_id` | `BIGINT` | Order ID dari internal service |
| `pg_id` | `BIGINT FK` | ID payment gateway yang digunakan |
| `pg_ref_id` | `VARCHAR` | Reference ID dari Paylabs |
| `payment_method` | `VARCHAR` | `VA` atau `QRIS` |
| `status` | `VARCHAR` | `PENDING`, `ON_PROCESS`, `PAID`, `FAILED`, `SUSPECT` — lihat Section 4 untuk detail. `EXPIRED` tidak disimpan, hanya computed. |
| `expiry_time` | `TIMESTAMP` | Batas waktu pembayaran |
| `paid_at` | `TIMESTAMP` | Waktu konfirmasi pembayaran dari callback |
| `created_at` | `TIMESTAMP` | Waktu transaksi dibuat |
| `updated_at` | `TIMESTAMP` | Waktu terakhir status diupdate |

#### `webhook_logs`
Menyimpan setiap attempt notifikasi ke internal service.

| Column | Type | Keterangan |
|---|---|---|
| `log_id` | `BIGINT PK` | |
| `transaction_id` | `BIGINT FK` | Referensi ke transaksi |
| `received_at` | `TIMESTAMP` | Waktu callback diterima dari Paylabs |
| `payload` | `TEXT` | Payload yang dikirim ke internal service |
| `status` | `VARCHAR` | Status notifikasi (`SUCCESS`, `FAILED`, `DLQ`) |
| `attempt` | `INT` | Attempt ke berapa |
| `max_attempt` | `INT` | Batas maksimum attempt (3) |
| `client_response` | `TEXT` | Response dari order-service |
| `error_message` | `TEXT` | Pesan error jika gagal |
| `created_at` | `TIMESTAMP` | |
| `updated_at` | `TIMESTAMP` | |

#### `client_services`
Registry internal service yang terdaftar di CPS.

| Column | Type | Keterangan |
|---|---|---|
| `service_id` | `BIGINT PK` | |
| `name` | `VARCHAR` | Nama service (e.g., `order-service`) |
| `callback_url` | `VARCHAR` | URL yang akan di-hit worker ketika ada update |
| `secret_key` | `VARCHAR` | API Key untuk auth request ke CPS |
| `created_at` | `TIMESTAMP` | |
| `updated_at` | `TIMESTAMP` | |

#### `payment_methods`
Master data payment method yang tersedia.

| Column | Type | Keterangan |
|---|---|---|
| `method_id` | `BIGINT PK` | |
| `code` | `VARCHAR` | `VA`, `QRIS` |
| `provider` | `VARCHAR` | `PAYLABS` |
| `is_active` | `BOOLEAN` | Toggle aktivasi |

#### `payment_gateways`
Master data payment gateway/provider.

| Column | Type | Keterangan |
|---|---|---|
| `pg_id` | `BIGINT PK` | |
| `name` | `VARCHAR` | `PAYLABS` |
| `is_active` | `BOOLEAN` | |

### 6.2 Storage

| Data | Storage | Alasan |
|---|---|---|
| Transaksi & audit log | **PostgreSQL** | Durabilitas, ACID compliance |
| Session / temporary cache | **Redis** | Fast access untuk idempotency key |
| Failed message queue | **NSQ (DLQ topic)** | Decoupled retry mechanism |

---

## 7. Security Model

### 7.1 Authentication

| Komunikasi | Mekanisme |
|---|---|
| Internal Service → CPS Backend API | `X-Api-Key` header (API Key per service, disimpan di `client_services`) |
| Paylabs → CPS (Callback) | Request signature validation menggunakan **private key** yang dipegang CPS |
| CPS → Paylabs | API Key dari Paylabs |
| Worker → Order Service | Callback URL yang sudah terdaftar (per `client_services.callback_url`) |

### 7.2 Credential Management
- **Paylabs API Key**: Disimpan di Kubernetes Secrets, di-inject sebagai environment variable
- **CPS Private Key**: Disimpan di Kubernetes Secrets
- **Client API Keys**: Disimpan terenkripsi di database `client_services`

---

## 8. Observability

### 8.1 Metrics (Prometheus)

Metrics yang harus diimplementasikan:

| Metric | Type | Label | Keterangan |
|---|---|---|---|
| `cps_checkout_total` | Counter | `status`, `payment_method` | Total checkout request |
| `cps_checkout_duration_seconds` | Histogram | `payment_method` | Latency checkout ke Paylabs |
| `cps_callback_total` | Counter | `status`, `payment_method` | Total callback diterima |
| `cps_notification_total` | Counter | `status`, `service_name` | Total notifikasi ke internal service |
| `cps_notification_retry_total` | Counter | `attempt`, `service_name` | Total retry attempt |
| `cps_dlq_messages_total` | Counter | — | Total pesan masuk DLQ |
| `cps_dlq_recovery_total` | Counter | `status` | Total pesan berhasil/gagal di-recover |

### 8.2 Logging

- Semua request/response ke Paylabs disimpan di `payment_logs`
- Semua attempt notifikasi ke internal service disimpan di `webhook_logs`
- Structured logging (JSON) untuk semua service
- Log level: `INFO` untuk normal flow, `ERROR` untuk failures

---

## 9. Deployment Architecture

### 9.1 Kubernetes Resources

| Komponen | K8s Resource | Replicas |
|---|---|---|
| `backend-api` | `Deployment` | 2+ (HPA recommended) |
| `worker-service` | `Deployment` | 2+ |
| `dlq-consumer-service` | `CronJob` | 1 (midnight schedule) |

### 9.2 Environment & Config

Setiap service akan memiliki:
- `ConfigMap` untuk non-sensitive config
- `Secret` untuk credential (API keys, DB credentials, private key)
- `HorizontalPodAutoscaler` untuk backend-api & worker-service

### 9.3 Database

- PostgreSQL di-deploy sebagai managed service atau Kubernetes StatefulSet
- Connection pooling menggunakan `pgxpool` atau `sqlx`

---

## 10. Integration Contract: CPS ↔ Order Service

### 10.1 Checkout (order-service → CPS)

Order-service mengirim request ke CPS untuk menginisiasi pembayaran.

**Request:**
```json
POST /v1/checkout
X-Api-Key: <api_key>

{
  "order_id": 12345,
  "amount": 150000,
  "payment_method": "VA",
  "customer_name": "John Doe",
  "customer_email": "john@example.com",
  "expired_at": "2026-06-25T23:59:00Z"
}
```

**Response:**
```json
{
  "cps_transaction_id": 9876,
  "payment_method": "VA",
  "va_number": "8805012345678",
  "expired_at": "2026-06-25T23:59:00Z",
  "status": "PENDING"
}
```

### 10.2 Notifikasi Status (CPS Worker → order-service)

CPS worker mengirim notifikasi ke callback URL order-service ketika status transaksi berubah.

**Request (CPS → order-service):**
```json
POST <callback_url>

{
  "cps_transaction_id": 9876,
  "order_id": 12345,
  "payment_method": "VA",
  "status": "SUCCESS",
  "paid_at": "2026-06-25T15:30:00Z",
  "amount": 150000
}
```

**Expected Response (order-service → CPS):**
```json
HTTP 200 OK

{
  "success": true
}
```

> **Note**: Kontrak ini bersifat draft — order-service akan menyesuaikan API-nya mengikuti format ini.

---

## 11. Payment Methods

### 11.1 Virtual Account (VA)

- Provider: Paylabs
- Flow: CPS request VA number ke Paylabs → return VA number ke internal service → customer transfer → Paylabs send callback ke CPS
- Callback endpoint: `POST /v1/callback/paylabs/va-snap`

### 11.2 QRIS

- Provider: Paylabs
- Flow: CPS request QRIS code ke Paylabs → return QR data ke internal service → customer scan & pay → Paylabs send callback ke CPS
- Callback endpoint: `POST /v1/callback/paylabs/qris`

### 11.3 Future: Multi-Provider Design

Untuk memudahkan penambahan Midtrans di masa depan, implementasi provider harus menggunakan **interface/abstraction**:

```go
type PaymentGateway interface {
    CreateVA(ctx context.Context, req CreateVARequest) (CreateVAResponse, error)
    CreateQRIS(ctx context.Context, req CreateQRISRequest) (CreateQRISResponse, error)
    ValidateCallback(ctx context.Context, payload []byte, signature string) (bool, error)
}
```

Implementasi konkrit: `PaylabsGateway`, `MidtransGateway` (future).

---

## 12. Project Structure (Monorepo)

```
cps/
├── backend-api/           # API server
│   ├── cmd/
│   ├── internal/
│   │   ├── dto/
│   │   ├── handler/
│   │   ├── service/
│   │   ├── repository/
│   │   └── model/
│   ├── external/
│   │   ├── paylabs/       # Paylabs client
│   │   └── worker/        # NSQ producer
│   ├── database/
│   ├── middleware/
│   ├── router/
│   └── main.go
│
├── worker-service/        # NSQ consumer & notifier
│   ├── cmd/
│   ├── internal/
│   │   ├── consumer/
│   │   ├── service/
│   │   └── model/
│   ├── external/
│   │   └── order/         # order-service client
│   └── main.go
│
├── dlq-consumer-service/  # DLQ recovery cron
│   ├── cmd/
│   ├── internal/
│   │   └── recovery/
│   └── main.go
│
└── system_design_analysis.md
```

---

## 13. Open Questions & Decisions

| # | Pertanyaan | Priority | Owner |
|---|---|---|---|
| OQ-01 | Berapa delay antar retry di worker-service? (saat ini belum ditentukan) | Medium | Tech Lead |
| OQ-02 | Berapa batas maksimum DLQ recovery sebelum butuh manual intervention? | Medium | Tech Lead |
| OQ-03 | Apakah `webhook_log` yang masuk DLQ perlu dinotifikasikan ke tim ops? | Low | PO + Tech Lead |
| OQ-04 | Idempotency: apakah CPS perlu prevent duplicate checkout untuk `order_id` yang sama? | High | Tech Lead |
| OQ-05 | Format exact contract dengan order-service perlu disepakati bersama order-service engineer | High | Tech Lead + order-service owner |

---

## 14. Timeline & Milestones

**Total: 1 bulan, Tim: 5 engineer**

| Minggu | Milestone | Deliverable |
|---|---|---|
| **Week 1** | Foundation | DB schema, project scaffold, Paylabs client, checkout flow |
| **Week 2** | Core Flow | Callback handler, NSQ publish, worker-service consumer |
| **Week 3** | Reliability | Circuit breaker, DLQ, DLQ Cron, retry logic |
| **Week 4** | Production Ready | K8s manifests, Prometheus metrics, integration test, deploy staging → prod |

---

## 15. Glossary

| Term | Definisi |
|---|---|
| **CPS** | Centralized Payment Service — service ini |
| **VA** | Virtual Account — metode pembayaran via transfer bank |
| **QRIS** | QR Code Indonesian Standard — metode pembayaran via QR |
| **NSQ** | Distributed messaging platform yang digunakan untuk async notification |
| **DLQ** | Dead Letter Queue — antrian untuk pesan yang gagal setelah max retry |
| **Circuit Breaker** | Pattern untuk menghentikan retry setelah threshold failure tercapai |
| **Paylabs** | Payment gateway provider utama di v1 |
| **pg_ref_id** | Reference ID dari Paylabs untuk sebuah transaksi |
| **SNAP** | Standard Nasional Open API Pembayaran — standar API BI untuk VA |
