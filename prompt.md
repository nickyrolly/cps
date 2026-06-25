# Langkah 1
## Share ContextDiscussion Results With PM, TechLead and Business Team to AI

### Prompt
Saya tech lead di growth startup. Saya punya 
pemahaman tentang sistem yang ingin kami bangun 
tapi belum ada dokumen formal apapun.

Sistem ini kami sebut CPS — Centralized Payment Service.

Yang saya tahu sejauh ini:

MASALAH YANG ADA SEKARANG:
Setiap internal service (order-service, 
subscription-service, dll) masing-masing 
integrate langsung ke Paylabs dan Midtrans. 
Duplikasi, susah maintain, tidak ada 
audit trail yang centralized.

SOLUSI YANG DIINGINKAN:
Satu service yang jadi single point of integration 
ke payment provider. Internal service cukup 
komunikasi ke CPS.

KOMPONEN YANG SUDAH SAYA BAYANGKAN:
1. Backend API — terima request payment dari 
   internal service, handle callback dari 
   Paylabs/Midtrans, publish ke NSQ
2. Worker Service — consume NSQ, kirim notifikasi 
   ke internal service, handle retry & DLQ
3. DLQ Cron — recovery job yang jalan tengah malam

CONSTRAINT:
- Tim: 5 engineer termasuk saya
- Timeline: 1 bulan sampai production
- Stack: Go, PostgreSQL, NSQ, Kubernetes
- Prometheus untuk observability

Sekarang saya butuh bantuan kamu untuk 
mengubah pemahaman saya ini menjadi dokumen 
yang bisa jadi foundation sebelum kita mulai design.

Tapi JANGAN generate dokumen dulu.

Langkah pertama: tanya saya semua hal yang 
kamu butuhkan untuk bisa menulis dokumen itu 
dengan baik. Tanya satu per satu atau 
kelompokkan per area, tapi jangan lebih 
dari 5 pertanyaan dulu.

### Ouput
Dokumen on Repo, need to review by team



# Langkah 2
## Share ke team via chat
@team

Saya sudah buat problem statement untuk CPS project.
Tolong review sebelum kita mulai Phase 1.

PR: [link]
Deadline feedback: besok jam 5 sore

Yang saya butuhkan dari kalian:

1. Ada requirement yang menurut kalian missing?
2. Ada yang ambigu dari perspektif bagian 
   yang akan kalian implement?
3. Ada yang tidak setuju dengan non-goals 
   atau constraints yang saya define?

Kalau tidak ada comment → saya anggap approved
dan kita mulai ADR drafting besok.

Kalau ada major disagreement → kita jadwalkan 
30 menit sync besok pagi.

## Clarify Comment Severity
MINOR: Small Detail Request
MEDIUM: Scope Clarity Question
MAJOR: Disagreement From Engineer, Need Allignmnet or Meeting

## Meeting for Major Issue
Durasi: 30 menit maksimum
Agenda yang dikirim sebelumnya:
  "Kita akan diskusikan 2 hal:
   1. [Major issue dari engineer A]
   2. [Major issue dari engineer B]
   
   Tolong baca thread comment dulu 
   sebelum join."

Struktur meeting:
- 5 menit: recap issue
- 20 menit: diskusi & keputusan
- 5 menit: confirm next steps

Output meeting:
- Keputusan ter-record di PR comment
- Doc di-update sesuai keputusan
- PR di-merge

## Merge & Announce
@team Problem statement CPS sudah final dan 
di-merge. Besok kita mulai Phase 1 — ADR drafting.

Saya akan buka PR untuk ADR pertama: 
communication pattern (sync vs async).
Sama seperti tadi, async review dulu.