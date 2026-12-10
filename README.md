# Perpustakaan Mini — Kuis PAB

Aplikasi Android Perpustakaan Mini yang dikembangkan dengan Jetpack Compose, ViewModel, Coroutines, dan Repository Pattern.

## Screenshot Aplikasi

| Indikator Loading | Daftar Buku | Detail Buku |
| :---: | :---: | :---: |
| ![Loading](screenshots/01_loading.png) | ![Daftar Buku](screenshots/02_list.png) | ![Detail Buku](screenshots/03_detail.png) |

## Fitur & Implementasi

1. **T1 — Data & Navigasi Layar**:
   - Menampilkan daftar buku buatan sendiri di `BookData.kt`.
   - Navigasi antar dua layar (`BookListScreen` ke `BookDetailScreen`) menggunakan `NavHost`.
   - Mengirim ID buku sebagai argumen navigasi (`detail/{bookId}`).
   - Tombol kembali `←` dan tombol *back* ponsel mengembalikan ke layar daftar.

2. **T2 — Coroutine & Loading State**:
   - Mengambil data buku secara asynchronous menggunakan `suspend fun` dan Coroutines.
   - Menampilkan `CircularProgressIndicator` saat `isLoading == true`.

3. **T3 — Repository Pattern**:
   - Memindahkan fungsi pengambilan data ke `BookRepository.kt`.
   - `BookViewModel` menerima `BookRepository` via *constructor injection*.
   - ViewModel dan UI terpisah sepenuhnya dari sumber data.

4. **Bonus — Tombol Muat Ulang**:
   - Tombol *"Muat Ulang"* pada layar daftar untuk menyegarkan dan memuat ulang data buku.
