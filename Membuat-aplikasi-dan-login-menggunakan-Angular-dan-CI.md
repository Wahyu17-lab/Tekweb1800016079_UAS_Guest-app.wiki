Aplikasi yang akan kita buat adalah aplikasi Restoran yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data.Adapun yang dibutuhkan adalah Node Js, Angular CLI, Material for design , dan xampp. 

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

14. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
ng g service api
