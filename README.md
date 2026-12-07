# N8N–Wazuh Pipeline — Automated System Incident Security Warning

Dokumentasi konfigurasi pipeline integrasi antara Wazuh (deteksi insiden
keamanan multi-hypervisor) dan n8n (normalisasi data) untuk proyek
**Automated System Incident Security Warning**.

## Arsitektur Singkat

```
Serangan ke VM target
      ↓
Wazuh Agent / Suricata (deteksi host-based & jaringan)
      ↓
Wazuh Manager (enrichment MITRE ATT&CK)
      ↓ (webhook, HTTP POST)
n8n — Webhook Ingest → Normalize → HTTP Request
      ↓ (API)
Backend / Database
      ↓ (API)
Dashboard ←→ AI (penyederhanaan penjelasan)
```

## Isi Repo

| File | Keterangan |
|---|---|
| `workflows.json` | Export workflow n8n: 3 node (Webhook Ingest, Normalize, HTTP Request) |
| `ossec.conf.example` | Contoh konfigurasi integrasi Wazuh → n8n (blok `<integration>`) |
| `n8n.service.example` | Contoh service file systemd untuk menjalankan n8n sebagai service |

## Alur Kerja n8n

1. **Webhook Ingest** — menerima alert dari Wazuh Manager via HTTP POST
2. **Normalize** (Code node) — melakukan:
   - Normalisasi field alert (host-based & Suricata)
   - Asset enrichment (pemetaan IP → nama VM, hypervisor, kritikalitas)
   - Klasifikasi arah trafik (East-West / North-South)
   - Perhitungan `group_key` (SHA-256) untuk deduplikasi & grouping
   - Rate limiting notifikasi (flag `notify`, jendela bertingkat High/Critical)
3. **HTTP Request** — mengirim 27 field hasil normalisasi ke backend via POST

## Catatan Teknis

- Server berjalan dalam **FIPS mode**, sehingga hash MD5 tidak dapat
  digunakan — `group_key` menggunakan SHA-256 (dipotong 32 karakter).
- Grouping, deduplikasi, filter severity, dan notifikasi dilakukan di
  **backend**, bukan di n8n. n8n hanya menormalisasi dan meneruskan data.
- Rate limit notifikasi (`notify` flag) saat ini dihitung sementara di n8n
  menggunakan workflow static data — dapat dipindahkan ke backend di
  pengembangan berikutnya.

## Keamanan & Privasi

- Nilai sensitif (IP server, dll.) pada file `.example` sudah diganti
  placeholder.
- File ini **bukan** konfigurasi produksi asli — kredensial, token, dan
  `encryptionKey` n8n sengaja tidak disertakan.

## Status Proyek

Dikembangkan untuk Expo [nama mata kuliah/kompetisi] — Desember 2026.
Pengembangan lanjutan: migrasi rate limiting ke backend, dynamic asset
lookup (CMDB), dan model AI lokal untuk skala industri.
