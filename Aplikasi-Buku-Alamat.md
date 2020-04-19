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
![15](https://user-images.githubusercontent.com/62320683/79679228-4b339680-822e-11ea-8bfc-744d7426d96c.PNG)
* Kemudian tambahkan kode HTML berikut ini pada detail-alamat.component.html
