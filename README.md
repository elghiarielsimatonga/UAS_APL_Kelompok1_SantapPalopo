# Santap Palopo

> Platform pemesanan makanan online untuk UMKM kuliner Kota Palopo.

**UAS Arsitektur Perangkat Lunak (ITR23001)** · Semester V · TA 2026/2027
**Dosen:** Abdul Malik, S.Kom., M.Cs. · **Kelompok 01**

Repositori ini berisi dokumen rancangan arsitektur: SAD, diagram, Architecture Decision Records (ADR), slide presentasi, dan refleksi individu.

## Daftar Isi

- [Anggota Kelompok](#anggota-kelompok)
- [Ringkasan Arsitektur](#ringkasan-arsitektur)
- [Struktur Repositori](#struktur-repositori)
- [Diagram Arsitektur](#diagram-arsitektur)
- [Merender Ulang Diagram](#merender-ulang-diagram)
- [Catatan Penting](#catatan-penting)

## Anggota Kelompok

| Nama | NIM |
|---|---|
| Anandari Dewitri | IK2411032 |
| Elghiariel Sima Tonga | IK2411035 |
| Jaya Rose Bomba O.G | IK2411007 |
| Mifta Auliya | IK2411028 |

## Ringkasan Arsitektur

| Aspek | Keputusan |
|---|---|
| Gaya arsitektur | Modular Monolith dengan komunikasi *event-driven* |
| Messaging | *Transactional outbox* dan RabbitMQ |
| Kinerja | *Cache-aside*, *load leveling* |
| Keandalan | *Circuit breaker*, *timeout*, *retry*, *idempotency key* |
| Integrasi | *Port/adapter* |
| Keamanan | RBAC dan pemeriksaan kepemilikan objek |
| Real-time | Realtime Gateway dengan *fallback polling* |

**Evaluasi:** 7 skenario kualitas (QA-01 s.d. QA-07, dievaluasi pada EV-01 s.d. EV-07), 7 risiko, dan 5 *trade-off point*.

## Struktur Repositori

| Berkas / folder | Isi | Luaran |
|---|---|---|
| [`01_Software_Architecture_Document.pdf`](01_Software_Architecture_Document.pdf) | SAD final (Bab I–VIII): *requirements & drivers*, *QA scenarios*, *selection matrix*, evaluasi, *risk & trade-off*, *traceability matrix*, pengungkapan AI | D01–D04, D07–D09 |
| [`02_Architecture_Diagrams/`](02_Architecture_Diagrams/) | 7 diagram (PNG/SVG) beserta berkas sumber | D05 |
| [`03_Architecture_Decision_Records/`](03_Architecture_Decision_Records/) | ADR-01 s.d. ADR-07 dan indeks | D06 |
| [`04_Presentation_Slides.pdf`](04_Presentation_Slides.pdf) | Slide *architecture defense* | D10 |
| [`05_Individual_Reflection/`](05_Individual_Reflection/) | Kontribusi dan refleksi tiap anggota (Lampiran 2) | D11 |
| [`06_Prototype_Optional/`](06_Prototype_Optional/) | Kosong, PoC opsional tidak dibuat (lihat Bab VIII SAD) | D12 |

## Diagram Arsitektur

| Kode | Diagram |
|---|---|
| D1 | Context |
| D2 | Container |
| D3 | Component |
| D4 | Sequence |
| D5 | Deployment |
| D6 | State Machine |
| D7 | Data Model |

Berkas sumber ada di `02_Architecture_Diagrams/source/`: format `.dot` (Graphviz) dan `D4_Sequence_Checkout.py` (matplotlib).

## Merender Ulang Diagram

**Prasyarat:** [Graphviz](https://graphviz.org/download/), Python 3, dan matplotlib (`pip install matplotlib`).

```bash
cd 02_Architecture_Diagrams/source

# Semua diagram Graphviz (perintah untuk Bash)
for f in *.dot; do
  dot -Tpng -Gdpi=140 "$f" -o "../${f%.dot}.png"
  dot -Tsvg "$f" -o "../${f%.dot}.svg"
done

# Diagram sequence (D4)
python3 D4_Sequence_Checkout.py
```

## Catatan Penting

- Evaluasi bersifat **konseptual**. Angka kinerja dan kapasitas adalah **estimasi berbasis asumsi eksplisit**, bukan hasil pengukuran.
- Seluruh data contoh bersifat **sintetis**. Repositori ini tidak memuat kredensial.
- Penggunaan AI diungkapkan pada bagian akhir SAD sesuai ketentuan Brief bagian 11.
