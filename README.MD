Name: Christoper Hiero Barus<br>
Nim: 2481036<br>
Prodi: Teknik Informatika<br>
Kelas: Pemrograman WEB-2<br>
Dosen Pengampu: Sir Jeremy Panjaitan<br><br>
Tugas & Eksperimen<br><br>
Eksperimen 1: Session Cookie vs Persistent Cookie
1.	Buat cookie dengan nama: sessionTest, nilai: hello, Max-Age: kosong (session cookie)
2.	Buat cookie dengan nama: persistentTest, nilai: world, Max-Age: 3600
3.	Tutup browser sepenuhnya (bukan hanya tab)
4.	Buka kembali halaman
5.	Catat: Cookie mana yang masih ada?<br><br>
Jawaban yang diharapkan:<br><br>
sessionTest: [hilang/ada?] = Hilang <br>
persistentTest: [hilang/ada?] = Ada<br><br>
Eksperimen 2: Path Restriction
Penting: Gunakan Live Server (klik kanan → Open with Live Server) agar path bekerja dengan benar!
Langkah-langkah:
1.	Di halaman utama (/index.html), buat 2 cookie: 
o	Cookie 1: nama: cookieRoot, nilai: bisa-dimana-saja, Path: /
o	Cookie 2: nama: cookieAdmin, nilai: hanya-admin, Path: /admin
2.	Lihat di Cookie Inspector halaman utama - cookie mana yang muncul?
3.	Buka halaman /admin/index.html - cookie mana yang muncul?
4.	Buka halaman /admin/dashboard/index.html - cookie mana yang muncul?
5.	Kembali ke halaman utama - cookie mana yang muncul?<br><br>
Tabel Hasil:<br><br>
Halaman	                        cookieRoot	cookieAdmin<br><br>
/index.html	                       Ada	     Tidak Ada<br><br>
/admin/index.html	               Ada	        Ada<br><br>
/admin/dashboard/index.html	       Ada	        Ada<br><br>

Cookie dengan Path=/admin akan dikirim ke:
- /admin ✓ atau ✗?  Iya Path /admin dikirim ke /admin
- /admin/dashboard ✓ atau ✗?  Iya Path /admin dikirim ke /admin/dashboard
- /profile ✓ atau ✗?  Tidak Path /admin tidak dikirim ke /profile
- / ✓ atau ✗?  Tidak Path /admin tidak dikirim ke /

Eksperimen 3: Secure Flag
Cookie dengan Secure flag hanya dikirim melalui HTTPS. Namun, browser memberikan localhost exception untuk development:
URL	Secure Cookie<br>
http://localhost / http://127.0.0.1	✅Bisa (exception)<br>
http://example.com (production)	❌Ditolak<br>
https://example.com	✅Bisa
Langkah
1.	Buat cookie: nama secureTest, nilai secret, Secure ✓ checked
2.	Buka DevTools (F12) → Application → Cookies
3.	Cek kolom "Secure" - ada tanda ✓<br><br>
Observasi
Cookie Secure tersimpan di localhost HTTP? Ya<br><br>
Mengapa bisa tersimpan? Cookie Secure bisa tersimpan di localhost karena pada prinsip dasar lingkungan pengembangan/developmentnya (seperti localhost atau 127.0.0.1), diberikan pengecualian khusus (localhost exception) di browser modern. walau cookie dengan atribut secure hanya boleh dikirim melalui koneksi HTTPS demi menjaga keamanan data.


Pertanyaan Refleksi
1. Mengapa session cookie (tanpa Max-Age) berguna untuk login?
Answer:Session cookie berguna untuk login karena cookie ini hanya berlaku selama browser masih terbuka. Ketika browser ditutup, session cookie akan otomatis terhapus, sehingga status login juga ikut berakhir.
Hal ini penting untuk keamanan karena:
Mencegah akun tetap login jika pengguna lupa logout
Mengurangi risiko penyalahgunaan akun di komputer umum atau bersama
Sesuai untuk kebutuhan autentikasi sementara
Dengan demikian, session cookie membantu menjaga keamanan akun pengguna tanpa memerlukan pengaturan tambahan dari pengguna.

2. Jika kamu membuat aplikasi e-commerce, atribut apa yang akan kamu gunakan untuk cookie session ID? Jelaskan alasannya.

Answer:
Pada aplikasi e-commerce, cookie session ID sebaiknya menggunakan atribut berikut:
HttpOnly → agar cookie tidak bisa diakses oleh JavaScript, sehingga terlindung dari serangan XSS
Secure → agar cookie hanya dikirim melalui koneksi HTTPS, sehingga aman dari penyadapan data
SameSite (Lax atau Strict) → untuk mencegah serangan CSRF
Max-Age tidak diset → agar cookie bersifat session dan otomatis hilang saat browser ditutup
Path=/ → agar session berlaku di seluruh halaman aplikasi
Atribut-atribut ini penting karena session ID bersifat sensitif dan berhubungan langsung dengan autentikasi serta transaksi pengguna.

3. Apa risiko keamanan jika cookie session TIDAK menggunakan HttpOnly?

Answer:
Jika cookie session tidak menggunakan atribut HttpOnly, maka cookie tersebut dapat diakses melalui JavaScript.
Risiko keamanannya adalah:
Jika terjadi serangan Cross-Site Scripting (XSS), penyerang dapat mencuri session ID
Penyerang bisa menyamar sebagai pengguna yang sah (session hijacking)
Akun pengguna dapat diambil alih tanpa mengetahui username dan password
Oleh karena itu, HttpOnly sangat penting untuk melindungi cookie session dari pencurian melalui script berbahaya.

4. Kapan sebaiknya menggunakan Expires vs Max-Age?

Answer:
Expires sebaiknya digunakan ketika ingin menentukan tanggal dan waktu pasti kapan cookie akan kedaluwarsa, misalnya untuk kebutuhan kompatibilitas dengan browser lama.
Max-Age lebih disarankan pada aplikasi modern karena menentukan masa berlaku cookie berdasarkan durasi waktu (detik) dan lebih konsisten di berbagai browser.
Secara umum, Max-Age lebih fleksibel dan direkomendasikan, sedangkan Expires digunakan jika memang diperlukan tanggal kedaluwarsa yang spesifik.

5. Apa yang terjadi jika Domain cookie di-set ke `.example.com`?

Answer:
Jika Domain cookie di-set ke .example.com, maka cookie tersebut akan:
Dikirim ke example.com
Dikirim juga ke semua subdomain, seperti:
www.example.com
admin.example.com
shop.example.com
Artinya, cookie bisa diakses oleh seluruh subdomain dalam satu domain utama.
Hal ini berguna untuk sistem yang memiliki banyak subdomain, tetapi harus digunakan dengan hati-hati karena dapat memperluas cakupan akses cookie dan meningkatkan risiko keamanan jika tidak dikelola dengan baik.