## Merging and Spliting files

## Merging
Proses penggabungan dua buah file atau lebih menjadi satu buah file dengan susunan tertentu (berdasarkan kunci)

### Merging file dengan kondisi data tidak terurut
- Merging dilakukan di awal file
- Merging dilakukan diakhir file
### Merging file dengan kondisi data terurut
- Operator OR
- Operator AND

## Splitting
Proses pemisahan satu buah file menjadi dua buah file atau lebih dengan susunan tertentu (berdasarkan kunci)
- Splitting dengan Pemenggalan
- Splitting dengan Pengelompokan

## Algoritma
```
Judul: Algoritma Merging File A dengan File B, disimpan di File A 
Kamus :
Type Rekaman:<nilai : integer> 
File_A : Sequential File of   
         (*) RekA : Rekaman  
         (1) : <0> 
File_B : Sequential File of   
         (*) RekB : Rekaman  
         (1) : <0> 
EOF : Boolean (True jika Nilai = 0) 
Algoritma : 
{Menyiapkan file_Nilai untuk di baca}   
REWRITE(File_A, RekA)    
OPEN(File_B, RekB)    
IF EOF(file_B)   
THEN Output “File Kosong”   
ELSE   
REPEAT        
      WRITE (File_A,RekB)        
      READ(File_B,RekB)   
UNTIL EOF(File_B) 
CLOSE(File_A) {Tutup file}     
CLOSE(File_B) 
```
```
Judul: Algoritma Merging Versi OR 
Kamus :
Type Rekaman:<nilai : integer> 
File_A : Sequential File of   
         (*) RekA : Rekaman  
         (1) : <0> 
File_B : Sequential File of   
         (*) RekB : Rekaman  
         (1) : <0>
File_C : Sequential File of
         (*) RekC : Rekaman
         (1) : <0> 
EOF : Boolean (True jika Nilai = 0) 
Algoritma : 
OPEN(File_A,RekA)
OPEN(File_B,RekB)
REWRITE(File_C)
      WHILE not EOF(File_A) OR not EOF(File_B)
      DO
         IF (RekA.Nilai < RekB.Nilai)
         THEN
              WRITE(File_C,RekA)
              READ(File_A,RekA)
         ELSE
              WRITE(File_C,RekB)
              READ(File_B,RekB)
         END IF
      END WHILE
CLOSE(File_A)
CLOSE(File_B)
CLOSE(File_C) 
```
```
Judul: Algoritma Pemisahan dengan pemenggalan (NIP < 100 atau NIP >=200)  
Kamus :
Type Rekaman:<NIP : integer, GOL : Char > 
File_Pegawai : Sequential File of
         (*) RekPeg : Rekaman
         (1) : <0,’’> 
File_B : Sequential File of   
         (*) RekB : Rekaman  
         (1) : <0,’’> 
File_C : Sequential File of
         (*) RekC : Rekaman
         (1) : <0,’’> 
EOF : Boolean (True jika RekPeg = <0,’’>) 
Algoritma : 
OPEN(File_Pegawai,RekPeg)
REWRITE(File_B)
REWRITE(File_C)
IF EOF(File_Pegawai)
THEN Output “File Kosong” 
ELSE
     REPEAT
           IF (RekPeg.NIP < 100)
           THEN
                WRITE(File_B,RekPeg)
           ELSE
                WRITE(File_C,RekPeg)
           END IF
           READ(File_Pegawai,RekPeg)
     UNTIL EOF(File_Pegawai)
CLOSE(File_Pegawai)
CLOSE(File_B)
CLOSE(File_C)
```