Pada praktikum kali ini akan membuat aplikasi buku alamat yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data. Adapun yang kita butuhkan adalah Angular dan NodeJS.

Adapun langkah - langkah pembuatan antara lain sebagai berikut :

1. Pertama Install NodeJS dan Angular terlebih dahulu.
Membuat project baru pada Angular , hal ini dapat dilakukan melalui cmd(command line). yaitu dengan memasukkan perintah 
ng new buku-alamat, kemudian akan muncul output dialog would you like to add Angular Routing ? (y/N). kemudian ketikkan Y 
untuk membuat Angular routing yang berfungsi untuk mengatur navigasi halaman.
![1](https://user-images.githubusercontent.com/62320683/79456618-0551b500-8019-11ea-9aaa-519114cea100.PNG)
2. Kemudian kita masuk ke folder /project yang kita buat dengan perintah cd buku-alamat, lalu setelah berhasil masuk kita masukkan perintah ng serve.
![2](https://user-images.githubusercontent.com/62320683/79456648-139fd100-8019-11ea-94a7-b39475e0c79c.PNG)
jika berhasil akan diarahkan ke localhost:4200 untuk mengakses alamat domainnya.
3. Setelah itu sebelum kita melanjutkan llebih jauh dalam pembuatan aplikasi alangkah lebih baik kita memahami struktur file pada Angular. 
![3](https://user-images.githubusercontent.com/62320683/79457005-ac365100-8019-11ea-8459-335be32efc81.PNG)
4. Project kali ini kita akan menggunakan Material Desain sebagai Framework UI, Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:
![4](https://user-images.githubusercontent.com/62320683/79457076-c6702f00-8019-11ea-96ce-0f33fdee80e5.PNG)
5. kemudian memasang komponen UI kedalam aplikasi dengan langkah berikut ini:
* Memasukkan modul komponen Material Desain kedalam modul app.module.ts Buka file app.module.ts dan import modul material desain seperti pada kode program berikut:
![5](https://user-images.githubusercontent.com/62320683/79465423-8747db00-8025-11ea-9d48-e1c3fd827bd7.PNG)
* Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:
![6](https://user-images.githubusercontent.com/62320683/79465917-210f8800-8026-11ea-876e-daf7618b7973.PNG)
6. Tambahkan CSS pada file app.component.css dengan kode seperti gambar dibawah ini :
![7](https://user-images.githubusercontent.com/62320683/79466169-6b910480-8026-11ea-9085-9a386e7edb8c.PNG)
7. Tambahkan modul komponen Button pada app.module.ts
![5](https://user-images.githubusercontent.com/62320683/79465423-8747db00-8025-11ea-9d48-e1c3fd827bd7.PNG)
8. Tambahkan button pada app.component.html didalam Toolbar
![8](https://user-images.githubusercontent.com/62320683/79466271-8f544a80-8026-11ea-8321-479f7575154f.PNG)
9. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
![9a](https://user-images.githubusercontent.com/62320683/79467190-b95a3c80-8027-11ea-8850-c7fefb29c039.PNG)
![9b](https://user-images.githubusercontent.com/62320683/79467400-f0c8e900-8027-11ea-9b88-54821639095f.PNG)
10. Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu kita perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat. Contohnya seperti gambar dibawah ini :
![10](https://user-images.githubusercontent.com/62320683/79467480-03dbb900-8028-11ea-9cb8-0334fb0436e2.PNG)
11. Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
![11](https://user-images.githubusercontent.com/62320683/79467596-21a91e00-8028-11ea-946e-35e7b4fc2993.PNG)
12. Membuat List menu List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. Untuk lebih detail, lihat referensi pada https://material.angular.io/components/menu/examples. 
* Tambahkan kode import matmenu pada app.module.ts seperti gambar dibawah ini :
![12a](https://user-images.githubusercontent.com/62320683/79467656-35ed1b00-8028-11ea-8641-92c0b30c1d32.PNG)
![12b](https://user-images.githubusercontent.com/62320683/79467786-603ed880-8028-11ea-8cc6-adc5cf7f7d1b.PNG)
* Kemudian tambahkan Kode yang saya tandai pada gambar dibawah ini , pada app.component.html
![13](https://user-images.githubusercontent.com/62320683/79468033-a98f2800-8028-11ea-8d32-fb8f0631a133.PNG)
14. Membuat Dialog Penambahan Alamat, Untuk menambahkan dialog dapat dilakukan dengan cara berikut ini 
* Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts, adapun contohnya seperti gambar dibawah ini :
![14](https://user-images.githubusercontent.com/62320683/79468186-d17e8b80-8028-11ea-8afe-4a02cff89e1d.PNG)
* Kemudian , untuk membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah seperti gambar berikut.
![15](https://user-images.githubusercontent.com/62320683/79679228-4b339680-822e-11ea-8bfc-744d7426d96c.PNG)
* Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut sepert kode yang saya tendai pada gambar berikut:
![14b](https://user-images.githubusercontent.com/62320683/79468251-e3f8c500-8028-11ea-9108-fbb02d12e594.PNG)
* Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
![14c](https://user-images.githubusercontent.com/62320683/79468292-f3780e00-8028-11ea-8da9-56dd608d1cf3.PNG)
* Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts. Seperti gambar berikut :
![14d](https://user-images.githubusercontent.com/62320683/79468507-34702280-8029-11ea-8ad2-57d703bf79e0.PNG)
* Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.
![14e](https://user-images.githubusercontent.com/62320683/79468570-481b8900-8029-11ea-936c-dd54f5d2f7fb.PNG)
15. Membuat Dialog Detail Alamat , untuk membuat dialog detail alamat dapat dibuat sebagai berikut: 

* Pertama masuk ke terminal lalu memasukkan perintah**__ ng generate component detail-alamat__**, seperti gambar dibawah ini:
![15a](https://user-images.githubusercontent.com/62320683/79679268-a796b600-822e-11ea-8c3f-dca48919ee9b.PNG)
* Kemudian tambahkan kode HTML berikut ini pada detail-alamat.component.html seperti pada gambar berikut :
![15b](https://user-images.githubusercontent.com/62320683/79679284-d44acd80-822e-11ea-9540-ff10db977906.PNG)
*Setelah itu tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts seperti gambar
![15c](https://user-images.githubusercontent.com/62320683/79679317-17a53c00-822f-11ea-84fc-777c7ac3c2da.PNG)
* Lalu tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog, seperti gambar
![15d](https://user-images.githubusercontent.com/62320683/79679322-2ee42980-822f-11ea-9d39-852837829bdf.PNG)
* Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu yang ada pada app.component.html , seperti gambar
![15e](https://user-images.githubusercontent.com/62320683/79679357-9bf7bf00-822f-11ea-9fdd-c3894940346d.PNG)
16. lalu membuat dialog konfirmasi kedalam code
* Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
![16](https://user-images.githubusercontent.com/62320683/79679432-188a9d80-8230-11ea-8dab-ee2f79971868.PNG)
* Setelah itu, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts seperti gambar
![16a](https://user-images.githubusercontent.com/62320683/79679445-3fe16a80-8230-11ea-8ef3-311b6d500ec2.PNG)
* Selanjutnya, import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog. Seperti gambar 
![16b](https://user-images.githubusercontent.com/62320683/79679464-6a332800-8230-11ea-9fc1-266336491264.PNG)
* Kemudian, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html seperti gambar
![16c](https://user-images.githubusercontent.com/62320683/79679475-8040e880-8230-11ea-9a56-2ffbaa4008f7.PNG)
* Lanjut dengan menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!. Seperti gambar
![16d](https://user-images.githubusercontent.com/62320683/79679504-be3e0c80-8230-11ea-8255-64adb0a3550a.PNG)
17. Membuat API menggunakan Codeigniter, untuk membuat API menggunakan Condeigniter dapat dilakukan dengan beberapa cara berikut
* Pertama, seperti yang ada modul Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3 .
* Kemudian, Ekstraks file aplikasi dan pindahkan pada folder htdocs pada XAMPP. lalu ubah nama folder menjadi rest-api. Seperti gambar 
![17](https://user-images.githubusercontent.com/62320683/79679567-f0e80500-8230-11ea-860c-f15b80cb074d.PNG)
* lalu pastikan isi file seperti dibawah
![17a](https://user-images.githubusercontent.com/62320683/79679846-99976400-8233-11ea-9f58-f90225702ee0.PNG)
18. Mengatur Koneksi HTTP Angular, dapat dilakukan dengan cara berikut
* Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti pada gambar
![18](https://user-images.githubusercontent.com/62320683/79679881-ed09b200-8233-11ea-993d-09cb27a5dad7.PNG)
* Berikutnya adalah membuat api.service.ts dengan menjalankan perintah ng g service api pada terminal.Perintah akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts.
![18a](https://user-images.githubusercontent.com/62320683/79679907-22ae9b00-8234-11ea-8240-7068560682d1.PNG)
* Kemudian update kode pada file api.service.ts seperti gambar 
![18b](https://user-images.githubusercontent.com/62320683/79679915-41149680-8234-11ea-91ae-74033ecf90de.PNG)
* Selanjutnya adalah membuat fungsi pada api.service.ts seperti gambar
![18c](https://user-images.githubusercontent.com/62320683/79679921-57225700-8234-11ea-9872-381d3e09971b.PNG)
* Setelah itu, memanggil data pada server melalui komponen app.component.ts seperti gambar
![18d](https://user-images.githubusercontent.com/62320683/79679926-6903fa00-8234-11ea-93b7-74a2ed858e72.PNG)
* Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar
![18e](https://user-images.githubusercontent.com/62320683/79679945-8cc74000-8234-11ea-9c8d-099c949021c9.PNG)
19. Menampilkan Data Server, Kali ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Namun sebelum itu kita harus meyediakan data pada API, hal itu dapat dilakukan dengan mengikuti langkah 
* Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Lalu buatlah database baru dengan nama buku_alamat. Seperti gambar berikut
![19](https://user-images.githubusercontent.com/62320683/79679960-ab2d3b80-8234-11ea-8df4-365c83ec2e04.PNG)
* Buatlah data sample dengan mengeksekusi kode sql berikut ini: INSERT INTO alamat (id, nama, hp, email, alamat, kota, propinsi,kodepos) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');
![tabel](https://user-images.githubusercontent.com/62320683/79679975-cef08180-8234-11ea-9512-083f3da813e8.PNG)
* Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama. seperti gambar
![19](https://user-images.githubusercontent.com/62320683/79680065-c0569a00-8235-11ea-973a-92de5f2a4d89.PNG)
* Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
![19a](https://user-images.githubusercontent.com/62320683/79679998-f0ea0400-8234-11ea-8ade-f0de461165f6.PNG)
20. Menampilkan Data pada Aplikasi Angular, kali ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular.
* Pertama, update file api.service.ts sehingga menjadi seperti gambar
![19b](https://user-images.githubusercontent.com/62320683/79680073-e67c3a00-8235-11ea-8bd1-f9068146b955.PNG)
* kedua, Update file app.component.ts lalu jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.seperti gambar
![19c](https://user-images.githubusercontent.com/62320683/79680088-07dd2600-8236-11ea-9816-ee28410e45e8.PNG)
* Ketiga, update file app.component.html sehingga seperti pada gambar berikut
![19d](https://user-images.githubusercontent.com/62320683/79680118-538fcf80-8236-11ea-9fa2-afe116f15c40.PNG)
* hasil akan seperti dibawah ini 
![19e](https://user-images.githubusercontent.com/62320683/79680127-6a362680-8236-11ea-9552-12211f664482.PNG)
21. menmbah data baru kedalam kode 
* buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah 
![21](https://user-images.githubusercontent.com/62320683/79680141-92258a00-8236-11ea-9b2d-5896682fa874.PNG)
* Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode terhadap seperti gambar
![21a](https://user-images.githubusercontent.com/62320683/79680147-ad909500-8236-11ea-8d18-c4d21e004bfa.PNG)
* Ketiga, buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut
![21b](https://user-images.githubusercontent.com/62320683/79680155-c731dc80-8236-11ea-952f-5194b31dcd61.PNG)
* Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan gambar
![21c](https://user-images.githubusercontent.com/62320683/79680162-e2045100-8236-11ea-8fc4-3ba484a10fff.PNG)
22. Membuat List Daftar Alamat Otomatis Diperbarui, Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti gambar dibawah
![22](https://user-images.githubusercontent.com/62320683/79680173-fba59880-8236-11ea-9d45-9ead733b6d5d.PNG)
23. Menampilkan Data, Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. 
* Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html
![23](https://user-images.githubusercontent.com/62320683/79680187-1b3cc100-8237-11ea-870b-2fc8057e2377.PNG)
* Kedua, buka file app.component.ts dan sesuaikan kode dengan kode berikut
![23a](https://user-images.githubusercontent.com/62320683/79680200-360f3580-8237-11ea-8485-8c4082463713.PNG)
* Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut
![23b](https://user-images.githubusercontent.com/62320683/79680219-67880100-8237-11ea-95fd-d912f63ad3ce.PNG)
* Lalu, buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut
![23c](https://user-images.githubusercontent.com/62320683/79680267-10366080-8238-11ea-86be-593ff4dbc5c0.PNG)
24. Memperbarui Data, Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. 
* Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item))
![24](https://user-images.githubusercontent.com/62320683/79680288-4a9ffd80-8238-11ea-8a49-3e055216eaae.PNG)
* Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut
![24a](https://user-images.githubusercontent.com/62320683/79680338-dd409c80-8238-11ea-885d-8a64197dc287.PNG)
* Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah 
![24b](https://user-images.githubusercontent.com/62320683/79680353-f6494d80-8238-11ea-8810-1bf420ddc1c2.PNG)
25. Menghapus Data, Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts.
* Sesuaikan kode sehigga menjadi seperti berikut:
![25](https://user-images.githubusercontent.com/62320683/79680378-285aaf80-8239-11ea-9464-c301bc8f3755.PNG)
* Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
![25a](https://user-images.githubusercontent.com/62320683/79680391-44f6e780-8239-11ea-8f38-ee764b10f050.PNG)
26. Mendistribusikan Aplikasi ke Website Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. 
* Jalankan perintah ng build --base-href ./
![26](https://user-images.githubusercontent.com/62320683/79680398-6657d380-8239-11ea-95e8-740594b1d0fb.PNG)
* Perintah tersebut akan menciptakan folder dist pada proyek Angular.
![26a](https://user-images.githubusercontent.com/62320683/79680415-943d1800-8239-11ea-9a9c-7724dbcd510d.PNG)
27. Hasil Web yang sudah jadi :
* ![27](https://user-images.githubusercontent.com/62320683/79680432-bb93e500-8239-11ea-98b9-45ba313398da.PNG)
* ![27a](https://user-images.githubusercontent.com/62320683/79680458-fac23600-8239-11ea-8640-56d867b38830.PNG)
* ![27b](https://user-images.githubusercontent.com/62320683/79680436-c6e71080-8239-11ea-9d87-90729f28c4d1.PNG)
 
Terima kasih. 