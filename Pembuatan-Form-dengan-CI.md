## 1. Download CodeIgniter 4.0.3 di website https://codeigniter.com/ dan template form admin di stisla
Ekstrak dan pindahkan file download CodeIgniter 4.0.3 dan template form di C:xampp/htdocs, kemudian letakkan pada folder baru dan berinama sistem-login 

![image](https://user-images.githubusercontent.com/62319882/87040980-b7b1a680-c21b-11ea-981c-17c0aa5813f6.png)

![image](https://user-images.githubusercontent.com/62319882/87041106-ef205300-c21b-11ea-93d0-cff99dd62d70.png)

## 2. Buka software koding disini saya menggunakan Visual Code
Klik file-open file buka folder sistem-login

![image](https://user-images.githubusercontent.com/62319882/87041813-fa27b300-c21c-11ea-90ae-b280e85adb66.png)

Kita coba run aplikasi CodeIgniternya pada localhost/sistem-login/public/

![image](https://user-images.githubusercontent.com/62319882/87041980-3b1fc780-c21d-11ea-94a7-72f31c9680eb.png)

## 3. Kemudian buat database pada phpMyAdmin
Buat database deengan nama database sistem_login_db, buat tabel user dengan 7 kolom :
1. id -> PrimaryKey
2. firstname
3. lastname
4. email
5. password
6. data_create
7. data_update

![image](https://user-images.githubusercontent.com/62319882/87042408-d5800b00-c21d-11ea-870f-5156b21816aa.png)

## 4. Kembali ke Visual Code
Pada sistem-login, masuk ke App.php. Ubah dibagian public $baseURL menjadi public $baseURL = 'http://localhost/sistem-login/public/'; fungsinya agar baseURL tersambung pada program form yang sedang kita buat

![image](https://user-images.githubusercontent.com/62319882/87042695-327bc100-c21e-11ea-8e94-1fa1d2eeaa17.png)

Lalu masuk ke Database.php. Ubah bagian 'database' menjadi 'database' => 'sistem_login_db', fungsinya agar program dapat tersambung pada database sistem_login_db

![image](https://user-images.githubusercontent.com/62319882/87042988-9e5e2980-c21e-11ea-82d8-9a63f4c2a4f5.png)

Selanjutnya, masuk ke env.php ubah namanya menjadi .env kemudian ganti bagian #CI_ENVIRONMENT menjadi #CI_ENVIRONMENT = development

![image](https://user-images.githubusercontent.com/62319882/87043278-fa28b280-c21e-11ea-96f3-4cacd4099880.png)

## 5. Pembuatan Tampilan Form Admin
Simpan template form pada htdocs/sistem-login/public

![image](https://user-images.githubusercontent.com/62319882/87043435-378d4000-c21f-11ea-94af-96fe0d705882.png)

Pada Visual Code, di sistem-login buka Views -> buat folder bernama templates -> pada folder templates buat file baru bernama content.php, footer.php, header.php, wrapper.php, dan buat folder baru juga di Views dengan nama login.php, register.php

![image](https://user-images.githubusercontent.com/62319882/87043634-8935ca80-c21f-11ea-94f2-572738401038.png)

![image](https://user-images.githubusercontent.com/62319882/87043658-99e64080-c21f-11ea-8cdb-755e8c3e2249.png)

### Pertama kita buat bagian header form. Pada Views, masuk ke header.php buat koding seperti dibawah ini

![image](https://user-images.githubusercontent.com/62319882/87043870-f0ec1580-c21f-11ea-9670-8a2f7e049039.png)

### Kedua kita buat bagian body form. Pada Views, masuk ke login.php buat koding seperti dibawah ini 

![image](https://user-images.githubusercontent.com/62319882/87044010-21cc4a80-c220-11ea-9923-3563986bf8e6.png)

### Ketiga kita buat bagian footer form. Pada Views, masuk ke footer.php buat koding seperti ini

![image](https://user-images.githubusercontent.com/62319882/87044132-52ac7f80-c220-11ea-98d7-03a80c6927ac.png)

## 6. Kemudian pada folder program simstem-login, masuk ke user.php, isi title dengan Form Login dan tampil mdengan login.
Dan tambahkan parameter echo view('templates/wrapper', $data);

![image](https://user-images.githubusercontent.com/62319882/87044450-b9ca3400-c220-11ea-9986-b2fe6be668d7.png)

## 7. Lalu pada folder program sistem-login, masuk ke Routes.php
Dibagian parameter setDefaultController isi dengan 'User' dan parameter setDefaultMethod isi dengan 'Index'

![image](https://user-images.githubusercontent.com/62319882/87045154-c0a57680-c221-11ea-8e1c-90cf54112968.png)

Maka hasil menjadi 

![image](https://user-images.githubusercontent.com/62319882/87045299-ee8abb00-c221-11ea-905d-662c393f2713.png)

## 8. Untuk mengubah title Header Form saat di buka
Dengan menmberi parameter title pada header.php

![image](https://user-images.githubusercontent.com/62319882/87045610-47f2ea00-c222-11ea-8c16-254fb55fb9cb.png)

Maka akan muncul hasil

![image](https://user-images.githubusercontent.com/62319882/87045692-5e994100-c222-11ea-9802-12af7c7858dd.png)

## 9. Masuk ke header.php
Ubah sedikit koding sebelumnya di header.php dengan menghapus bagian <!-- CSS Libraries -- --> . Dan pada Template CSS masukkan link href ke <?= base_url('template') ?>/assets/css/style.css"> dan <?= base_url('template') ?>/assets/css/components.css">

![image](https://user-images.githubusercontent.com/62319882/87046320-3bbb5c80-c223-11ea-8eb1-73d6d37c9f72.png)

## 10. Masuk ke footer.php
Pada Parameter Template JS File ubah script src menjadi <?= base_url('template') ?>/assets/js/scripts.js"> dan <?= base_url('template') ?>/assets/js/custom.js">

![image](https://user-images.githubusercontent.com/62319882/87047199-5cd07d00-c224-11ea-8ca7-7f4373156ef6.png)

Akan muncul hasil

![image](https://user-images.githubusercontent.com/62319882/87047406-acaf4400-c224-11ea-8662-c0802e50c233.png)

### Masuk ke login.php. Hapus koding bagian Login With Social, kemudian ganti Create On menjadi Create NOW letakkan kodingnya di bagian dalam form bekas Login With Social

![image](https://user-images.githubusercontent.com/62319882/87047644-f861ed80-c224-11ea-8211-880d2fa7ef77.png)

Akan muncul hasil

![image](https://user-images.githubusercontent.com/62319882/87047758-1891ac80-c225-11ea-8bbd-e3c38a22cc69.png)

## 11. Buat Form Register, agar Create NOW jika di klik muncul Form Register
### Pertama, masuk ke user.php. Tambahkan public function register()

![image](https://user-images.githubusercontent.com/62319882/87048033-732b0880-c225-11ea-97f2-e9316ec1ef5d.png)

Akan muncul hasil

![image](https://user-images.githubusercontent.com/62319882/87048125-8c33b980-c225-11ea-94b9-28ac65d8d33f.png)

### Kedua,untuk menambahkan gambar logo masuk ke register.php. Tambahkan koding <img src="<?= base_url('template') ?>/assets/img/stisla-fill-svg" alt="logo" width="100" class="shadow-light;

![image](https://user-images.githubusercontent.com/62319882/87051112-585a9300-c229-11ea-915e-a3b9273e303f.png)

Dan pada register.php hapus koding bagian ini

![image](https://user-images.githubusercontent.com/62319882/87051184-72947100-c229-11ea-91ea-5a93628d7c50.png)

Akan muncul hasil

![image](https://user-images.githubusercontent.com/62319882/87051239-863fd780-c229-11ea-96fa-5280cc123ba0.png)

## 12. Agar Form Register dapat menyimpan data dan masuk ke database di localhost
### Pertama masuk ke register.php, tambahkan parameter <?= base_url('user/regis') ?> pada form action

![image](https://user-images.githubusercontent.com/62319882/87051610-fea69880-c229-11ea-8864-ec0c31adef19.png)

### Kedua pada Folder program Sistem-login masuk ke Models tambahkan file bernama M_User.php
![image](https://user-images.githubusercontent.com/62319882/87051790-40374380-c22a-11ea-9064-c44ad9977fe4.png)

kemudian isi file M_User.php dengan koding seperti di bawah ini

![image](https://user-images.githubusercontent.com/62319882/87051829-4af1d880-c22a-11ea-9184-5ee16b5acd3d.png)

### Ketiga masuk ke user.php, tambahkan public function regis(), seperti ini

![image](https://user-images.githubusercontent.com/62319882/87051957-74126900-c22a-11ea-9b61-44a0e99c20df.png)

Sehingga apabila user memasukkan data yang salah akan muncul sebuah alert seperti dibawah ini

![image](https://user-images.githubusercontent.com/62319882/87052229-bc318b80-c22a-11ea-83cd-794f995043f9.png)

Namun dengan koding public function regis() diatas data email dan password akan terenkripsi dan firstname dan lastname user tidak muncul di database.

## 13. Agar Form Register dapat terhubung ke database sistem_login_db di localhost/phpMyAdmin
Masuk ke user.php, ubah koding pada public function regis() menjadi

![image](https://user-images.githubusercontent.com/62319882/87052734-509bee00-c22b-11ea-9809-496ac1327c84.png)

Kemudian masuk ke M_User.php , ubah koding menjadi

![image](https://user-images.githubusercontent.com/62319882/87052873-7e813280-c22b-11ea-9b51-7e8c010ec2c6.png)

Maka akan mucul hasil

![image](https://user-images.githubusercontent.com/62319882/87053371-141cc200-c22c-11ea-9e98-999dc8cb14cb.png)

Hasil di database

![image](https://user-images.githubusercontent.com/62319882/87053439-24cd3800-c22c-11ea-8ccf-fe7b90260c07.png)

### Lalu buat konek.php, untuk mengkoneksikan localhost ke program sistem_login

![image](https://user-images.githubusercontent.com/62319882/87053651-6b229700-c22c-11ea-8000-92df6bd4b7b6.png)

## 14. Buat validasi di bagian Form Login
Agar pada saat form login di klik Login dapat masuk ke halaman yang dituju
### Pertama, tambahkan koding pada login.php seperti ini

![image](https://user-images.githubusercontent.com/62319882/87054159-0156bd00-c22d-11ea-898c-5211ec385652.png)

### Kedua buat halaman Index.html pada htdocs/sistem-login/public sebagai isi halaman yg dituju nanti
misal seperti ini

![image](https://user-images.githubusercontent.com/62319882/87054373-39f69680-c22d-11ea-91eb-9b7bb71c3579.png)

Coba buka di localhost, pastikan register -> login sudah saling terhubung dan data di database bertambah sesuai dengan data register yang dibuat

![image](https://user-images.githubusercontent.com/62319882/87054446-509ced80-c22d-11ea-9671-cc0e2f0718b0.png)

Pastikan data masuk ke database

![image](https://user-images.githubusercontent.com/62319882/87054587-7b874180-c22d-11ea-91ec-db695a65d290.png)

Pastikan validasi pada button Login berhasil

![image](https://user-images.githubusercontent.com/62319882/87054721-a8d3ef80-c22d-11ea-849e-0fd6ccf24f31.png)

![image](https://user-images.githubusercontent.com/62319882/87054718-a83b5900-c22d-11ea-97db-024faf0e7c6d.png)

Jika input email atau password salah akan muncul sebuah alert peringatan :

![image](https://user-images.githubusercontent.com/62319882/87054830-c903ae80-c22d-11ea-8f99-793bf9836bfa.png)

Untuk mempercantik tampilan kita tambahkan background pada program Form

![image](https://user-images.githubusercontent.com/62319882/87054960-ee90b800-c22d-11ea-8ab2-e2e75fe221f2.png)

Hasil Akhir

![image](https://user-images.githubusercontent.com/62319882/87055059-0c5e1d00-c22e-11ea-99ff-20afd7817c6a.png)

