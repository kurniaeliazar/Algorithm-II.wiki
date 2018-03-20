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