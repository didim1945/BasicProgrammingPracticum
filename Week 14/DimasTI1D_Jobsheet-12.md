# JOBSHEET 12 - FUNGSI 1

**Identitas Mahasiswa:**
* **Nama:** Dimas Wahyu Ramadhani
* **NIM:** 264107020104
* **Kelas / No. Presensi:** 1D / 12

___

## 1. TUJUAN PRAKTIKUM

Berikut adalah tujuan pelaksanaan praktikum pada bab ini:

1.  Mahasiswa mampu memahami penggunaan fungsi static pada Java dengan parameter 
dan mengembalikan nilai. 
2. Mahasiswa mampu membuat program menggunakan fungsi static dan mengeksekusi 
fungsi tersebut. 
3. Mahasiswa mampu menggunakan parameter varargs dan membandingkan program 
yang ditulis dengan fungsi dan tanpa fungsi.
- - -

## 2. HASIL PERCOBAAN & ANALISIS
### 2.1 Percobaan 1: Membuat Fungsi Tanpa Parameter 
#### 2.1.1 Kode Program Java
```java
public class Kafe12 {
    public static void Menu() {
        System.out.println("===== MENU RESTO KAFE =====");
        System.out.println("1. Kopi Hitam - Rp 15,000");
        System.out.println("2. Cappuccino - Rp 20,000");
        System.out.println("3. Latte - Rp 22,000");
        System.out.println("4. Teh Tarik - Rp 12,000");
        System.out.println("5. Roti Bakar - Rp 10,000");
        System.out.println("6. Mie Goreng - Rp 18,000");
        System.out.println("==========================");
        System.out.println("Silakan pilih menu yang Anda inginkan.");
    }

    public static void main(String[] args) {
        Menu();
    }
}
```
### 2.1.2 Hasil Running / Screenshot Output
Berikut adalah contoh tampilan *output* setelah program dijalankan:

![Percobaan 1](Kafe.png)

### 2.1.3 Jawaban Pertanyaan / Pertanyaan Refleksi
* **Pertanyaan 1:** Apakah fungsi tanpa parameter selalu harus bertipe `void`? Jelaskan, lalu berikan satu contoh fungsi tanpa parameter yang mengembalikan nilai dalam konteks program kafe (misalnya `jumlahMenu()` yang mengembalikan nilai 6).
    * **Jawab:** Tidak. Fungsi tanpa parameter tidak harus bertipe `void`. Fungsi tanpa parameter bisa menggunakan tipe data lain seperti int, double, atau String jika fungsi tersebut perlu mengembalikan sebuah nilai. 
        ```java
        public static int jumlahMenu() {
            return 6;
        }
        ```
        Fungsi jumlahMenu() tidak memiliki parameter, tetapi mengembalikan nilai berupa angka 6 dengan menggunakan return.
* **Pertanyaan 2:** Panggil fungsi `Menu()` sebanyak tiga kali di dalam fungsi `main`, lalu jalankan program. Bandingkan dengan cara menampilkan daftar menu tiga kali dengan menulis langsung perintahnya di `main` tanpa fungsi: berapa baris kode yang harus ditulis pada masing-masing cara? Apa keuntungan menggunakan fungsi?
    * **Jawab:** Dengan menggunakan fungsi `Menu()` dapat meringkas tampilan daftar menu yang hanya membutuhkan sekitar 14 baris daripada menampilkan daftar menu tiga kali dengan menulis manual yang membutuhkan sekitar 30 baris.
        Keuntungan menggunakan fungsi:
        1. Kode yang sama tidak perlu ditulis ulang (lebiih ringkas).
        2. Mudah diperbaiki.
        3. Mudah dibaca.
        4. Bisa dipakai ulang kapan saja dengan cukup memanggil nama fungsinya.
* **Pertanyaan 3:** Hapus kata kunci `static` pada fungsi `Menu()`, lalu kompilasi program. Pesan *error* apa yang muncul? Jelaskan mengeapa *error* tersebut terjadi.
    * **Jawab:** Muncul error `Cannot make a static reference to the non-static method Menu() from the type` karena pada fungsi `main()` bertipe `static` sedangkan fungsi `Menu()` tidak `static`. Fungsi static tidak dapat langsung memanggil fungsi non-static tanpa membuat objek terlebih dahulu.
* **Pertanyaan 4:** Pindahkan deklarasi fungsi `Menu()` ke bawah fungsi `main`, lalu jalankan program. Apakah hasilnya berubah? Uraikan alur eksekusi program, mulai dari program dijalankan sampai daftar menu tampil di layar, lalu jelaskan mengapa urutan penulisan fungsi di dalam *class* tidak memengaruhi urutan eksekusinya.
    * **Jawab:** Tidak memengaruhi hasil karena Java dapat mengenali seluruh fungsi yang berada di dalam class, meskipun posisi penulisannya berbeda.  
        Urutan eksekusinya adalah:
        1. Program mulai dijalankan melalui fungsi `main()`.
        2. Fungsi `main()` menemukan pemanggilan `Menu()`.
        3. Program menjalankan isi fungsi `Menu()`.
        4. Daftar menu ditampilkan ke layar.
        5. Setelah fungsi `Menu()` selesai, program kembali ke fungsi `main()`.
---

### 2.2 Percobaan 2: Membuat Fungsi dengan Parameter
#### 2.2.1 Kode Program Java
```java
public class Kafe12 {
    public static void Menu(String namaPelanggan, boolean isMember) {
        System.out.println("Selamat datang, " + namaPelanggan + "!");

        if (isMember) {
            System.out.println("Anda adalah member, dapatkan diskon 10% untuk setiap pembelian!");
        }
        
        System.out.println("===== MENU RESTO KAFE =====");
        System.out.println("1. Kopi Hitam - Rp 15,000");
        System.out.println("2. Cappuccino - Rp 20,000");
        System.out.println("3. Latte - Rp 22,000");
        System.out.println("4. Teh Tarik - Rp 12,000");
        System.out.println("5. Roti Bakar - Rp 10,000");
        System.out.println("6. Mie Goreng - Rp 18,000");
        System.out.println("==========================");
        System.out.println("Silakan pilih menu yang Anda inginkan.");
    }

    public static void main(String[] args) {
        Menu("Andi", true);
    }
}
```
#### 2.2.2 Hasil Running / Screenshot Output
Berikut adalah contoh tampilan *output* setelah program dijalankan:

![Percobaan 2](Kafe2.png)

#### 2.2.3 Jawaban Pertanyaan / Pertanyaan Refleksi
* **Pertanyaan 1:** Apakah kegunaan parameter di dalam fungsi? Jelaskan dengan mengacu pada parameter `namaPelanggan` dan `isMember` pada fungsi `Menu():` bagaimana nilai yang dikirim dari main memengaruhi output? Bandingkan hasil `Menu("Andi", true)` dan `Menu("Budi", false)` pada langkah 4.
    * **Jawab:** Parameter digunakan untuk menerima nilai dari luar fungsi. Variabel `namaPelanggan` digunakan untuk menerima nama pelanggan sedangkan `isMember` digunakan untuk mengetahui apakah member atau bukan.
        Perbandingan hasil:
        * `Menu("Andi", true)`: menampilkan sapaan untuk Andi dan pesan bahwa Andi mendapatkan diskon 10% karena member.
        * `Menu("Budi", false)`: menampilkan sapaan untuk Budi tanpa menampilkan pesan diskon member.
* **Pertanyaan 2:** Jelaskan perbedaan antara parameter dan argumen dengan menunjuk langsung pada deklarasi `Menu(String namaPelanggan, boolean isMember)` dan pemanggilan `Menu("Andi", true)`.
    * **Jawab:** Parameter `Menu(String namaPelanggan, boolean isMember)` menerima nilai dari luar fungsi sedangkan argumen `Menu("Andi", true)` yang merupakan nilai yang dikirim ketika fungsi dipanggil. Hubungannya, `"Andi"` masuk ke `namaPelanggan` dan `true` masuk ke `isMember`.
* **Pertanyaan 3:** Coba dua pemanggilan berikut secara bergantian: `Menu()` dan `Menu(true, "Andi")`. Tuliskan pesan *error* yang muncul untuk masing-masing pemanggilan. Berdasarkan kedua *error* tersebut, aturan apa saja yang harus dipenuhi argumen ketika memanggil sebuah fungsi? 
    * **Jawab:**
        * `Menu()`: muncul *error* `The method Menu(String, boolean) in the type Kafe12 is not applicable for the arguments ()`. Hal ini terjadi karena jumlah argumen kurang. Fungsi membutuhkan 2 nilai (`String` dan `boolean`), tetapi saat dipanggil tidak ada nilai yang dikirim.
        * `Menu(true, "Andi")`: muncul *error* `The method Menu(String, boolean) in the type Kafe12 is not applicable for the arguments (boolean, String)`. Hal ini terjadi karena urutan tipe data tidak sesuai, seharusnya `String` terlebih dahulu kemudian `boolean`.
        Aturan yang harus dipenuhi argumen saat memanggil fungsi:
        1. Jumlah argumen harus sama dengan jumlah parameternya.
        2. Urutan argumen harus sama dengan urutan parameter.
        3. Tipe data setiap argumen harus cocok dengan tipe parameter pada posisi yang sama.
* **Pertanyaan 4:** Modifikasi program sebagai berikut:

    a. Tambahkan parameter `jamKunjung (int)` pada fungsi `Menu()`. Jika `jamKunjung` bernilai 14 sampai 16, tampilkan pesan "Happy Hour! Diskon 20% untuk semua minuman".

    ```java
    public static void Menu(String namaPelanggan, boolean isMember, int jamKunjung) {
        System.out.println("Selamat datang, " + namaPelanggan + "!");

        if (isMember) {
            System.out.println("Anda adalah member, dapatkan diskon 10% untuk setiap pembelian!");
        }
        if (jamKunjung >= 14 && jamKunjung <= 16) {
            System.out.println("Happy Hour! Diskon 20% untuk semua minuman");
        }
    }
    ```
    b. Ubah fungsi `main` agar nama pelanggan, status member (y/n), dan jam kunjung dibaca dari *keyboard* menggunakan `Scanner`, lalu dikirim sebagai argumen ke `Menu()`.

    ```java
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Masukkan nama pelanggan: ");
        String namaPelanggan = sc.nextLine();
        System.out.print("Masukkan status member (y/n): ");
        String status = sc.nextLine();
        boolean member = status.equalsIgnoreCase("y");
        System.out.print("Masukkan jam kunjung: ");
        int jamKunjung = sc.nextInt();
        
        Menu(namaPelanggan, member, jamKunjung);
        sc.close();
    }
    ```
    c. Uji program untuk pelanggan "Budi" yang merupakan member dan datang pukul 15.

    ```java
    public class Kafe12 {
        public static void Menu(String namaPelanggan, boolean isMember, int jamKunjung) {
            System.out.println("\nSelamat datang, " + namaPelanggan + "!");

            if (isMember) {
                System.out.println("Anda adalah member, dapatkan diskon 10% untuk setiap pembelian!");
            }
            if (jamKunjung >= 14 && jamKunjung <= 16) {
                System.out.println("Happy Hour! Diskon 20% untuk semua minuman");
            }

            System.out.println("\n===== MENU RESTO KAFE =====");
            System.out.println("1. Kopi Hitam - Rp 15,000");
            System.out.println("2. Cappuccino - Rp 20,000");
            System.out.println("3. Latte - Rp 22,000");
            System.out.println("4. Teh Tarik - Rp 12,000");
            System.out.println("5. Roti Bakar - Rp 10,000");
            System.out.println("6. Mie Goreng - Rp 18,000");
            System.out.println("==========================");
            System.out.println("Silakan pilih menu yang Anda inginkan.");
        }

        public static void main(String[] args) {
            Menu("Budi", true, 15);
        }
    }
    ```
    Berikut adalah tampilan *output* setelah program dijalankan:

    ![Percobaan 2 Pertanyaan 4](P2P4.png)
    
* **Pertanyaan 5:** Perhatikan potongan kode berikut. Tuliskan output yang dihasilkan, lalu jelaskan mengapa perubahan nilai `nama` di dalam fungsi `ubahNama()` tidak memengaruhi variabel `nama` di fungsi `main`. Berdasarkan hasil tersebut, apakah parameter sama dengan variabel di `main`?. Jelaskan.
    ```java
    public static void ubahNama(String nama) {
        nama = "Tamu";
        System.out.println("Di dalam fungsi: " + nama);
    }

    public static void main(String[] args) {
        String nama = "Andi";
        ubahNama(nama);
        System.out.println("Di main: " + nama);
    }
    ```
    * **Jawab:** Output yang dihasilkan:
        `Di dalam fungsi: Tamu`
        `Di main: Andi`
        Saat `ubahNama(nama)` dipanggil, Java hanya menyalin nilai `"Andi"` ke parameter nama milik fungsi `ubahNama()` (disebut pass by value).Variabel `nama` di `ubahNama()` dan variabel `nama` di `main()` adalah dua variabel yang berbeda. Namanya sama, tetapi masing-masing hanya berlaku di dalam fungsinya sendiri (disebut scope).Perintah `nama = "Tamu"`; hanya mengubah variabel milik `ubahNama()`. Variabel `nama` di `main()` tetap `"Andi"`.
---

### 2.3 Percobaan 3: Membuat Fungsi dengan Nilai Kembalian
#### 2.3.1 Kode Program Java
```java
import java.util.Scanner;

public class Kafe12 {
    public static void Menu(String namaPelanggan, boolean isMember) {
        System.out.println("\nSelamat datang, " + namaPelanggan + "!");

        if (isMember) {
            System.out.println("Anda adalah member, dapatkan diskon 10% untuk setiap pembelian!");
        }

        System.out.println("\n===== MENU RESTO KAFE =====");
        System.out.println("1. Kopi Hitam - Rp 15,000");
        System.out.println("2. Cappuccino - Rp 20,000");
        System.out.println("3. Latte - Rp 22,000");
        System.out.println("4. Teh Tarik - Rp 12,000");
        System.out.println("5. Roti Bakar - Rp 10,000");
        System.out.println("6. Mie Goreng - Rp 18,000");
        System.out.println("==========================");
        System.out.println("Silakan pilih menu yang Anda inginkan.");
    }

    public static int hitungTotalHarga12 (int pilihanMenu, int banyakItem) {
        int [] hargaItems = {15000, 20000, 22000, 12000, 10000, 18000};

        int hargaTotal = hargaItems[pilihanMenu - 1] * banyakItem;
        return hargaTotal;
    }
    
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Menu("Andi", true);

        System.out.print("\n Masukkan nomor menu yang ingin Anda pesan: ");
        int pilihanMenu = sc.nextInt();
        System.out.print("Masukkan jumlah item yang ingin dipesan: ");
        int banyakItem = sc.nextInt();

        int totalBayar = hitungTotalHarga12(pilihanMenu, banyakItem);

        System.out.println("Total harga untuk pesanan Anda: Rp" + totalBayar);
        sc.close();
    }
}
```
#### 2.3.2 Hasil Running / Screenshot Output
Berikut adalah contoh *tampilan* setelah program dijalankan:

![Percobaan 3](Kafe3.png)

#### 2.3.3 Jawaban Pertanyaan / Pertanyaan Refleksi
* **Pertanyaan 1:** Sebutkan tipe data nilai kembalian dan parameter fungsi `hitungTotalHarga12` serta arti masing-masing parameter dalam konteks program kafe. Bandingkan dengan fungsi `Main()` yang bertipe `void`. Kapan suatu fungsi membutuhkan nilai kembalian dan kapan tidak?
    * **Jawab:**  
        Fungsi `hitungTotalHarga12` menggunakan tipe data `int` karena hasil perhitungannya berupa bilangan bulat. 
        Parameter yang digunakan pada fungsi `hitungTotalHarga12`:
        * `int pilihanMenu` untuk menentukan menu yang dipilih.
        * `int banyakItem` untuk menentukan jumlah  pesanan.  

        Fungsi `Main()` menggunakan tipe data `void` karena `Main()` adalah titik awal program yang dijalankan Java, sehingga tidak ada bagian lain yang menunggu nilai kembaliannya.
        Suatu fungsi membutuhkan `return` ketika hasil dari fungsi tersebut ingin dipakai kembali di luar fungsi itu, sedangkan fungsi tidak membutuhkan `return` ketika fungsi itu hanya menampilkan suatu pesan.
* **Pertanyaan 2:** Lakukan dua percobaan berikut, lalu bandingkan hasilnya:  
    a. Panggil `hitungTotalHarga12` tanpa menyimpan nilai kembaliannya ke variabel `totalBayar`.  
    b. Hapus baris `return hargaTotal;` lalu kompilasi.
    Mana yang menimbulkan *error* dan mana yang tidak? Apa yang dapat disimpulkan tentang aturan penggunaan `return`?
    * **Jawab:** 
        * Tidak menimbulkan *error* jika nilai return tidak disimpan ke variabel `totalBayar`, tetapi pada bagian `System.out.println("Total harga untuk pesanan Anda: Rp" + totalBayar);` variabel totalBayar diganti dengan `hitungTotalHarga12(pilihanMenu, banyakItem);`
        * Menimbulkan *error* `This method must return a result of type int atau missing return statement` karena fungsi `hitungTotalHarga12` menggunakan tipe data `int` bukan `void`, artinya fungsi tersebut memerlukan `return`.    

        Kesimpulannya, fungsi yang menggunakan tipe data selain `void` perlu menggunakan nilai kembalian (`return`).  
* **Pertanyaan 3:** Jalankan program lalu masukkan nomor menu 7, kemudian 0. *Error* apa yang muncul dan apa penyebabnya? Selanjutnya, modifikasi program agar:
    a. Pengguna dapat memesan lebih dari satu jenis menu (misalnya menu 1 dan 3 sekaligus) dan program menampilkan total keseluruhan pesanan.
    b. Nomor menu di luar 1 sampai 6 ditolak dengan pesan "Menu tidak tersedia".
    * **Jawab:** Akan menimbulkan error `java.lang.ArrayIndexOutOfBoundsException:` karena nilai yang diinput berada di luar batas indeks array.  
        ```java
        import java.util.Scanner;

        public class Kafe12 {
            public static void Menu(String namaPelanggan, boolean isMember) {
                System.out.println("\nSelamat datang, " + namaPelanggan + "!");

                if (isMember) {
                    System.out.println("Anda adalah member, dapatkan diskon 10% untuk setiap pembelian!");
                }

                System.out.println("\n===== MENU RESTO KAFE =====");
                System.out.println("1. Kopi Hitam - Rp 15,000");
                System.out.println("2. Cappuccino - Rp 20,000");
                System.out.println("3. Latte - Rp 22,000");
                System.out.println("4. Teh Tarik - Rp 12,000");
                System.out.println("5. Roti Bakar - Rp 10,000");
                System.out.println("6. Mie Goreng - Rp 18,000");
                System.out.println("0. Keluar");
                System.out.println("==========================");
                System.out.println("Silakan pilih menu yang Anda inginkan.");
            }

            public static int hitungTotalHarga12 (int pilihanMenu, int banyakItem) {
                int [] hargaItems = {15000, 20000, 22000, 12000, 10000, 18000};

                int hargaTotal = hargaItems[pilihanMenu - 1] * banyakItem;
                return hargaTotal;
            }
            
            public static void main(String[] args) {
                Scanner sc = new Scanner(System.in);
                Menu("Andi", true);

                int pilihanMenu;
                int banyakItem = 0;
                int totalBayar = 0;
                do {
                    System.out.print("\nMasukkan nomor menu yang ingin Anda pesan: ");
                    pilihanMenu = sc.nextInt();
                    if (pilihanMenu == 0) {
                        break;
                    }
                    if (pilihanMenu < 1 || pilihanMenu > 6) {
                        System.out.println("Menu tidak tersedia");
                        continue;
                    }
                    System.out.print("Masukkan jumlah item yang ingin dipesan: ");
                    banyakItem = sc.nextInt();

                    totalBayar += hitungTotalHarga12(pilihanMenu, banyakItem);
                } while (true);

                System.out.println("Total harga untuk pesanan Anda: Rp" + totalBayar);
                sc.close();
            }
        }
        ```
* **Pertanyaan 4:** Buat fungsi baru `hitungDiskon (int total, String kodePromo, boolean isMember)` yang mengembalikan nominal diskon.  
    a. Jika `kodePromo` adalah "DISKON50", diskonnya 50%. Jika "DISKON30", diskonnya 30%. Selain itu, tampilkan "Kode promo invalid" dan tidak ada diskon dari kode promo.  
    b. Pelanggan member mendapat tambahan diskon 10%.  
    c. Fungsi `main` menampilkan total harga, besar diskon, dan total yang harus dibayar. (Petunjuk: perhatikan urutan operasi perkalian dan pembagian pada tipe int agar hasil diskon tidak terpotong).  
    * **Jawab:**
        ```java
        import java.util.Scanner;

        public class Kafe12 {
            public static void Menu(String namaPelanggan, boolean isMember) {
                System.out.println("\nSelamat datang, " + namaPelanggan + "!");
                if (isMember) {
                    System.out.println("Anda adalah member, dapatkan diskon 10% untuk setiap pembelian!");
                }
                System.out.println("\n===== MENU RESTO KAFE =====");
                System.out.println("1. Kopi Hitam - Rp 15,000");
                System.out.println("2. Cappuccino - Rp 20,000");
                System.out.println("3. Latte - Rp 22,000");
                System.out.println("4. Teh Tarik - Rp 12,000");
                System.out.println("5. Roti Bakar - Rp 10,000");
                System.out.println("6. Mie Goreng - Rp 18,000");
                System.out.println("0. Keluar");
                System.out.println("==========================");
                System.out.println("Silakan pilih menu yang Anda inginkan.");
            }

            public static int hitungTotalHarga12(int pilihanMenu, int banyakItem) {
                int[] hargaItems = {15000, 20000, 22000, 12000, 10000, 18000};

                int hargaTotal = hargaItems[pilihanMenu - 1] * banyakItem;
                return hargaTotal;
            }

            public static int hitungDiskon(int total, String kodePromo, boolean isMember) {
                int besarDiskon = 0;
                if (kodePromo.equalsIgnoreCase("DISKON50")) {
                    besarDiskon += total * 50 / 100;
                } else if (kodePromo.equalsIgnoreCase("DISKON30")) {
                    besarDiskon += total * 30 / 100;
                } 
                if (isMember) {
                    besarDiskon += total * 10 / 100;
                }
                return besarDiskon;
            }

            public static void main(String[] args) {
                Scanner sc = new Scanner(System.in);

                System.out.print("Masukkan nama: ");
                String namaPelanggan = sc.nextLine();
                System.out.print("Apakah member (y/n): ");
                boolean isMember = sc.nextLine().equalsIgnoreCase("y");
                System.out.print("Masukkan kode promo: ");
                String kodePromo = sc.nextLine();
                if (!kodePromo.equalsIgnoreCase("diskon50") && !kodePromo.equalsIgnoreCase("diskon30")) {
                    System.out.println("Kode promo invalid");
                }

                Menu(namaPelanggan, isMember);

                int pilihanMenu;
                int banyakItem;
                int totalBayar = 0;

                do {
                    System.out.print("\nMasukkan nomor menu yang ingin Anda pesan: ");
                    pilihanMenu = sc.nextInt();
                    if (pilihanMenu == 0) {
                        System.out.println("Terima kasih . . .");
                        break;
                    }
                    if (pilihanMenu < 1 || pilihanMenu > 6) {
                        System.out.println("Menu tidak tersedia");
                        continue;
                    }
                    System.out.print("Masukkan jumlah item yang ingin dipesan: ");
                    banyakItem = sc.nextInt();
                    if (banyakItem < 1) {
                        System.out.println("Item harus lebih dari 0!");
                        continue;
                    }

                    totalBayar += hitungTotalHarga12(pilihanMenu, banyakItem);

                } while (true);

                int besarDiskon = hitungDiskon(totalBayar, kodePromo, isMember);
                int totalSetelahDiskon = totalBayar - besarDiskon;

                System.out.println("\n===== RINCIAN PEMBAYARAN =====");
                System.out.println("Total harga  : Rp" + totalBayar);
                System.out.println("Besar diskon : Rp" + besarDiskon);
                System.out.println("Total bayar  : Rp" + totalSetelahDiskon);
                sc.close();
            }
        }
        ```
---

### 2.4 Percobaan 4: Fungsi Varargs
#### 2.4.1 Kode Program Java
```java
public class PengunjungCafe12 {
    static void daftarPengunjung(String... namaPengunjung) {
        System.out.println("Daftar Nama Pengunjung: ");
        for (int i = 0; i < namaPengunjung.length; i++) {
            System.out.println("- " + namaPengunjung[i]);
        }
    }

    public static void main(String[] args) {
        daftarPengunjung("Ali", "Budi", "Citra");
        daftarPengunjung("Andi");
        daftarPengunjung("Doni", "Eti", "Fahmi", "Galih");
    }
}
```
#### 2.4.2 Hasil Running / Screenshot Output
Berikut adalah contoh tampilan *output* setelah program dijalankan:

![Percobaan 4](PengunjungCafe.png)

#### 2.4.3 Jawaban Pertanyaan / Pertanyaan Refleksi
* **Pertanyaan 1:** Jelaskan arti penulisan parameter `String... namaPengunjung` pada Percobaan 4. Berapa banyak argumen yang boleh dikirim ke fungsi tersebut? Buktikan dengan memanggil `daftarPengunjung()` tanpa argumen: apakah program *error* saat kompilasi, *error* saat dijalankan, atau tetap berjalan? Bagaimana outputnya?
    * **Jawab:** `String... namaPengunjung` adalah parameter varargs yang memungkinkan sebuah fungsi menerima argumen berupa String. Jumlah argumen bisa 0 atau lebih. Ketika memanggil `daftarPengunjung()` tanpa argumen, program tetap berjalan dengan menghasilkan output: `Daftar Nama Pengunjung: `. Tidak ada nama yang ditampilkan karena tidak ada argumen yang dikirimkan.
* **Pertanyaan 2:** Di dalam fungsi, `namaPengunjung()` diperlakukan sebagai array. Buktikan  hal tersebut dengan dua cara berikut:  
    a. Modifikasi fungsi `daftarPengunjung` menggunakan perulangan `for-each`.  
    b. Jalankan pemanggilan pada potongan kode berikut:
    ```java
    String[] tamu = {"Ali", "Budi", "Citra"};
    daftarPengunjung(tamu);
    ``` 
    Apa yang dapat disimpulkan tentang hubungan antara parameter varargs dan array?
    * **Jawab:**  
        a. Menggunakan perulangan for-each
        ```java
        static void daftarPengunjung(String... namaPengunjung) {
            System.out.println("Daftar Nama Pengunjung: ");
            
            for (String nama : namaPengunjung) {
                System.out.println("- " + nama);
            }
        }
        ```
        b. Program tidak error dan outputnya sama seperti `daftarPengunjung("Ali", "Budi", "Citra")`:
        ```java
        Daftar Nama Pengunjung: 
        - Ali
        - Budi
        - Citra
        ```
        Kesimpulannya, parameter varargs pada dasaarnya adalah array `String[]`. Di dalam fungsi, varargs diperlakukan seperti array (punya `.length`, bisa diakses dengan `namaPengunjung[i]`, dan bisa memakai `for-each`). Bedanya, varargs lebih praktis karena pemanggil boleh menulis argumen satu persatu tanpa membuat array dulu, atau boleh juga langsung mengirim sebuah array.
* **Pertanyaan 3:** Ubah fungsi menjadi `daftarPengunjung(int nomorMeja, String... namaPengunjung)` sehingga dapat menampilkan nomor meja beserta daftar pengunjungnya. Kemudian coba ubah deklarasinya menjadi kedua bentuk berikut, lalu kompilasi:
    a. `(String... namaPengunjung, int nomorMeja)`
    b. `(String... namaPengunjung, int... nomorMeja)`
    Berdasarkan hasilnya, sebutkan dua aturan penulisan parameter varargs di Java.
    * **Jawab:**
        ```java
        static void daftarPengunjung(int nomorMeja, String... namaPengunjung) {
            System.out.println("Meja nomor " + nomorMeja);
            System.out.println("Daftar Nama Pengunjung: ");
            for (String nama : namaPengunjung) {
                System.out.println("- " + nama);
            }
        }

        public static void main(String[] args) {
            daftarPengunjung(1, "Ali", "Budi", "Citra");
            daftarPengunjung(2, "Andi");
        }
        ```
        Output yang dihasilkan:
        ```java
        Meja nomor 1
        Daftar Nama Pengunjung: 
        - Ali
        - Budi
        - Citra
        Meja nomor 2
        Daftar Nama Pengunjung: 
        - Andi
        ```
        Dua aturan varargs di Java:
        1. Varargs harus jadi parameter paling terakhir.
        2. Dalam satu fungsi hanya boleh ada satu parameter varargs.
* **Pertanyaan 4:** Buat fungsi `hitungTotalBelanja(int... harga)` yang mengembalikan jumlah seluruh harga yang dikirimkan. Uji fungsi tersebut dengan 1, 3, dan 5 argumen, lalu tampilkan hasilnya di fungsi `main`.
    * **Jawab:** 
        ```java
        static int hitungTotalBelanja(int... harga) {
            int total = 0;
            for (int h : harga) {
                total += h;
            }
            return total;
        }

        public static void main(String[] args) {
            System.out.println("1 argumen: Rp" + hitungTotalBelanja(15000));
            System.out.println("3 argumen: Rp" + hitungTotalBelanja(15000, 20000, 12000));
            System.out.println("5 argumen: Rp" + hitungTotalBelanja(10000, 15000, 20000, 12000, 18000));
        }
        ```
        Output yang dihasilkan:
        ```java
        1 argumen: Rp15000
        3 argumen: Rp47000
        5 argumen: Rp75000
        ```
- - -

### 2.5 Percobaan 5: Pembuatan Kode Program dengan Fungsi versus Tanpa Fungsi
#### 2.5.1 Kode Program Java
```java
import java.util.Scanner;

public class HitungBalok12 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int p, l, t, L, vol;

        System.out.print("Masukkan panjang: ");
        p = sc.nextInt();
        System.out.print("Masukkan lebar: ");
        l = sc.nextInt();
        System.out.print("Masukkan tinggi: ");
        t = sc.nextInt();

        L = hitungLuas(p, l);
        System.out.println("Luas persegi panjang adalah " + L);
        vol = hitungVolume(t, p, l);
        System.out.println("Volume balok adalah " + vol);
        sc.close();
    }

    static int hitungLuas(int pjg, int lb) {
        int Luas = pjg * lb;
        return Luas;
    }

    static int hitungVolume(int tinggi, int a, int b) {
        int volume = hitungLuas(a, b) * tinggi;
        return volume;
    }
}
```
#### 2.5.2 Hasil Running / Screenshot Output
Berikut adalah contoh tampilan *output* setelah program dijalankan:

![Percobaan 5](HitungBalok.png)

#### 2.5.3 Jawaban Pertanyaan / Pertanyaan Refleksi
* **Pertanyaan 1:** Jalankan program `HitungBalokNo12` versi tanpa fungsi dan versi dengan fungsi menggunakan input panjang = 4, lebar = 3, dan tinggi = 5. Apakah outputnya sama? Uraikan urutan eksekusi pada versi dengan fungsi, mulai dari program dijalankan sampai luas persegi panjang dan volume balok tampil, termasuk saat fungsi `hitungLuas` dipanggil dari dalam ``hitungVolume``.
    * **Jawab:** Output akan tetap sama.
        ```java
        Luas persegi panjang adalah 12
        Volume balok adalah 60
        ```
        Urutan eksekusi pada versi dengan fungsi:
        1. Program akan menginput panjang, lebar, dan tinggi.
        2. Program akan menjalankan `main()` dan menyimpan `p = 4`, `l = 3`, `t = 5`.
        3. `main()` memanggil `hitungLuas(p, l)`. Nilai 4 dan 3 dikirim ke `pjg` dan `lb`. Fungsi menghitung `4 * 3 = 12`, lalu `return 12` kembali ke `main()` dan disimpan di `L`. Program menampilkan `Luas persegi panjang adalah 12`.
        4. `main()` memanggil `hitungVolume(t, p, l)`. Nilainya masuk ke `tinggi = 5`, `a = 4`, `b = 3`.
        5. Di dalam `hitungVolume`, program memanggil `hitungLuas(a, b)`, yaitu `hitungLuas(4, 3)`. `hitungVolume` menunggu sebentar, sementara `hitungLuas` menghitung dan mengembalikan `12`.
        6. `hitungVolume` melanjutkan: `12 * 5 = 60`, lalu `return 60` ke `main()` dan disimpan di `vol`.
        7. Program menampilkan `Volume balok adalah 60`, kemudian selesai.
* **Pertanyaan 2:** Perhatikan program berikut. Tanpa menjalankannya, tuliskan output program tersebut, lalu jalankan untuk memeriksa jawaban Anda. Jelaskan urutan pemanggilan fungsi yang terjadi pada baris 18 sampai 21.
    ```java
    public class LacakFungsi {
        static int kali2(int x) {
            return x * 2;
        }

        static int tambah(int a, int b) {
            return a + b;
        }

        static void cetak(int n) {
            for (int i = n; i > 0; i -= 2) {
                System.out.print(i + " ");
            }
            System.out.println();
        }

        public static void main(String[] args) {
            int a = kali2(3);
            int b = tambah(a, kali2(1));
            cetak(b);
            cetak(tambah(b, -a) + 1);
        }
    }
    ```
    * **Jawab:** Output program:
        ```java
        8 6 4 2
        3 1
        ```
        Urutan pemanggilan:
        1. Baris 18 `int a = kali2(3);`: `kali2(3)` mengembalikan `3 * 2 = 6`, jadi `a = 6`.
        2. Baris 19 `int b = tambah(a, kali2(1));`: argumen dihitung lebih dulu `kali2(1) = 2`, lalu `tambah(6, 2) = 8`, jadi `b = 8`.
        3. Baris 20 `cetak(b);`: `cetak(8)` i mulai dari 8 dan turun 2 setiap putaran selama `i > 0`, sehingga mencetak `8 6 4 2`. 
        4. Baris 21 `cetak(tambah(b, -a) + 1);`: dihitung dari dalam ke luar `-a = -6`, `tambah(8, -6) = 2`, `2 + 1 = 3`, lalu `cetak(3)` mencetak `3 1`.
* **Pertanyaan 3:** Fungsi `hitungVolume` dideklarasikan dengan urutan parameter `(int tinggi, int a, int b)` dan dipanggil dengan `hitungVolume`(t, p, l). Jika pemanggilan diubah menjadi `hitungVolume(p, l, t)`, apakah hasilnya berbeda? Mengapa? Berikan satu contoh fungsi lain yang hasilnya menjadi salah jika urutan argumennya tertukar. Apakah compiler dapat mendeteksi kesalahan tersebut? Bandingkan dengan pemanggilan `Menu(true, "Andi")` di Percobaan 2.
    * **Jawab:** Hasilnya sama, tetapi maknanya berbeda. Jika `hitungVolume(p, l, t)`, maka `p` masuk ke `tinggi`, `l` masuk ke `a`, `t` masuk ke `b`. Program jadi menghitung `hitungLuas(l, t) * p`, yaitu `3 * 5 * 4 = 60`. Hasilnya sama karena perkalian tidak peduli urutan. Tapi panjang jadi dianggap tinggi, jika rumusnya diubah, hasilnya akan salah.
    Contoh fungsi yang hasilnya salah jika urutan terukar:
    ```java
    static int kurang(int a, int b) {
        return a - b;
    }
    ```
    `kurang(10, 3)` hasilnya `7`, tapi `kurang(3, 10)` hasilnya `-7`. Contoh lain, `hitungTotalHarga12(pilihanMenu, banyakItem)`: kalau tertukar, pesanan "menu 2 sebanyak 3 porsi" berubah jadi "menu 3 sebanyak 2 porsi" dan harganya salah.
    Compiler tidak akan tahu, jika semua parameternya bertipe sama (`int`). Compiler hanya mengecek jumlah dan tipe argumen, bukan maksudnya. Program tetap jalan, hanya hasilnya salah tanpa ada peringatan.
    Pada percobaan 2 bagian `Menu(true, "Andi")` dapat terdeteksi error oleh compiler karena tipe datanya berbeda (`boolean` dan `String`, seharusnya `String` lalu `boolean`). Jadi urutan yang tertukar yang bisa langsung terdeteksi oleh compiler jika tipe datanya berbeda.
* **Pertanyaan 4:** Tambahkan fungsi `hitungLuasPermukaanBalok(int p, int l, int t)` yang memanfaatkan fungsi `hitungLuas`. Kemudian gunakan program tersebut untuk menghitung luas permukaan dan volume 3 balok dengan ukuran berbeda. Bandingkan jika hal yang sama dilakukan pada versi tanpa fungsi: versi mana yang kodenya lebih ringkas dan lebih mudah diperbaiki jika ada rumus yang salah? Jelaskan alasannya.
    * **Jawab:** Rumus permukaan balok: `2 × (p×l + p×t + l×t)`.    Fungsinya memanfaatkan hitungLuas untuk tiap sisi:
        ```java
        static int hitungLuasPermukaanBalok(int p, int l, int t) {
            return 2 * (hitungLuas(p, l) + hitungLuas(p, t) + hitungLuas(l, t));
        }
        ```
        Pada fungsi main dengan 3 balok berbeda:
        ```java
        System.out.println("Balok 1 (4,3,5): LP = " + hitungLuasPermukaanBalok(4, 3, 5) + ", V = " + hitungVolume(5, 4, 3));
        System.out.println("Balok 2 (2,2,2): LP = " + hitungLuasPermukaanBalok(2, 2, 2) + ", V = " + hitungVolume(2, 2, 2));
        System.out.println("Balok 3 (6,4,3): LP = " + hitungLuasPermukaanBalok(6, 4, 3) + ", V = " + hitungVolume(3, 6, 4));
        ```
        Output yang dihasilkan:
        ```java
        Balok 1 (4,3,5): LP = 94, V = 60
        Balok 2 (2,2,2): LP = 24, V = 8
        Balok 3 (6,4,3): LP = 108, V = 72
        ```
        Perbandingannya: 
        1. Tanpa fungsi, rumus harus ditulis ulang untuk setiap balok, akibatnya kode akan semakin panjang.
        2. Tanpa fungsi, lebih sulit diperbaiki.
        Jadi, disarankan menggunakan fungsi karena dapat mempermudah pengerjaan.
- - -

## 3. TUGAS
### 3.1 Tugas 1
#### 3.1.1 Kode Program Java
```java
import java.util.Scanner;

public class KubusLimas12 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int s, t, menu;

        do {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Luas Persegi");
            System.out.println("2. Volume Kubus");
            System.out.println("3. Luas Permukaan Kubus");
            System.out.println("4. Volume Limas Persegi");
            System.out.println("0. Keluar");
            System.out.print("Pilih menu: ");
            menu = sc.nextInt();
            switch (menu) {
                case 1:
                    System.out.println("\n--- LUAS PERSEGI ---");
                    System.out.print("Masukkan sisi: ");
                    s = sc.nextInt();
                    System.out.println("Luas persegi adalah " + luasPersegi(s));
                    break;
                case 2:
                    System.out.println("\n--- VOLUME KUBUS ---");
                    System.out.print("Masukkan sisi: ");
                    s = sc.nextInt();
                    System.out.println("Volume kubus adalah " + volumeKubus(s));
                    break;
                case 3:
                    System.out.println("\n--- LUAS PERMUKAAN KUBUS ---");
                    System.out.print("Masukkan sisi: ");
                    s = sc.nextInt();
                    System.out.println("Luas permukaan kubus adalah " + luasPermukaanKubus(s));
                    break;
                case 4:
                    System.out.println("\n--- VOLUME LIMAS PERSEGI ---");
                    System.out.print("Masukkan sisi: ");
                    s = sc.nextInt();
                    System.out.print("Masukkan tinggi: ");
                    t = sc.nextInt();
                    System.out.println("Volume limas persegi adalah " + volumeLimasPersegi(s, t));
                    break;
                default:
                    break;
            }
        } while (menu != 0);       
        sc.close();
    }

    static int luasPersegi(int s) {
        int luasPersegi = s * s;
        return luasPersegi;
    }

    static int volumeKubus(int s) {
        int volumeKubus = s * s * s;
        return volumeKubus;
    }

    static int luasPermukaanKubus(int s) {
        int luasPermukaanKubus = luasPersegi(s) * 6;
        return luasPermukaanKubus;
    }

    static double volumeLimasPersegi(int s, int t) {
        double volumeLimasPersegi = (double) luasPersegi(s) * t / 3;
        return volumeLimasPersegi;
    }
}
```
#### 3.1.2 Hasil Running / Screenshot Output
Berikut adalah contoh tampilan *output* setelah program dijalankan:

![Tugas 1](KubusLimas.png)

---

### 3.2 Tugas 2
#### 3.2.1 Kode Program Java
```java

import java.util.Scanner;

public class BankSampah12 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n;
        double harga = 3000;

        System.out.print("Masukkan jumlah nasabah: ");
        n = sc.nextInt();

        double[] setoran = inputSetoran(n, sc);

        tampilSetoran(setoran);

        double total = totalSetoran(setoran);
        System.out.println("\nTotal seluruh setoran: " + total + " kg");

        System.out.println("\n=== SALDO NASABAH ===");
        for (int i = 0; i < setoran.length; i++) {
            System.out.println("Nasabah ke-" + (i + 1) + ": Rp" + hitungSaldo(setoran[i], harga));           
        }

        int indeks = nasabahTerbanyak(setoran);
        System.out.println("\nNasabah dengan setoran terbanyak: Nasabah ke-" + (indeks + 1));
        System.out.println("Berat setoran: " + setoran[indeks] + " kg");
        sc.close();
    }

    static double[] inputSetoran(int n, Scanner sc) {
        double[] setoran = new double[n];
        for (int i = 0; i < n; i++) {
            System.out.print("Berat setoran nasabah ke-" + (i + 1) + ": ");
            setoran[i] = sc.nextDouble();
        }
        return setoran;
    }

    static void tampilSetoran(double[] setoran) {
        System.out.println("\n=== DATA SETORAN ===");
        for (int i = 0; i < setoran.length; i++) {
            System.out.println("Nasabah ke-" + (i + 1) + ": " + setoran[i] + " kg");
        }
    }

    static double totalSetoran(double[] setoran) {
        double total = 0;
        for (double berat : setoran) {
            total += berat;
        }
        return total;
    }

    static double hitungSaldo(double total, double harga) {
        double saldo = total * harga;
        return saldo;
    }

    static int nasabahTerbanyak(double[] setoran) {
        int indeksTerbesar = 0;
        for (int i = 1; i < setoran.length; i++) {
            if (setoran[i] > setoran[indeksTerbesar]) {
                indeksTerbesar = i;
            }
        }
        return indeksTerbesar;
    }
}
```

#### 3.2.2 Hasil Hasil Running / Screenshot Output
Berikut adalah contoh tampilan *output* setelah program dijalankan:

![Tugas 2](BankSampah.png)
---

### 3.3 Tugas 3
#### 3.3.1 Kode Program Java
1. Bagian A
```java
import java.util.Scanner;

public class RekapLaundry12 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String[] layanan = { "Cuci Kering", "Cuci Setrika", "Setrika Saja", "Express" };
        int[] harga = { 6000, 8000, 5000, 12000 };
        String[] hari = { "Senin", "Selasa", "Rabu", "Kamis", "Jumat", "Sabtu" };
        int[][] data = new int[4][6];

        inputData(data, layanan, hari, sc);

        tampilData(data, layanan, harga, hari);

        System.out.println("\n=== TOTAL BERAT PER LAYANAN ===");
        for (int i = 0; i < layanan.length; i++) {
            System.out.println(layanan[i] + ": " + totalPerLayanan(data, i) + " kg");
        }

        tampilLayananTerbanyak(data, layanan);

        System.out.println("\n=== HARI TERSIBUK ===");
        System.out.println("Hari: " + hari[hariTersibuk(data)]);

        hitungPendapatan(data, harga, layanan);
        sc.close();
    }

    static void inputData(int[][] data, String[] layanan, String[] hari, Scanner sc) {
        System.out.println("=== INPUT DATA LAUNDRY ===");
        for (int i = 0; i < layanan.length; i++) {
            System.out.println(layanan[i]);
            for (int j = 0; j < hari.length; j++) {
                System.out.print("Berat cucian hari " + hari[j] + " (kg): ");
                data[i][j] = sc.nextInt();
            }
            System.out.println();
        }
    }

    static void tampilData(int[][] data, String[] layanan, int[] harga, String[]  hari) {
        System.out.println("=== TABEL REKAP DATA LAUNDRY ===");
        System.out.printf("%-18s %-12s", "Layanan", "Harga/kg");
        for (int j = 0; j < hari.length; j++) {
            System.out.printf("%8s", hari[j]);
        }
        System.out.println();
        for (int i = 0; i < layanan.length; i++) {
            System.out.printf("%-18s Rp%-10d", layanan[i], harga[i]);
            for (int j = 0; j < hari.length; j++) {
                System.out.printf("%8d", data[i][j]);
            }
            System.out.println();
        }
    } 

    static int totalPerLayanan(int[][] data, int idxLayanan) {
        int totalPerLayanan = 0;
        for (int j = 0; j < data[0].length; j++) {
            totalPerLayanan += data[idxLayanan][j];
        }
        return totalPerLayanan;   
    }

    static void tampilLayananTerbanyak(int[][] data, String[] layanan) {
        int idxTerbanyak = 0;
        for (int i = 0; i < data.length; i++) {
            if (totalPerLayanan(data, i) > totalPerLayanan(data, idxTerbanyak)) { // i = idxLayanan
                idxTerbanyak = i;
            }
        }
        System.out.println("\n=== LAYANAN TERBANYAK ===");
        System.out.println("Nama layanan: " + layanan[idxTerbanyak]);
        System.out.println("Total berat: " + totalPerLayanan(data, idxTerbanyak));
    }

    static int hariTersibuk(int[][] data) {
        int idxHariTerbesar = 0;
        int totalTerbesar = 0;
        for (int j = 0; j < data[0].length; j++) {
            int totalHari = 0;
            for (int i = 0; i < data.length; i++) {
                totalHari += data[i][j];
            }
            if (totalHari > totalTerbesar) {
                totalTerbesar = totalHari;
                idxHariTerbesar = j;
            }
        }
        return idxHariTerbesar;
    }

    static void hitungPendapatan(int[][] data, int[] harga, String[] layanan) {
        int totalPendapatan = 0;
        System.out.println("\n=== PENDAPATAN LAUNDRY ===");
        for (int i = 0; i < data.length; i++) {
            int pendapatan = harga[i] * totalPerLayanan(data, i);
            totalPendapatan += pendapatan;
            System.out.println(layanan[i] + ": Rp" + pendapatan);
        }
        System.out.println("--------------------");
        System.out.println("Total pendapatan: Rp " + totalPendapatan);
    }
}
```

2. Bagian B
```java
import java.util.Scanner;

public class RekapLaundry12 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Masukkan jumlah layanan: ");
        int jumLayanan = sc.nextInt();
        String[] layanan = new String[jumLayanan];
        int[] harga = new int[jumLayanan];
        sc.nextLine();

        for (int i = 0; i < jumLayanan; i++) {
            System.out.println("Layanan ke-" + (i + 1));
            System.out.print("    Nama layanan: ");
            layanan[i] = sc.nextLine();
            System.out.print("    Harga per kg: Rp ");
            harga[i] = sc.nextInt();
            sc.nextLine();
        }
        
        System.out.print("Masukkan jumlah hari: ");
        int jumHari = sc.nextInt();
        String[] hari = new String[jumHari];
        for (int i = 0; i < jumHari; i++) {
            hari[i] = "hari ke-" + (i + 1);
        }
        int[][] data = new int[jumLayanan][jumHari];

        inputData(data, layanan, hari, sc);

        tampilData(data, layanan, harga, hari);

        System.out.println("\n=== TOTAL BERAT PER LAYANAN ===");
        for (int i = 0; i < layanan.length; i++) {
            System.out.println(layanan[i] + ": " + totalPerLayanan(data, i) + " kg");
        }

        tampilLayananTerbanyak(data, layanan);

        System.out.println("\n=== HARI TERSIBUK ===");
        System.out.println("Hari: " + hari[hariTersibuk(data)]);

        hitungPendapatan(data, harga, layanan);
        sc.close();
    }

    static void inputData(int[][] data, String[] layanan, String[] hari, Scanner sc) {
        System.out.println("=== INPUT DATA LAUNDRY ===");
        for (int i = 0; i < layanan.length; i++) {
            System.out.println(layanan[i]);
            for (int j = 0; j < hari.length; j++) {
                System.out.print("Berat cucian " + hari[j] + " (kg): ");
                data[i][j] = sc.nextInt();
            }
            System.out.println();
        }
    }

    static void tampilData(int[][] data, String[] layanan, int[] harga, String[]  hari) {
        System.out.println("=== TABEL REKAP DATA LAUNDRY ===");
        System.out.printf("%-15s %-12s", "Layanan", "Harga/kg");
        for (int j = 0; j < hari.length; j++) {
            System.out.printf("%-12s", hari[j]);
        }
        System.out.println();
        for (int i = 0; i < layanan.length; i++) {
            System.out.printf("%-15s Rp%-10d", layanan[i], harga[i]);
            for (int j = 0; j < hari.length; j++) {
                System.out.printf("%-12d", data[i][j]);
            }
            System.out.println();
        }
    } 

    static int totalPerLayanan(int[][] data, int idxLayanan) {
        int totalPerLayanan = 0;
        for (int j = 0; j < data[0].length; j++) {
            totalPerLayanan += data[idxLayanan][j];
        }
        return totalPerLayanan;   
    }

    static void tampilLayananTerbanyak(int[][] data, String[] layanan) {
        int idxTerbanyak = 0;
        for (int i = 0; i < data.length; i++) {
            if (totalPerLayanan(data, i) > totalPerLayanan(data, idxTerbanyak)) { // i = idxLayanan
                idxTerbanyak = i;
            }
        }
        System.out.println("\n=== LAYANAN TERBANYAK ===");
        System.out.println("Nama layanan: " + layanan[idxTerbanyak]);
        System.out.println("Total berat: " + totalPerLayanan(data, idxTerbanyak));
    }

    static int hariTersibuk(int[][] data) {
        int idxHariTerbesar = 0;
        int totalTerbesar = 0;
        for (int j = 0; j < data[0].length; j++) {
            int totalHari = 0;
            for (int i = 0; i < data.length; i++) {
                totalHari += data[i][j];
            }
            if (totalHari > totalTerbesar) {
                totalTerbesar = totalHari;
                idxHariTerbesar = j;
            }
        }
        return idxHariTerbesar;
    }

    static void hitungPendapatan(int[][] data, int[] harga, String[] layanan) {
        int totalPendapatan = 0;
        System.out.println("\n=== PENDAPATAN LAUNDRY ===");
        for (int i = 0; i < data.length; i++) {
            int pendapatan = harga[i] * totalPerLayanan(data, i);
            totalPendapatan += pendapatan;
            System.out.println(layanan[i] + ": Rp" + pendapatan);
        }
        System.out.println("--------------------");
        System.out.println("Total pendapatan: Rp " + totalPendapatan);
    }
}
```

#### 3.3.2 Hasil Running / Screenshot Output
Berikut adalah contoh tampilan *output* setelah program dijalankan:

![Tugas 3](RekapLaundryB.png)

---

## 4. KESIMPULAN
* Fungsi adalah potongan kode bernama yang bisa dipanggil berkali-kali, sehingga kode lebih singkat, rapi, dan cukup diperbaiki di satu tempat. Fungsi yang dipanggil dari `main()` harus `static`, dan program selalu mulai dari `main()` tanpa peduli urutan penulisan fungsi.
* Parameter adalah variabel penerima di fungsi, argumen adalah nilai yang dikirim saat memanggil. Keduanya harus cocok dalam jumlah, urutan, dan tipe. Urutan yang tertukar ketahuan compiler hanya kalau tipenya berbeda, kalau sama hasilnya salah tanpa peringatan.
* Java mengirim salinan nilai ke parameter, jadi mengubah parameter di dalam fungsi tidak mengubah variabel asli di `main()`.
* Fungsi `void` hanya menjalankan tugas, sedangkan fungsi bertipe lain wajib pakai `return` supaya hasilnya bisa dipakai lagi. Fungsi juga bisa memanggil fungsi lain, seperti `hitungVolume` yang memakai `hitungLuas`.
* Varargs (`tipe... nama`) menerima 0 argumen atau lebih dan dianggap array di dalam fungsi. Varargs harus jadi parameter terakhir dan hanya boleh satu per fungsi.
* Input pengguna perlu dicek dulu (misalnya nomor menu 1 sampai 6) supaya tidak muncul `ArrayIndexOutOfBoundsException`.
* Array bisa dikirim ke dan dikembalikan dari fungsi, jadi proses seperti input, tampil, cari terbesar, dan hitung total bisa dipisah per fungsi. Hasilnya program lebih rapi dan mudah dirawat daripada semuanya ditulis di `main()`.