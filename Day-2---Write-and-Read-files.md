### Write and Read Files

**Definisi file/arsip  sequential**
Arsip sequential adalah sekumpulan rekaman yang disimpan dalam media penyimpanan sekunder komputer, yang dapat diakses secara berurutan mulai dari rekaman pertama sampai dengan rekaman yang terakhir, rekaman per rekaman secara searah. Rekaman terakhir adalah rekaman fiktif, yang menandai akhir dari arsip yang disebut sebagai EOF (End Of File).
Setiap rekaman boleh berisi type dasar ataupun type terstruktur yang telah didefinisikan. Setiap rekaman strukturnya sama. Elemen dari rekaman disebut sebagai Field. Ada filed atau sekumpulan field rekaman yang karena kekhususannya dalam proses disebut sebagai Key. Jika key dari setiap rekaman tidak ada yang sama (unik), maka key menjadi identitas rekaman yang disebut sebagai Primary Key.

**Pendefinisian File Sequential**
Kamus data :
Type <nama_type> = record <nama-nama data dan tipenya>
<nama arsip> SeqFile of
  *) <nama_record> : <nama_type_record_yg_dibuat_di_atas>
  1) <mark>

Contohnya diketahui sebuah file sequential mahasiswa, dengan data rekamannya sebagai berikut : NRP, Nama dan IPK. Maka deklarasinya sebagai berikut :
Type Rekaman = record <NRP : string, nama : string, IPK : real>
  Mahasiswa SeqFile of 
    *) rek_mhs : Rekaman
    1) <’’,’’,999.99>

NO.	NAMA FUNGSI/ PROCEDURE	PARAMETER				KEGUNAAN
1.	Procedure OPEN		Input (NamaArsip, <rekaman>)		Untuk membuka file agar file dapat dibaca
2.	Procedure REWRITE	Input/Output (NamaArsip)		Untuk membuka file agar file dapat dibaca & direkam
3.	Procedure READ		Input (NamaArsip, rekaman_		Untuk membaca isi  file
4.	Procedure WRITE		Input/Output (NamaArsip, <rekaman>)	Untuk merekam pada arsip
5.	Procedure CLOSE		Input NamaArsip,)			Untuk menutup  file

* fopen
	Arsip=fopen(nama arsip fisik, “rb”); /*untuk pembacaan*/
	Arsip=fopen(nama arsip fisik, “wb”);/*untuk penulisan*/
Keterangan :
“rb”  r menyatakan buka arsip untuk pembacaan
      b mengindikasikan arsip biner
“wb”  w menyatakan buka arsip untuk penulisan
      b mengindikasikan arsip biner
contoh :
mhs = fopen(“mhs.dat”,”rb”);

* fread	fread(&rekaman, sizeof(rekaman), jumlah rekaman yang dibaca, arsip);
Contoh :
fread(&rekmhs, sizeof(rekmhs),1,mhs);
catatan :
jika rekaman bertipe string atau array, maka karakter “&” tidak boleh ditambahkan di depan rekaman

* fwrite	fwrite(&rekaman, sizeof(rekaman), jumlah rekaman yang dibaca, arsip);
Contoh :
fwrite(&rekmhs, sizeof(rekmhs), 1, mhs);
catatan :
jika rekaman bertipe string atau array, maka karakter “&” tidak boleh ditambahkan di depan rekaman

* fclose	fclose(arsip);
Contoh :
Fclose(mhs);

**Contoh Penyelesaian Kasus**
1. Membuat arsip data mahasiswa
Program Buat Arsip Mahasiswa

Kamus :
Type datamhs : record <nim : integer, nama : string, ip : real>

Mhs : sequential of
  *) Msiswa : datamhs
  1) <9999, “”, 999.999>

Algoritma :
rewrite(Mhs)
input(Msiswa.nim)
while (Msiswa.nim <> 9999) do
  input(Msiswa.nama, Msiswa.ip)
  write(Mhs, Msiswa)
  input(Msiswa.nim)
endwhile
close(Mhs)

2. Membaca record dari arsip data mahasiswa
Program Baca Arsip Mahasiswa

Kamus :
Type datamhs : record <nim : integer, nama : string, ip : real>

Mhs : sequential of
  *) Msiswa : datamhs
  1) <9999, “”, 999.999>

Algoritma :
open(Mhs, Msiswa)
while not EOF(Mhs) do
  read(Mhs, Msiswa)
  output(Msiswa.nim, Msiswa.nama, Msiswa.ip)
endwhile
close(Mhs)
