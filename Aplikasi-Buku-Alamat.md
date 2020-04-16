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
![8](https://user-images.githubusercontent.com/62320683/79466271-8f544a80-8026-11ea-8321-479f7575154f.PNG)

