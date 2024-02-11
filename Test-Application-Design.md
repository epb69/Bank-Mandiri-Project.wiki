# A. Main Componen Identification

## a. User Interface(UI):
      1. Tampilan registrasi
      2. Layar Login
      3. Dashboard Pengguna
      4. Tampilan sisa hutang dan tagihan
      5. Formulir pengajuan pinjaman

## b. Backend Services:
      1. Layanan manajemen pengguna
         a. Registrasi
         b. Login
         c. Logout
      2. Layanan manajemen pinjaman
         a. Informasi jumlah pinjaman
         b. Tenor
         c. Status
      3. Layanan notifikasi
         a. Pengiriman notifikasi melalui SMS dan email
         b. Notifikasi terkait status pinjaman dan pembayaran
      4. Layanan validasi dan pengolahan pinjaman
         a. Pemrosesan pengajuan pinjaman
         b. Informasi tentang jumlah pinjaman, tenor dan Status
         c. Kalkulasi sisa hutang dan pembayaran perbulan
         d. Pemberitahuan status pinjaman
      5. Manajemen Dokumen
         a. Pengelolaan dokumen seperti foto KTP dan foto selfie
         b. Upload dan penyimpanan dokumen pengguna
      6. Layanan Proses Pinjaman
         a. Pemrosesan aplikasi pinjaman
         b. Perhitungan kelayakan pinjaman
         c. Penentuan status pinjaman

## c. Database Service:
      Terdapat 3 tabel yang akan dibuat yaitu:
       1. Tabel pengguna
          Tabel pengguna yang berisikan:
          a. Nama Lengkap
          b. Alamat KTP
          c. Alamat Domisili
          d. Tempat Tanggal Lahir
          e. Pendidikan Terakhir
          f. Status pernikahan
          g. Nama Kantor
          h. Alamat Kantor
          i. Nomor Telepon Kantor
          j. Jabatan
          k. Lamanya bekerja(dalam tahun)
          l. Status Karyawan(Karyawan Tetap/Karyawan Kontrak)
          m. email
          n. Nomor Telepon Pribadi
          o. Upload foto KTP
          p. Upload foto selfie
          q. Kontak Darurat 1
          r. Kontak Darurat 2
       2. Tabel pinjaman
          Tabel pinjaman dengan informsai jumlah, tenor, status, dan catatan lainnya.
       3. Tabel notifikasi
          Tabel notifikasi dengan informasi pemberitahuan kepada pengguna.
       4. Tabel Dokumen
          Tabel dokumen dengan informasi foto KTP dan foto selfie pengguna.

 ## d. Integrasi Payment Gateway
       Integrasi dengan gateway pembayaran untuk pembayaran pinjaman.

 ## e. Servis Eksternal
      1. Email Service
         Pengiriman email pemberitahuan. Bisa menggunakan mailgun atau layanan lain yang serupa.
      2. Servis SMS
         Pengiriman pesan teks untuk pemberitahuan. Bisa menggunakan layalan SMS mailgun atau layanan lain yang serupa.
      3. Payment Gateway
         Proses pembayaran pinjaman melalui pihak ketiga.

# B. Teknologi dan Alat
     a. Frontend
        1. React Native atau flutter untuk pengembangan aplikasi mobile.
        2. Axios atau fetch untuk berkomunikasi dengan backend.

     b. Backend
        1. Node.js atau Django untuk pengembangan server.
        2. Express atau Django REST framework untuk membuat API Restful.
        3. MongoDB atau PostgreSQL sebagai database.
  
     c. Authentication
        1. JSON Web Tokens(JWT) untuk autentikasi.
   
     d. Tools
        1. Git
        2. Docker untuk kontainerisasi aplikasi
        3. Firebase Cloud Messaging(FCM) atau layanan notifikasi serupa lainya
        4. Alat pemantauan seperti Sentry atau Crashlytics

# C. Work Flow
![Flowchart app](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/Flowchart.png)
  ## a. Registrasi Pengguna
     1. Pengguna mengisi formulir registrasi yang berisi:
         a. Nama Lengkap
         b. Alamat KTP
         c. Alamat Domisili
         d. Tempat Tanggal Lahir
         e. Pendidikan Terakhir
         f. Status pernikahan
         g. Nama Kantor
         h. Alamat Kantor
         i. Nomor Telepon Kantor
         j. Jabatan
         k. Lamanya bekerja(dalam tahun)
         l. Status Karyawan(Karyawan Tetap/Karyawan Kontrak)
         m. email
         n. Nomor Telepon Pribadi
         o. Upload foto KTP
         p. Upload foto selfie
         q. Kontak Darurat 1
         r. Kontak Darurat 2
       System memvalidasi dan menyimpan informasi pengguna ke database.
 ## b. Login Pengguna
        Pengguna dengan memasukan email/nomor telepon dan password atau menggunakan biometric.
 ## c. Dashboard Pengguna
        Pengguna akan diarahkan ke dashboard pengguna dimana pengguna bisa melihat sisa hutang dan tagihan pada dashboard. Frontend mengirim permintaan ke backend untuk mendapatkan informasi tersebut.
 ## d. Pengajuan Pinjaman
         Pengguna mengisi formulir pengajuan pinjaman dengan jumlah dan tenor yang diinginkan. Jika proses peminjaman disetujui, pengguna diharuskan mengisi nomor rekening pribadi pengguna.
 ## e. Proses Peminjaman
          Peminjaman diproses oleh backend dan hasilnya dapat diterima atau ditolak. Parameter agar pengajuan diterima adalah pengguna diharuskan membayar peminjaman yang sebelumnya diajukan, setelah dilunasi pengguna baru bisa mengajukan pinjaman lagi.
 ## f. Batas Peminjaman Aktif
          Pengguna tidak dapat mengajukan pinjaman baru jika masih ada proses peminjaman yang belum selesai

# D. Keamanan
  ## a. Otentikasi dan Otorisasi
        Pengguna harus login untuk mengakses fungsi tertentu.




# E. Mockup Design User Interface(UI)
## a. Tampilan Registrasi
Pada tampilan Registrasi user diharuskan mengisi form data diri yang terdiri dari:
1. Nama Lengkap
#### ![Nama Lengkap](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/nama%20lengkap.png)
2. Alamat KTP
#### ![Alamat KTP](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/alamat%20ktp.png)
3. Alamat Domisili
#### ![Alamat Domisili](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/alamat%20domisili.png)
4. Tempat Tanggal Lahir
#### ![Tempat Tanggal Lahir](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/tempat%20tanggal%20lahir.png)
5. Pendidikan Terakhir
#### ![Pendidikan Terakhir](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/pendidikan%20terakhir.png)
6. Nama Kantor
#### ![Nama Kantor](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/nama%20kantor.png)
7. Alamat Kantor
#### ![Alamat Kantor](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/alamat%20kantor.png)
8. Nomor Telepon Kantor
#### ![Nomor Telepon Kantor](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/nomor%20telepon%20kantor.png)
9. Jabatan
#### ![Jabatan](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/jabatan.png)
10. Lama Bekerja(Dalam Tahun)
#### ![Lama Bekerja](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/lama%20bekerja.png)
11. Status Karyawan(Kontrak/Tetap)
#### ![Status Karyawan](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/status%20karyawan.png)
12. Email
#### ![Email](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/email.png)
13. Nomor Telepon Pribadi
#### ![Nomor Telepon Pribadi](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/nomor%20telepon%20pribadi.png)
14. Upload foto KTP
#### ![Upload KTP](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/upload%20foto%20ktp.png)
15. Upload Foto Selfie
#### ![Upload Selfie](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/upload%20foto%20selfie.png)
16. Kontak Darurat 1
#### ![Kontak Darurat 1](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/kontak%20darurat%201.png)
17. Kontak Darurat 2
#### ![Kontak Darurat 2](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/kontak%20darurat%202.png)

## b. Layar Login
Setelah pengguna mengisi seluruh form yang diminta, maka tampilan akan diarahkan ke layar login
#### ![Layar Login](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/tampilan%20login.png)

## c. Dashboard Pengguna
Setelah login, pengguna akan diarahkan ke dashboard pengguna.
#### ![Dashboard Pengguna](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/fintech%20dashboard.png)

## d. Tampilan Sisa Hutang dan Tagihan
Jika pengguna tidak memiliki sisa hutang dan tagihan, maka akan diberikan tanda -(strip). Namun jika memiliki, maka akan ditampilkan.
#### ![Tanpa Tagihan](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/sisa%20hutang%20dan%20tagihan(tanpa%20tagihan).png)
#### ![Dengan Tagihan](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/sisa%20hutang%20dan%20tagihan.png)

# F. Screenflow Application
## a. Registrasi
Pengguna input:
1. Nama Lengkap
2. Alamat KTP
3. Alamat Domisili
4. Tempat Tanggal Lahir
5. Pendidikan Terakhir
6. Status Pernikahan
7. Nama Kantor
8. Alamat Kantor
9. Nomor Telepon Kantor
10. Jabatan
11. Lamanya Bekerja
12. Status Karyawan (Dropdown: Kontrak/Karyawan Tetap)
13. Email
14. Nomor Telepon Pribadi
15. Upload Foto KTP
16. Upload Foto Selfie
17. Kontak Darurat 1
18. Kontak Darurat 2
### b. Proses:
Validasi input dan simpan ke database.
### c. Output:
Pengguna terdaftar.

## b. Login
### 1. Input 
Nomor telepon/email atau biometric.
### 2. Proses 
Verifikasi kredensial atau biometric.
### 3. Output
Arahkan ke dashboard jika berhasil.

## c. Dashboard
      1. Fitur:
         a. Melihat sisa hutang dan tagihan perbulan.
         b. Meminjam Uang.
         c. Status Peminjaman(jika sedang diproses).
         d. Riwayat transaksi.
     2. Peminjaman:
         a. Input:
            Jumlah Pinjaman dan tenor.
         b. Proses:
            Validasi input dan proses pengajuan pinjaman.
         c. Output:
            Notifikasi hasil pengajuan pinjaman(Diterima/Ditolak).

# G. ERD
![ERD](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/er%20diagram.png)
## Relationship
### 1. User - LoanApplication:
One-to-Many (1 User - Many Loan Applications)

### 2. LoanApplication - Payment:
One-to-Many (1 Loan Application - Many Payments)

### 3. User - Notification:
One-to-Many (1 User - Many Notifications)

# H. API Design
## a. UserControler
1. Methods
registerUser(userData: UserData): Response: Mendaftarkan pengguna baru.
getUserLoanStatus(userID: var): Response: Mendapatkan status peminjaman pengguna.
applyForLoan(userID: var, loanData: LoanData): Response: Mengajukan peminjaman.
## b. LoanController
1. Methods
processLoan(loanID: var): Response: Memproses peminjaman.
## c. NotificationControler
1. Methods
sendNotification(userID: int, message: String): Response: Mengirim notifikasi ke pengguna.
## d. Data Struktur
### UserData:
1. Nama
2. Alamat KTP
3. Alamat Domisili
4. Tempat Tanggal Lahir
5. Pendidikan Terakhir
6. Status Pernikahan
7. Nama Kantor
8. Alamat Kantor
9. Nomor Telepon Kantor
10. Jabatan
11. Lamanya Bekerja
12. Status Karyawan
13. Email
14. Nomor Telepon Pribadi
15. Upload Foto KTP
16. Kontak Darurat 1
17. Kontak Darurat 2
### Loan Data
1. Jumlah Pinjaman
2. Tenor

## Struktur Respon
### 1. Success Response
![Respon sukses](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/sukses%20respon.png)
### 2. Error Response
![Error respon](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/error%20respon.png)

# I. Screen Behavior
## Registrasi
### 1. Nama lengkap
![nama lengkap](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20nama%20lengkap.png)
### 2. Alamat KTP
![alamat ktp](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20alamat%20ktp.png)
### 3. Alamat Domisili
![Alamat domisili](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20alamat%20domisili.png)
### 4. Tempat Tanggal Lahir
![tempat tanggal lahir](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20tempat%20tanggal%20lahir.png)
### 5. Pendidikan Terakhir
![Pendidikan Terakhir](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20pendidikan%20terakhir.png)
### 6. Status Pernikahan
![Status Pernikahan](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20status%20pernikahan.png)
### 7. Nama Kantor
![nama kantor](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20nama%20kantor.png)
### 8. Alamat Kantor
![alamat kantor](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20alamat%20kantor.png)
### 9. Nomor Telepon Kantor
![nomor telepon](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20nomor%20telepon%20kantor.png)
### 10. Jabatan
![jabatan](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20jabatan.png)
### 11. Lama Bekerja
![lamanya bekerja](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20lamanya%20bekerja.png)
### 12. Status Karyawan
![status karyawan](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20status%20karyawan.png)
### 13. Email
![email](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20email.png)
### 14. Nomor Telepon Pribadi
![nomor telepon pribadi](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20nomor%20telepon%20pribadi.png)
### 15. Upload Foto KTP
![upload foto ktp](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20upload%20foto%20ktp.png)
### 16. Upload Foto Selfie
![upload foto selfie](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20foto%20selfie.png)
### 17. Kontak Darurat 1
![kontak darurat 1](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20kontak%20darurat%201.png)
### 18. Kontak Darurat 2
![kontak darurat 2](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/isi%20kontak%20darurat%202.png)
### 19. Tombol Daftar
![daftar](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/lama%20bekerja.png)

## Login
### 1. Login via password
![login password](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/login%20via%20password.png)
### 2. Login via Biometric
![login biometric1](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/login%20biometric.png)
### 3. Login via biometric
![biometric](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/login%20biometric2.png)

## Dashboard
### 1. Tampilan Dashboard
![Dashboard Pengguna](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/fintech%20dashboard.png)
### 2. Ajukan Pinjaman
![pengajuan](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/pengajuan%20pinjaman.png)
### 3. Input bank dan rekening
![input rekening](https://github.com/epb69/Technical-Test-Solution-Analyst-Bank-Mandiri/blob/main/wiki/jenis%20bank%20dan%20input%20rekening.png)

Jika pengajuan pinjaman ditolak, pengguna akan mendapatkan notifikasi melalui email dan sms. Jika pengajuan disetujui maka pengguna akan diarahkan untuk menginputkan nomor rekening dan bank yang digunakan, uang akan dikirim ke rekening yang sudah diisikan.