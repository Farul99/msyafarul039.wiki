## 2. Menyiapkan Framework Pengembangan

Framework yang digunakan pada visualisasi data ini adalah:
* Codeigniter v3.x.x (PHP Framework)
* Uikit v3.x.x (UI Framework)
* Google Charts (Visualization Framework)

### Syarat Pengembangan

1. Web Service (Misal: Apache). Jika belum memiliki, Anda dapat memasangnya melalui pihak ketiga misalnya Xampp.
2. PHP (otomatis tersedia jika menggunakan Xampp).
3. Mysql (otomatis tersedia jika menggunakan Xampp).

> Turorial ini menggunakan webservice Xampp. Oleh sebab itu, proses instalasi perangkat yang diperlukan disesuaikan pada ekosistem Xampp.

### Instalasi Codeigniter
Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP. Codeigniter dapat diperoleh dengan cara mengunduh di [website resminya](https://codeigniter.com/). Instalasi codeigniter dilakukan dengan cara:

1. Unduh file master Codeigniter v3.x.x
2. Extrak file CI dan letakkan folder CI pada folder `htdocs` Xampp. Nama folder yang kita gunakan adalah `visin-gcharts.`
3. Pastikan Xampp sudah berjalan dan akses melalui browser ke alamat `localhost/visin-gcharts.`

Instalasi Uikit
Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter. Berikut ini adalah langkah untuk mengintegrasikan Uikit kedalam Codeigniter:

1. Unduh [Uikit](https://getuikit.com/) dari web resmi. Versi yang kita gunakan adalah Uikit Versi 3.
2. Buat folder pada proyek Codeigniter dengan nama `vendor.` Simpan folder CSS dan JS dari Uikit kedalam folder `vendor/uikit/.`
3. Buka file `application/config/autoload.php` dan cari baris kode `$autoload['helper']=array().` Update menjadi `$autoload['helper']=array('url')` agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi seperti `base_url().`
4. Buat file `application/views/visin.php` dan isi dengan kode berikut;
![image](https://user-images.githubusercontent.com/64056842/79863841-a3bb8d00-8402-11ea-97fa-677284e1c38a.png)
5. Buat file `application/controllers/Visin.php` dan isi dengan kode dibawah ini. Fungsi `$this->load->view('visin');` akan menampilkan view ke file `views/visin.php.`
![image](https://user-images.githubusercontent.com/64056842/79864562-d9ad4100-8403-11ea-8cec-6db9f9b9871b.png)
6. Update file `application/config/routes.php`. Cari baris kode yang berisi `$route['default_controller'] = 'welcome';` dan ganti menjadi `$route['default_controller'] = 'visin';`. Ini akan membuat default controller mengarah ke `Visin.php` sehingga saat diakses melalui browser `localhost/visin-gcharts` maka akan mengarah ke halaman visin.
7. Yeah! Uikit sudah berhasil dipasang di Codeigniter. Kode pada langkah 4 akan membuat spinner yang berada di tengah halaman.
![image](https://user-images.githubusercontent.com/64056842/80674028-fa982500-8ada-11ea-9af3-3439475bf6d3.png)

## Instalasi Google Charts
Google Charts merupakan framework visualisasi data. Berisi grafik-grafik yang dapat digunakan secara mudah untuk memvisualkan data. Google Charts tidak menyediakan file-file yang harus disimpan dalam file lokal kita, tapi menyediakan tautan librari yang dapat diintegrasikan kedalam proyek Codeigniter. Ikuti langkah berikut untuk memasang Google Charts kedalam Codeigniter.

1. Lampirkan tautan librari Javascript pada elemen `head`. Update file `application/views/visin.php:`
![image](https://user-images.githubusercontent.com/64056842/80674242-801bd500-8adb-11ea-98ef-3b3ca01cc2ab.png)
2. Buat sample grafik berikut ini untuk memeriksa apakah librari sudah berhasil diintegrasikan kedalam Codeigniter. Update file `application/views/visin.php`
![image](https://user-images.githubusercontent.com/64056842/80674429-06381b80-8adc-11ea-9a81-eae4fa9091e3.png)
3. Akses melalui `localhost/visin-gcharts`. Yups! Visualisasi pertama kita berhasil ditampilkan.
![image](https://user-images.githubusercontent.com/64056842/80674505-43041280-8adc-11ea-8d4c-b5965ffa6a4c.png)

