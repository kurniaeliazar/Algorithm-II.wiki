Updating
## Algoritma
```
Judul: Algoritma Updating data pada file sequential  
Kamus :
{Keytype adalah suatu type dari kunci rekaman,Valtype adalah type dari harga rekaman} 
{Keytype dan Valtype harus terdefinisi } 

type rekaman  :  < KeyIn : Keytype,  ValIn : Valtype > 
{KeyIn: kunci, ValIn: harga lain yang direkam}

ArsipLama, ArsipBaru : SEQFILE of
    {input terurut menurut kunci}
    (*)RekLama,RekBaru : rekaman
    (2)EOF   : <mark, Val> 
ArsipUpdate : SEQFILE of 
    {input terurut menurut kunci}
    (*)RekUpdate : rekaman
    (2)EOF   : <mark, Val>   
Algoritma : 
OPEN(ArsipLama, RekLama)
OPEN(ArsipBaru, RekBaru)
REWRITE(ArsipUpdate,RekUpdate) 
 
IF (EOF(ArsipLama) AND EOF(ArsipBaru)) THEN 
     ("Kasus-kosong") 
ELSE   
{baca record pertama pada ArsipLama dan ArsipBaru}  
     READ(ArsipLama,RekLama) 
     READ(ArsipBaru,RekBaru)
     WHILE (NOT EOF(ArsipLama) AND NOT EOF(ArsipBaru)) DO
         IF (RekLama.KeyIn=RekBaru.KeyIn) THEN 
              RekUpdate.KeyIn <- RekBaru.KeyIn    
       {atau} RekUpdate.KeyIn <- RekLama.KeyIn
              RekUpdate.ValIn <- RekUpdate.KeyIn 
              WRITE(ArsipUpdate,RekUpdate) 
              READ(ArsipLama,RekLama) 
              READ(ArsipBaru,RekBaru)
         ELSE IF (RekLama.KeyIn<=RekBaru.KeyIn) THEN     
              WRITE(ArsipUpdate,RekLama) 
              READ(ArsipLama,RekLama) 
         ELSE     
              WRITE(ArsipUpdate,RekBaru) 
              READ(ArsipBaru,RekBaru) 
         ENDIF   
         ENDIF  
      ENDWHILE

      WHILE (NOT EOF(ArsipLama)) DO   
           WRITE(ArsipUpdate,RekLama) 
           READ(ArsipLama,RekLama)
      ENDWHILE 

      WHILE (NOT EOF(ArsipBaru)) DO   
           WRITE(ArsipUpdate,RekBaru)  
           READ(ArsipBaru,RekBaru)
      ENDWHILE 
ENDIF 
CLOSE(ArsipLama) 
CLOSE(ArsipBaru) 
CLOSE(ArsipUpdate)                
```