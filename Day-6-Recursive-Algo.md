Recursive
##DEFINISI REKURSIF 
 
Rekursif berarti suatu proses yang memanggil dirinya sendiri. Dalam rekursif sebenarnya terkandung  pengertian prosedur atau fungsi. Rekursif merupakan teknik pemrograman yang penting, dan beberapa bahasa pemrograman mendukung keberadaan proses rekursif ini. 
Pemanggilan prosedur atau fungsi ke dirinya sendiri bisa berarti proses yang mungkin berulang yang tidak bisa diketahui kapan akan berakhir. Dalam pemakaian sehari-hari, rekursif merupakan teknik pemrograman yang berdayaguna untuk digunakan pada pekerjaan pemrograman dengan mengeksperisikannya ke dalam suku-suku dari program lain dengan menambahkan langkah-langkah sejenis. 
## Algoritma
```
Judul   : Fungsi Untuk menghitung bilangan faktorial dengan cara rekursif 
Kamus   : N : integer {nilai yang akan diinput} 
          FAKT : integer {nama fungsi sekaligus sebagai variabel penampung 
                 hasil perhitungan faktorial} 
Algoritma : 
Function FAKT(N : integer):integer; 
        if  N = 0 then    
            FAKT ← 1  {persamaan 1}   
        Else   
            FAKT ← N * FAKT(N-1)  {persamaan 2}  
        Endif 
End Fuction 
 
Pemanggil fungsi : 
Input N 
IF N < 0 THEN 
   Output “Nilai factorial tidak dapat dihitung” 
ELSE  
   Output(FAKT(N)) 
ENDIF 
```