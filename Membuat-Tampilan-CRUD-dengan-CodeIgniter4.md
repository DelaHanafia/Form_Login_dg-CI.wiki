# Pada pembahasan kali ini kita akan membuat tampilan CRUD (Create,Update,Delete) menggunakan CodeIgniter 4 dengan modal Bootstrap
## Langkah Pertama
Untuk membuat CRUD dengan CodeIgniter 4 dan Modal Bootstrap, yang perlu dipersiapkan:
1. CodeIgniter 4
2. JQuery v3.4.1 bisa pakai yang online
https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.11.2/css/all.min.css
3. Bootstrap v4.4.x. bisa pakai yang online
https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css

Pada tutorial kali ini untuk Bootstrap dan JQuery nanti akan di gunakan pada view, jadi tinggal copas tidak perlu download
## Langkah Kedua
Kemarin kita sudah membuat form login dengan CodeIgniter 4 maka kali ini kita akan menggunakan folder project kemarin, jadi tinggal membuat file Model baru, file Controller baru, dan file View baru seperti ini

![image](https://user-images.githubusercontent.com/62319882/87547195-f4c2e080-c6d4-11ea-9884-ae866a80dbfa.png)

Database dll menggunakan yang kemarin saja.

## Langkah Ketiga
Kemudian kita buat file model bernama "User_model.php" pada folder "App/Models", kemudian ketik koding seperti dibawah ini,dengan 'user' merupakan nama tabel yang ada di database

![image](https://user-images.githubusercontent.com/62319882/87547557-79156380-c6d5-11ea-902d-1361adca6b75.png)

![image](https://user-images.githubusercontent.com/62319882/87547586-87fc1600-c6d5-11ea-9093-e43842b0d5a6.png)

## Langkah Keempat
Lalu buat file Controller dengan nama "User_login.php" pada folder "App/Controller", kemudian ketik koding seprti dibawah ini. Pada public function index terdapat /user_view itu merupakan file view yang akan ditampilkan

![image](https://user-images.githubusercontent.com/62319882/87547855-e9bc8000-c6d5-11ea-93c7-58d960e1b1a8.png)

![image](https://user-images.githubusercontent.com/62319882/87547881-f3de7e80-c6d5-11ea-95d8-4a63371856b9.png)

## Langkah Kelima
Selanjutnya buat file view bernama "User_view.php" pada folder "App/Views", kemudian buat koding seperti ini :

![image](https://user-images.githubusercontent.com/62319882/87548051-2ab49480-c6d6-11ea-974a-47705f40b035.png)

![image](https://user-images.githubusercontent.com/62319882/87548077-31430c00-c6d6-11ea-9f54-464764661f82.png)

![image](https://user-images.githubusercontent.com/62319882/87548090-386a1a00-c6d6-11ea-9c36-4fe8e2547127.png)

![image](https://user-images.githubusercontent.com/62319882/87548126-415aeb80-c6d6-11ea-9a1d-8d1b53861a61.png)

![image](https://user-images.githubusercontent.com/62319882/87548176-50419e00-c6d6-11ea-8a9e-d1ac9c69759a.png)

![image](https://user-images.githubusercontent.com/62319882/87548188-56d01580-c6d6-11ea-8cac-80d83ed774c4.png)

![image](https://user-images.githubusercontent.com/62319882/87548206-5df72380-c6d6-11ea-864a-fcf142ed0783.png)

## Langkah Keenam
Buka link seperti ini: 
http://localhost/sistem-login/public/user_login/index\
untuk membuka hasil tampilan CRUD yang telah dibuat, seperti ini:

![image](https://user-images.githubusercontent.com/62319882/87548708-13c27200-c6d7-11ea-8068-b63602192c51.png)

Bila di klik Add New maka

![image](https://user-images.githubusercontent.com/62319882/87548769-2dfc5000-c6d7-11ea-9ea8-31b764e4eed4.png)

Bila di klik Edit

![image](https://user-images.githubusercontent.com/62319882/87549163-a9f69800-c6d7-11ea-8a26-419a7608792e.png)

Bila di klik Delete

![image](https://user-images.githubusercontent.com/62319882/87549239-c8f52a00-c6d7-11ea-80ec-049d7ce2dba2.png)

## Langkah Ketujuh
Agar saat kita klik Login lalu masuk ke dalam tampilan CRUD maka caranya
Buka file view login.php lalu cari kodingan bagian //pengecekan inputan password dengan database, ganti dengan koding ini:

![image](https://user-images.githubusercontent.com/62319882/87549577-330dcf00-c6d8-11ea-817d-49deae2a9cdf.png)

Bagian user_login/index user_login merupakan nama controller, dan index merupakan nama functionnya. Fungsinya apabila kilta login dengan email yang telah terdaftar dalam database dia akan otomatis masuk ke halaman CRUD

![image](https://user-images.githubusercontent.com/62319882/87549869-8d0e9480-c6d8-11ea-928b-2efa9b5fe178.png)

![image](https://user-images.githubusercontent.com/62319882/87549918-9ef03780-c6d8-11ea-97f3-6ca2214ef897.png)

Selesai yeey! 👍 



