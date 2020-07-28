Aplikasi yang akan kita buat adalah aplikasi Guest-app yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data.Adapun yang dibutuhkan adalah Node Js, Angular CLI, Material for design , dan xampp. 

Langkah - langkah pembuatan antara lain sebagai berikut :
1. Membuat project baru pada Angular , hal ini dapat dilakukan melalui cmd(command line). yaitu dengan 
   memasukkan perintah ng new guest-app,  setelah itu membuat component login dan admin. lakukan langkahya dengan menggunakan perintah _ng g c login_ dan _ng g c admin_  didalam cmd. seperti di bawah ini : 

![1 b (2)](https://user-images.githubusercontent.com/62318181/88642001-1dda6c80-d0ea-11ea-9dd5-4a2bddb7838e.JPG)

2. Kemudian instal material design nya dengan perintah _ng add @angular/material_, setelah itu kita membuat folder material yang berisikan material.ts, kemudian masukkan beberapa komponen material angular.

![2](https://user-images.githubusercontent.com/62318181/88643564-0b613280-d0ec-11ea-9501-691615debdc3.JPG)

![a](https://user-images.githubusercontent.com/62318181/88643989-9c380e00-d0ec-11ea-8499-adb646d0b127.JPG)

![b](https://user-images.githubusercontent.com/62318181/88656314-4cf8da00-d0fa-11ea-8c8c-3da95fe1106d.JPG)

3. Kemudian buka app.module.ts dan tambahkan module material desain yang sudah kita buat.

![2a](https://user-images.githubusercontent.com/62318181/88656487-9a754700-d0fa-11ea-98dc-8ee7a885b013.JPG)

4. Buka app-routing.module.ts kemudian import LoginComponent dan adminComponent lalu tambahkan objek route di dalam Routes seperti dibawah ini : 

![3](https://user-images.githubusercontent.com/62318181/88656847-238c7e00-d0fb-11ea-903c-df8e8c19c41e.JPG)

5. Kemudian membuat desain halaman utama, didalam file app.component.html. masukkan kode seperti dibawah ini : 

![c](https://user-images.githubusercontent.com/62318181/88657116-94cc3100-d0fb-11ea-8683-397de82ad86f.JPG)

6. Kemudian membuat desain untuk halaman login, dengan cara buka login.component.html nya untuk membuat tampilan login form. Masukkan kode seperti dibawah ini : 

![d](https://user-images.githubusercontent.com/62318181/88658049-0e185380-d0fd-11ea-8f4d-c846410115ea.JPG)

 dan untuk mengaturnya style nya jangan lupa untuk masukkan kode nya didalam css nya seperti dibawah ini : 

![e](https://user-images.githubusercontent.com/62318181/88658682-02795c80-d0fe-11ea-96e7-ad5925471f5b.JPG)

7. Setelah itu sesuaikan lagi kode yang berada di app.module.ts seperti kode dibawah ini

![4d](https://user-images.githubusercontent.com/62318181/88659718-b4fdef00-d0ff-11ea-8492-ebb6769de3c5.JPG)

8. Selanjutnya buka file login.component.ts untuk menambahkan navigasi agar bisa terhubung ke halaman admin. Sesuaikan seperti dibawah ini

![4e](https://user-images.githubusercontent.com/62318181/88660102-52f1b980-d100-11ea-9286-7d61eb9d9841.JPG)

9. Setelah itu membuat desain untuk halaman  admin, dengan masuk ke admin.component.html seperti dibawah ini : 
![4f](https://user-images.githubusercontent.com/62318181/88662816-b7af1300-d104-11ea-99fc-45983f39ef8d.JPG)

lalu untuk mengatur style dengan mengaturnya melalui admin.component.css seperti di bawah ini : 

![4g](https://user-images.githubusercontent.com/62318181/88663242-753a0600-d105-11ea-9024-e6a6ed49e553.JPG)

10. Selanjutnya membuat componen untuk tambah-data. Lakukan dengan perintah _ng g c tambah-data_, lalu buka file tambah-data.component.html dan tambahkan kode seperti dibawah ini : 

![4h](https://user-images.githubusercontent.com/62318181/88663918-7ddf0c00-d106-11ea-93ba-cb8ea6ccac66.JPG)

![f](https://user-images.githubusercontent.com/62318181/88664737-b7fcdd80-d107-11ea-9598-33f41281af8d.JPG)

11. Setelah itu update kode yang ada di app.module.ts seperti dibawah ini

![g](https://user-images.githubusercontent.com/62318181/88664954-1033df80-d108-11ea-9e7b-7198b32c068a.JPG)

12. Setelah itu kita buat database seperti yang kita butuhkan untuk aplikasi yang kita buat  
![h](https://user-images.githubusercontent.com/62318181/88666370-2e9ada80-d10a-11ea-9b8e-9b067387dbed.JPG)

13. kita letakkan file CI yang kita unduh ke htdocs didalam xampp, selanjutnya mengatur Koneksi HTTP Angular pada app.module.ts . masukkan kodenya seperti dibawah ini : 

![i](https://user-images.githubusercontent.com/62318181/88667567-bf25ea80-d10b-11ea-8ad5-e4a896a9c795.JPG)

14. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah _ng g service api_ melalui terminal.Perintah ini akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts.

15. Kemudian update kode pada file api.service.ts menjadi seperti berikut ini :

![j](https://user-images.githubusercontent.com/62318181/88668618-0fea1300-d10d-11ea-950f-b717dfffa2ad.JPG)

16. Setelah itu, memanggil data pada server kita update kode pada file admin.component.ts menjadi seperti berikut : 

![k](https://user-images.githubusercontent.com/62318181/88669697-6b68d080-d10e-11ea-8b19-884c48480e72.JPG)

![l](https://user-images.githubusercontent.com/62318181/88669706-6c99fd80-d10e-11ea-9a0e-daeb83dc3bd6.JPG)

17. Setelah itu hubungkan database dengan aplikasi dengan masuk ke config lalu database.php

![m](https://user-images.githubusercontent.com/62318181/88670437-43c63800-d10f-11ea-9ecc-82c844f370fd.JPG)

18. Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

![n](https://user-images.githubusercontent.com/62318181/88671091-162dbe80-d110-11ea-9bde-8c165266ffc7.JPG)

19. Selanjutnya update file api.service.ts seperti sebagai berikut : 

![o](https://user-images.githubusercontent.com/62318181/88671299-55f4a600-d110-11ea-8637-9c522dae78dd.JPG)

20. Kemudian kita update tambah-data.component.html menjadi sebagai berikut : 

![p](https://user-images.githubusercontent.com/62318181/88671860-fe0a6f00-d110-11ea-8f24-6299675190ea.JPG)

Setelah itu kita tambahkan fungsi simpan data pada tambah-data.component.ts

![q](https://user-images.githubusercontent.com/62318181/88672222-69544100-d111-11ea-983f-f483cdac04d5.JPG)

lalu kita tambahkan fungsi edit data pada admin.component.ts

![r](https://user-images.githubusercontent.com/62318181/88672573-cd770500-d111-11ea-902d-ef84f9d2c6b6.JPG)

untuk konfirmasi hapus , kita harus melakukan perintah ng g c dialog-konfirmasi. buka file yang sudah dibuat dan update kode seperti dibawah ini

![s](https://user-images.githubusercontent.com/62318181/88673057-5ee67700-d112-11ea-84fb-1ab16978fa8f.JPG)

Selesai membuat maka lakukan percobaan dengan menggunakan cmd dan masuk ke dalam folder guest-app dan lakukan perintah ng serve.

Tampilan Login

![login](https://user-images.githubusercontent.com/62318181/88675359-0ebce400-d115-11ea-94b9-4221df2f631e.JPG)

Tampilan berhasil login

![tampilan sukses](https://user-images.githubusercontent.com/62318181/88675432-23997780-d115-11ea-8f70-bd81f8b2e72a.JPG)

Tampilan ketika tambah

![tambah](https://user-images.githubusercontent.com/62318181/88675630-4f1c6200-d115-11ea-8c52-a00fec3753fd.JPG)

Tampilan berhasil tambah

![brhasil tambah](https://user-images.githubusercontent.com/62318181/88675757-76732f00-d115-11ea-8736-7581dd90f90f.JPG)

Tampilan berhasil edit

![setelah edit](https://user-images.githubusercontent.com/62318181/88675889-a1f61980-d115-11ea-91dc-56fb7409ec3b.JPG)

Tampilan Hapus

![tampilan hapus](https://user-images.githubusercontent.com/62318181/88676013-c81bb980-d115-11ea-8b0a-b33e3d29fea6.JPG)

Tampilan berhasil hapus

![berhasil hapus](https://user-images.githubusercontent.com/62318181/88676121-e7b2e200-d115-11ea-9f3f-cfccc0782a1b.JPG)