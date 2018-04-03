Recursive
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