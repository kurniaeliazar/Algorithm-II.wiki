## Variable
Variable adalah sebuah tempat untuk menyimpan sebuah value atau nilai. Pada dasarnya semua variable adalah mutable artinya value didalamnya dapat berubah - berubah namun jika nilai tersebut tidak akan pernah berubah dari mulai dia dibuat disebut dengan immutable/constanta. 

contoh immutable:
```
const double PHI = 3.14;
const int HOURS_PER_DAY = 24;
```

contoh mutable:
```
int result = 0;
```

### Bagian - bagian variable
* Nama Variable
Setiap variable memiliki nama atau identifier, digunakan untuk membedakan variable satu dengan yang lain. ( Analogi: Bayangkan jika memiliki banyak kotak untuk menyimpan sesuatu tapi tidak kita namai / labeli. Mungkin ketika mencari sesuatu kita akan bingung mencarinya.)

* Tipe Data
Setiap variable memiliki tipe data, tipe data ini menunjukan ukuran seberapa besar tempat sebuah variable. Ada dua jenis dari tipe data: 
1. Tipe data dasar: terdiri dari angka, karakter, logika
2. Tipe data bentukan: gabungan dari beberapa tipe dasar 

![](https://image.slidesharecdn.com/ei505variablesbroadcasts-session3-150503082955-conversion-gate02/95/ei505-variables-broadcasts-session-3-3-638.jpg?cb=1430641877)

## Array
Jika pada variable kita dapat menyimpan hanya satu buah nilai, namun dengan menggunakan array kita menyimpan beberapa nilai dengan tipe yang sama sekaligus dalam satu tempat. Sama seperti variable, array juga memiliki nama dan tipe, namun untuk mengisi dan mengakses nilai/value nya menggunakan indeks / []

- Untuk membuat array kita wajib mendefinisikan ukurannya terlebih dahulu
```
int arrayOfInts[5];
int array[] = {1,2,3};
```

- Untuk mengakses sebuah nilai dalam sebuah array kita menggunakan indeks []
```
array[0] = 10;
// array menjadi {10,2,3}
```

- Array multidimensi
Array multidimensi adalah sebuah array dengan dimensi lebih dari satu, 
```
int arrayM [2][2] = {{1,2},{3,4}};
``` 

## Function or Procedure
Function adalah sebuah code unit yang menggambarkan statement-statement yang dijalankan secara berurutan. Sebuah function dapat menerima beberapa argument dan value sebagai input, dan mengembalikan sebuah nilai sesuai tipe data dari functionnya itu sendiri atau tidak(void: ini yang disebut dengan procedure).
Setiap function memiliki type signature -- tipe dari argument dan tipe dari return. 

```cpp
#include <iostream>
int add2(int i);
    
int main() {
    std::cout << add2(2) << "\n"; // function call
    return 0; 
}

// function body
int add2(int i)
{
    int j = i + 2;
    return j;
}
```

pada contoh program diatas terdapat dua function yaitu function main dan function add2. 
- Function main
Function main adalah function yang wajib ada karena function ini wajib ada dalam sebuah program. Function main memiliki tipe int oleh karena itu pada akhir function terdapat statement return 0. Function main tidak memiliki argument. 

- Function add2
Function add2 wajib dideklarasikan diatas sebelum function main karena function add2 dipanggil oleh function main.
```
std::cout << add2(2) << "\n";
```
baris ini memiliki arti menampilkan sebuah nilai pada layar, nilai tersebut didapat dengan memanggil function add dengan memasukan sebuah argument dengan nilai 2, nilai 2 tersebut masuk sebagai nilai i dalam function add2, i kemudian ditambah 2 dan dimasukan ke j, kemudian j dikembalikan. nilai J ini yang akan ditampilkan pada layar.

jika program tersebut dibuat algoritma nya terlebih dahulu
### Struktur algoritma
- Judul: Algoritma Fungsi Tambah Dua
- Kamus: i,j: bilangan bulat
- Algoritma:
1. tambahkan nilai i dengan 2
2. masukan nilai setelah ditambah ke j
3. kembalikan nilai j
