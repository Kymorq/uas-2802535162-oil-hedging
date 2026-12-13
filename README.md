# Risiko Harga Minyak & Strategi Hedging BBM untuk Perusahaan Logistik

| | |
|---|---|
| **Nama** | Wildan Athallah Raharja |
| **NIM** | 2802535162 |
| **Kelas** | LA18 |
| **Mata kuliah** | Enterprise Analytics — UAS Take-Home Project |

## Ringkasan kasus
Perusahaan logistik darat nasional *(hipotetis)* menghadapi risiko biaya BBM karena harga minyak dunia sangat fluktuatif. Proyek ini menganalisis harga harian minyak mentah Brent & WTI (1986–2026): **deskriptif** (tren, musim, krisis, volatilitas), **prediktif** (ramalan harga Brent bulan depan dengan Ridge regression, MAE $5,42/barel, 18,6% lebih akurat dari baseline naif), dan **preskriptif** (optimasi rasio hedging). Rekomendasi: Manajer Procurement & Treasury **mengunci 80% kebutuhan BBM bulanan** dengan kontrak harga tetap 1 bulan; pada backtest 2020–2026, CVaR95 pembengkakan anggaran turun dari 37,1% ke 9,2% dengan biaya tambahan 0,14%.

## Dataset
- **Sumber:** https://github.com/datasets/oil-prices — harga spot harian Brent & WTI dari U.S. Energy Information Administration (EIA)
- **Lisensi:** data EIA berstatus domain publik; paket data berlisensi Open Data Commons PDDL v1.0
- **Snapshot:** disimpan di `data/raw/` (8 file CSV)

## Pertanyaan kunci
| Kode | Jenis | Pertanyaan |
|---|---|---|
| D1 | Deskriptif | Bagaimana tren jangka panjang harga minyak, dan apakah ada bulan yang konsisten lebih mahal/murah? |
| D2 | Deskriptif | Seberapa dalam harga jatuh saat krisis besar dan berapa lama pulih? |
| D3 | Deskriptif | Seberapa sering terjadi perubahan harga ekstrem, dan berapa potensi pergerakan harian (VaR)? |
| P1 | Prediktif | Berapa harga rata-rata Brent bulan depan, dan seberapa akurat ramalannya? |
| R1 | Preskriptif | Berapa persen kebutuhan BBM bulanan yang sebaiknya dikunci harganya? |

## Dashboard
- **Tautan publik (Power BI Publish to web):** *[ditambahkan setelah publikasi]*
- **File:** `dashboard/Dashboard_Harga_Minyak.pbix` · tangkapan layar di `dashboard/screenshots/`

## Cara menjalankan
1. `git clone https://github.com/Kymorq/uas-2802535162-oil-hedging.git`
2. `pip install -r requirements.txt`
3. Buka `notebook/2802535162_analysis.ipynb` dari folder `notebook/`, lalu **Restart & Run All**. Path relatif, seed tetap (`SEED = 42`).
4. Di Google Colab: buka notebook dari GitHub (File → Open notebook → GitHub); sel setup otomatis meng-clone repo.

## Struktur repo
`report/` laporan · `notebook/` notebook analisis · `dashboard/` file & screenshot dashboard · `data/raw/` data asli · `data/processed/` hasil olahan · `pipeline/` diagram pipeline · `requirements.txt`

## Penggunaan AI tools
Proyek ini dibuat dengan bantuan **Claude (Anthropic)** untuk menyarankan metode, menulis dan men-debug kode notebook, membangun dashboard Power BI, dan menyusun draf teks. Semua angka berasal dari output notebook ini yang dijalankan ulang (Restart & Run All); data adalah data asli EIA. Rincian ada di lampiran laporan.
