# JOBSHEET 14 - FUNGSI REKURSIF

**Identitas Mahasiswa:**
* **Nama:** Dimas Wahyu Ramadhani
* **NIM:** 264107020104
* **Kelas / No. Presensi:** 1D / 12

___

## 1. TUJUAN PRAKTIKUM

Berikut adalah tujuan pelaksanaan praktikum pada bab ini:

1. Mahasiswa memahami konsep fungsi rekursif.
2. Mahasiswa mampu mengimplementasikan fungsi rekursif dalam kode program.
- - -

## 2. HASIL PERCOBAAN & ANALISIS
### 2.1 Percobaan 1: Fungsi Faktorial secara Rekursif dan Iteratif
#### 2.1.1 Kode Program Java
```java
public class Percobaan1 {
    static int faktorialRekursif(int n) {
        if (n == 0) {
            return (1);
        } else {
            return (n * faktorialRekursif(n - 1));
        }
    }

    static int faktorialIteratif(int n) {
        int faktor = 1;
        for (int i = 0; i >= 1; i--) {
            faktor = faktor * i;
        }
        return faktor;
    }

    public static void main(String[] args) {
        System.out.println(faktorialRekursif(5));
        System.out.println(faktorialIteratif(5));
    }
}
```

#### 2.1.2 Hasil Running
Berikut adalah contoh tampilan *output* setelah program dijalankan:

[Percobaan 1](Percobaan1.png)

#### 2.1.3 Jawaban Pertanyaan / Pertanyaan Refleksi
* **Pertanyaan 1:** Apa yang dimaksud dengan fungsi rekursif? Tunjukkan bagian Base Case dan Recursion Call pada fungsi `faktorialRekursif()` serta jelaskan kegunaan masing-masing.
    * **Jawab:** Fungsi rekursif adalah fungsi yang memanggil dirinya sendiri untuk menyelesaikan suatu permasalahan sampai mencapai kondisi tertentu.
        1. Base Case: `if (n == 0) { return 1; }`. Berfungsi sebagai kondisi untuk menghentikan proses rekursif. Jika nilai b mencapai 0, maka fungsi akan mengembalikan nilai 1 sehingga tidak dapaat melakukan pemanggilan fungsi lagi.
        2. Recursion Call: `return (n * faktorialRekursif(n - 1));`. Berfungsi untuk memanggil fungsi `faktorialRekursif()` kembali dengan nilai n yang dikurangi 1. Proses ini akan terus berulang sampai nilai n mencapai 0.  

        Jadi, Base Case berfungsi untuk menghentikan perulangan rekursif, sedangkan Recursion Call berfungsi untuk menjalankan proses perhitungan secara berulang.
* **Pertanyaan 2:** Jalankan program dengan nilai n = 0, 1, dan 5. Bandingkan hasil dari fungsi `faktorialRekursif()` dan `faktorialIteratif()`. Jelaskan perbedaan alur eksekusi kedua fungsi tersebut.
    * **Jawab:** Kedua fungsi menghasilkan nilai yang sama karena menggunakan rumus perhitungan faktorial yang sama.
        | Nilai n | Faktorial Rekursif | Faktorial Iteratif |
        | --- | --- | --- |
        | 0 | 1 | 1 |
        | 1 | 1 | 1 |
        | 5 | 120 | 120 |
        Perbedaannya:
        1. Rekursif: fungsi memanggil dirinya sendiri dengan nilai n yang semakin kecil sampai mencapai Base Case. Setelah itu, hasil perhitungan dikembalikan secara bertahap.
        2. Iteratif: perhitungan dilakukan menggunakann perulangan for dari nilai n sampai 1. Hasilnya langsung dikalikan secara bertahap tanpa memanggil fungsi berulang kali.
* **Pertanyaan 3:** Tanpa menjalankan program, jabarkan trace face ekspansi dan fase substitusi dari pemanggilan `faktorialRekursif(4)`. Kemudian jalankan program untuk memeriksa hasilnya.
    * **Jawab:** 
        1. Fase ekspansi: fungsi akan terus memanggil dirinya sendiri sampai mencapai Base Case (n = 0). Ketika mencapai `faktorialRekursif(0)`, fungsi mengembalikan nilai `.
            ```text
            faktorialRekursif(4)
            = 4 * faktorialRekursif(3)
            = 4 * 3 * faktorialRekursif(2)
            = 4 * 3 * 2 * faktorialRekursif(1)
            = 4 * 3 * 2 * 1 * faktorialRekursif(0)
            ```
        2. Fase substitusi: setelah mencapai Base Case, hasil perhitungan dikembalikan secara bertahap. Jadi, hasil dari `faktorialRekursif(4)` adalah 24.
            ```text
            faktorialRekursif(0) = 1
            faktorialRekursif(1) = 1 * 1 = 1
            faktorialRekursif(2) = 2 * 1 = 2
            faktorialRekursif(3) = 3 * 2 = 6
            faktorialRekursif(4) = 4 * 6 = 24
            ```
            Output yang dihasilkan:
            ```java
            24
            24
            ```
* **Pertanyaan 4:** Ubah Recursion Call dari `faktorialRekursif(n-1)` menjadi `faktorialRekursif(n+1)`, lalu jalankan program dengan n = 5. Jelaskan mengapa terjadi `StackOverFlowError` dan perbaiki kode program tersebut.
    * **Jawab:** `StackOverFlowError`terjadi karena pemanggilan fungsi rekursif tidak pernah mencapai Base Case. Ketika `n - 1` diubah menjadi `n + 1`, nilai `n` justru semakin bertambah.  
        Perbaikan kode: 
        ```java
        static int faktorialRekursif(int n) {
            if (n == 0) {
                return 1;
            } else {
                return (n * faktorialRekursif(n - 1));
            }
        }
        ```
---

### 2.2 Percobaan 2: Fungsi Perpangkatan secara Rekursif
#### 2.2.1 Kode Program Java
```java
import java.util.Scanner;

public class Percobaan2 {
    static int hitungPangkat(int x, int y) {
        if (y == 0) {
            return (1);
        } else {
            return (x * hitungPangkat(x, y - 1))   ;
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("Bilangan yang dihitung: ");
        int bilangan = sc.nextInt();
        System.out.println("Pangkat: ");
        int pangkat = sc.nextInt();

        System.out.println(hitungPangkat(bilangan, pangkat));
        sc.close();
    }
}
```

#### 2.2.2 Hasil Running
Berikut adalah contoh tampilan *output* setelah program dijalankan:

[Percobaan 2](Percobaan2.png)

#### 2.2.3 Jawaban Pertanyaan / Pertanyaan Refleksi
* **Pertanyaan 1:** Pada `Percobaan 2`, jelaskan kapan pemmanggilan fungsi rekursif `hitungPangkat()` berhenti. Tunjukkan bagian Base Case dan Recursion Call pada fungsi tersebut.
    * **Jawab:** Pemanggilan fungsi `hitungPangkat()` akan berhenti ketika nilai pangkat (y) sudah mencapai 0.
        1. Base Case: `if (y == 0) { return 1; }`. 
        2. Recursion Call: `return (x * hitungPangkat(x, y - 1));`.
* **Pertanyaan 2:** Prediksi hasil pemanggilan `hitungPangkat(5,0)` dan `hitungPangkat(0,5)`, kemudian jalankan program untuk memeriksa jawaban Anda. Jelaskan hasilnya.
    * **Jawab:** 
        1. `hitungPangkat(5,0)`. Hasilnya adalah 1 karena setiap bilangan yang dipangkatkan 0 akan menghasilkan 1.
            ```text
            hitungPangkat(5,0) = 1
            ```
        2. `hitungPangkat(0,5)`. Hasilnya adalah 0 karena angka 0 dikalikan dengan dirinya sendiri sebanyak 5 kali.
            ```text
            0 * 0 * 0 * 0 * 0 = 0
            ```
* **Pertanyaan 3:** Tambahkan kode program untuk mencetak deret perhitungan pangkatnya. Contoh: `hitungPangkat(2,5)` dicetak 2x2x2x2x2x2x1 = 32.
    * **Jawab:** 
        ```java
        static int hitungPangkat(int x, int y) {
            if (y == 0) {
                System.out.print("1");
                return 1;
            } else {
                System.out.print(x + "x");
                return (x * hitungPangkat(x, y - 1));
            }
        }
        ```
* **Pertanyaan 4:** Buatlah fungsi `hitungPangkatIteratif()` sebagai pembanding. Uji kedua fungsi menggunakan input yang sama dan bandingkan hasilnya. 
    * **Jawab:** 
        ```java
        static int hitungPangkatIteratif(int x, int y) {
            int hasil = 1;

            for (int i = 1; i <= y; i++) {
                hasil *= x;
            }
            return hasil;
        }
        ```
            Ketika melakukan pengujian menggunakan bilangan 2 dan pangkat 5, menghasilkan:
            ```text
            Rekursif: 32
            Iteratif: 32
            ```
            Perbedaannya adalah fungsi rekursif melakukan pemanggilan terhadap dirinya sendiri sampai pangkat mencapai 0, sedangkan fungsi iteratif menggunakan perulangan for untuk melakukan perkalian sebanyak nilai pangkat.
            
---

### 2.3 Percobaan 3: Perhitungan Saldo Investasi secara Rekursif
#### 2.3.1 Kode Program Java
```java
import java.util.Scanner;

public class Percobaan3 {
    static double hitungLaba(double saldo, int tahun) {
        if (tahun == 0) {
            return (saldo);
        } else {
            return (1.11 * hitungLaba(saldo, tahun - 1));
        }
    }
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Jumlah saldo awal: ");
        double saldoAwal = sc.nextDouble();
        System.out.print("Lamanya investasi (tahun): ");
        int tahun = sc.nextInt();

        System.out.println("Jumlah saldo setelah " + tahun + " tahun : ");
        System.out.println(hitungLaba(saldoAwal, tahun));
        sc.close();
    }
}
```

#### 2.3.2 Hasil Running
Berikut adalah contoh tampilan *output* setelah program dijalankan:

[Percobaan 3](Percobaan3.png)

#### 2.3.3 Jawaban Pertanyaan / Pertanyaan Refleksi
* **Pertanyaan 1:** Pada `Percobaan 3`, tunjukkan bagian Base Case dan Recursion Call pada fungsi `hitungLaba()` serta jelaskan kegunaan masing-masing.
    * **Jawab:**
        1. Base Case: `if (tahun == 0) { return saldo; }`. Berfungsi untuk menghentikan proses rekursif ketika lama investasi mencapai 0 tahun. Jika tidak ada tahun yang tersisa, fungsi akan mengembalikan saldo terakhir.
        2. Recursion Call: `return (1.11 * hitungLaba(saldo, tahun - 1));`. Berfungsi untuk memanggil fungsi `hitungLaba()` kembali dengan tahun yang dikurangi 1. Setiap pemanggilan akan menghitung saldo setelah mendapatkan laba sebesar 11%.
* **Pertanyaan 2:** Jabarkan trace fase ekspansi dan fase substitusi dari pemanggilan `hitungLaba(100000,3)`, kemudian jalankan program untuk memeriksa hasilnya.
    * **Jawab:**
        1. Fase ekspansi: fungsi akan terus memanggil dirinya sendiri dengan jumlah tahun yang semaking berkurang. Ketika mencapai tahun ke-0, fungsi akan mengembalikan saldo awal sebesar 100000.
            ```text
            hitungLaba(100000,3)
            = 1.11 * hitungLaba(100000,2)
            = 1.11 * 1.11 * hitungLaba(100000,1)
            = 1.11 * 1.11 * 1.11 * hitungLaba(100000,0)
            ```
        2. Fase substitusi: setelah mencapai Base Case, perhitungan dilakukan secara bertahap. Jadi, hasil akhir dari `hitungLaba(100000,3)` adalah Rp136763,10.
            ```text
            hitungLaba(100000,0) = 100000
            hitungLaba(100000,1)
            = 1.11 * 100000
            = 111000
            hitungLaba(100000,2)
            = 1.11 * 111000
            = 123210
            hitungLaba(100000,3)
            = 1.11 * 123210
            = 136763.1
            ```
* **Pertanyaan 3:** Prediksi hasil pemanggilan `hitungLaba(100000,0)` dan `hitungLaba(100000,1)`, kemudian buktikan dengan menjalankan program.
    * **Jawab:**
        1. `hitungLaba(100000,0)`: jika lama investasi adalah 0 tahun, saldo tidak mengalami penambahan laba karena belum ada waktu investasi.
        2. `hitungLaba(100000,1)`: jiika lama investasi adalah 1 tahun, saldo akan mendapatkan laba sebesar 11%.
* **Pertanyaan 4:** Modifikasi fungsi `hitungLaba()` agar persentase laba menjadi parameter tambahan. Uji program dengan saldo awal Rp100000, persentase laba 5% dan 10%, serta lama investasi 3 tahun. Bandingkan hasilnya.
    * **Jawab:**
        ```java
        static double hitungLaba(double saldo, int tahun, double persentase) {
            if (return == 0) {
                return saldo;
            } else {
                return ((1 + persentase) * hitungLaba(saldo, tahun - 1, persentase));
            }
        }
        ```
        | Persentase Laba | Saldo Akhir (3 tahun) |
        | --- | --- |
        | 5% | Rp115.762,50 |
        | 10% | Rp133.100 |
---

## 3. TUGAS
### 3.1 Tugas 1
#### 3.1.1 Kode Program Java
```java

```

#### 3.1.2 Hasil Running / Screenshot Output
Berikut adalah contoh tampilan *output* setelah program dijalankan:

[Tugas 1](.png)

---

#### 3.2.1 Kode Program Java
```java

```

#### 3.2.2 Hasil Running / Screenshot Output
Berikut adalah contoh tampilan *output* setelah program dijalankan:

[Tugas 2](.png)

---

## 4. KESIMPULAN
* Fungsi rekursif adalah fungsi yang memanggil dirinya sendiri sampai mencapai kondisi berhenti (Base Case).
* Fungsi rekursif dan iteratif dapat menghasilkan perhitungan yang sama, tetapi memiliki cara kerja berbeda.
* Rekursif dapat digunakan untuk menghitung faktorial, perpangkatan, dan saldo investasi.
* Base Case sangat penting agar proses rekursif berhenti dan tidak menyebabkan `StackOverflowError`.
* Dengan mempelajari percobaan ini, kita dapat memahami cara kerja rekursif dan penerapannya dalam program Java.