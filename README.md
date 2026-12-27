# Rancak Express (RAX)

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Standard Library](https://img.shields.io/badge/Dependencies-Standard%20Library%20Only-2EA44F)
![Architecture](https://img.shields.io/badge/Architecture-Full%20OOP-1B365D)
![Interface](https://img.shields.io/badge/Interface-CLI-4B5563)

**Rancak Express (RAX)** adalah sistem manajemen logistik dan pemetaan rute pengiriman paket di lingkungan kampus berbasis *Command-Line Interface* (CLI) menggunakan bahasa pemrograman Python. Proyek ini dirancang dengan arsitektur **Full Object-Oriented Programming (OOP)** tanpa *library* eksternal untuk menangani ribuan data paket aktif secara cepat melalui integrasi **Hash Table**, **Graph (Adjacency Matrix)**, serta **Linked List mandiri**.

---

## Fitur Utama (Menu CLI 0–8)

Aplikasi menyediakan antarmuka interaktif melalui 8 menu operasional utama:

| Menu | Fitur | Deskripsi Singkat |
| :---: | :--- | :--- |
| **1** | **Lacak Paket & Rute BFS** | Mencari detail paket aktif berdasarkan nomor resi di `HashTable` dan menampilkan rekomendasi rute pengiriman dengan jumlah transit gedung paling sedikit dari **Pos Utama**. |
| **2** | **Rute Multi-Paket (1 Kali Jalan)** | Menerima beberapa nomor resi sekaligus, mengelompokkan paket berdasarkan gedung tujuan, dan menyusun rute pengantaran BFS berantai (*multi-drop*) dalam satu perjalanan kurir. |
| **3** | **Tambah Paket Baru** | Menyisipkan data paket baru ke dalam `HashTable` (mendukung penomoran resi otomatis) serta memicu *dynamic resizing* otomatis apabila *load factor* melampaui `0.80`. |
| **4** | **Update Status Paket** | Memperbarui status pengiriman paket aktif (`Diproses`, `Dalam Perjalanan`, `Tertunda`, atau status kustom). |
| **5** | **Selesaikan / Batalkan Paket** | Menghapus paket dari `HashTable` agar penggunaan memori RAM tetap ringan, lalu mengarsipkannya secara otomatis ke Linked List `DeliveryLog` dan file `data/log_selesai.csv`. |
| **6** | **Lihat Riwayat Log Pengiriman** | Menampilkan tabel seluruh riwayat paket yang telah selesai diantar atau dibatalkan dari struktur Linked List mandiri. |
| **7** | **Simulasi Graf Wilayah Kampus** | Menjalankan simulasi inspeksi keterjangkauan jalur kurir (*DFS Reachability* 14 gedung) serta uji banding langsung karakteristik rute **BFS vs DFS**. |
| **8** | **Benchmark Hash Table** | Menguji performa 5.000 data paket pada kondisi **Sebelum Resizing** (kapasitas tetap `1.009`) vs **Sesudah Dynamic Resizing** (`1.009 -> 2.027 -> 4.057 -> 8.117`). |
| **0** | **Keluar** | Menutup sesi aplikasi CLI dengan aman. |

---

## Pemetaan Modul & Struktur Data

Seluruh struktur data inti dibangun secara mandiri (*from scratch*) tanpa mengandalkan struktur koleksi instan seperti `dict` untuk *hash map* atau `collections.deque` untuk antrean:

| Modul | File Terkait | Struktur Data & Komponen OOP | Kompleksitas Waktu (Big-O) |
| :--- | :--- | :--- | :--- |
| **Modul A**<br>*(Inventaris & Dataset)* | `core/hash_table.py`<br>`utils/generate_csv.py` | `Paket`, `HashNode` (Singly Linked List mandiri untuk *Separate Chaining*), `HashTable` (*Polynomial Rolling Hash* `p = 31` & *Dynamic Resizing*), serta `DatasetGenerator` (5.000 paket simulasi). | **Insert / Search / Delete:**<br>Rata-rata $O(1)$, Terburuk $O(n)$<br>**Memori:** $O(n + m)$ |
| **Modul B**<br>*(Peta & Rute Kampus)* | `core/campus_graph.py`<br>`algoritma/bfs.py`<br>`algoritma/dfs.py` | `CampusGraph` (*Adjacency Matrix* `14 × 14`, 14 gedung kampus, 23 *edge* tak berarah berbobot meter), `Queue` mandiri & `BFSTraversal` (`bfs_rute`, `bfs_multi_drop`), serta `Stack` mandiri & `DFSTraversal` (`dfs_inspeksi`, `dfs_rute`). | **Cek Jalur:** $O(1)$<br>**BFS Tunggal & DFS:** $O(V^2)$<br>**BFS Multi-Drop:** $O(p^2 \cdot V^2)$<br>**Queue / Stack:** $O(1)$<br>**Memori Graf:** $O(V^2)$ |
| **Modul C**<br>*(Riwayat & Integrasi)* | `core/log_history.py`<br>`main.py` | `LogNode` & `DeliveryLog` (Singly Linked List mandiri berpointer `head` dan `tail` + persistensi CSV), diintegrasikan oleh kelas `RancakExpressApp`. | **Tambah Log:** $O(1)$<br>**Tampilkan Log:** $O(k)$<br>**Memori Log:** $O(k)$ |

> **Keterangan Notasi:** `n` = jumlah paket aktif, `m` = kapasitas slot `HashTable`, `V` = jumlah gedung kampus (`14` vertex), `p` = jumlah gedung tujuan unik dalam satu sesi *multi-drop*, `k` = jumlah entri riwayat log.

---

## Struktur Direktori

```text
Rancak_Express/
├── main.py
├── core/
│   ├── __init__.py
│   ├── hash_table.py
│   ├── campus_graph.py
│   └── log_history.py
├── algoritma/
│   ├── __init__.py
│   ├── bfs.py
│   └── dfs.py
├── utils/
│   ├── __init__.py
│   └── generate_csv.py
├── data/
│   ├── paket_rax.csv
│   └── log_selesai.csv
└── README.md
```

---

## Cara Menjalankan

### Prasyarat
- **Python 3.10** atau versi yang lebih baru.
- Tidak memerlukan instalasi paket tambahan (`pip`) — seluruh modul hanya menggunakan *Python Standard Library* (`csv`, `random`, `time`, `os`).

### Menjalankan Aplikasi Utama
Masuk ke direktori `Rancak_Express`, lalu jalankan `main.py`:

```bash
cd Rancak_Express
python main.py
```

*(Catatan: Pada Windows, Anda juga dapat menjalankan `py main.py`. Apabila `data/paket_rax.csv` belum tersedia, aplikasi akan otomatis membangkitkan 5.000 data simulasi terlebih dahulu saat dijalankan).*

---

## Catatan Teknis Algoritma

- **Pencarian Rute Berbasis Jumlah Transit Minimum (Unweighted BFS):** Algoritma *Breadth-First Search* pada `BFSTraversal` dirancang untuk mencari jalur pengiriman dengan **jumlah transit (perpindahan) gedung paling sedikit** dari titik keberangkatan menuju gedung tujuan.
- **Peran Bobot Jarak (Meter) pada Adjacency Matrix:** Bobot jarak antar-gedung yang tersimpan di dalam *Adjacency Matrix* `14 × 14` dijumlahkan setelah jalur hasil traversal terbentuk guna menampilkan **estimasi total jarak tempuh kurir (meter)**. Selain itu, pada fitur **Rute Multi-Paket (`bfs_multi_drop`)**, total jarak meter ini dimanfaatkan sebagai **pemecah seri (*tie-breaker*)** ketika memilih pemberhentian gedung berikutnya apabila terdapat beberapa kandidat gedung tujuan dengan jumlah langkah transit yang sama.

---

## Versi Desktop GUI

Tersedia juga versi antarmuka grafis (**Desktop GUI**) bertema *Dark-Orange* yang dilengkapi visualisasi peta graf interaktif (14 gedung & 23 jalur), animasi pergerakan kurir, serta grafik batang *benchmark* pada repository terpisah:

- **Repository GUI:** [Rancak-Express-GUI](https://github.com/rafliputraarmansyah-sketch/Rancak-Express-GUI)
