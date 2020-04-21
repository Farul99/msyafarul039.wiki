## 2. Menyiapkan Framework Pengembangan

Framework yang digunakan pada visualisasi data ini adalah:
* Codeigniter v3.x.x (PHP Framework)
* Uikit v3.x.x (UI Framework)
* Google Charts (Visualization Framework)

### Syarat Pengembangan

1. Web Service (Misal: Apache). Jika belum memiliki, Anda dapat memasangnya melalui pihak ketiga misalnya Xampp.
2. PHP (otomatis tersedia jika menggunakan Xampp).
3. Mysql (otomatis tersedia jika menggunakan Xampp).

Turorial ini menggunakan webservice Xampp. Oleh sebab itu, proses instalasi perangkat yang diperlukan disesuaikan pada ekosistem Xampp.

### Instalasi Codeigniter
Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP. Codeigniter dapat diperoleh dengan cara mengunduh di [website resminya](https://codeigniter.com/). Instalasi codeigniter dilakukan dengan cara:

1. Unduh file master Codeigniter v3.x.x
2. Extrak file CI dan letakkan folder CI pada folder `htdocs` Xampp. Nama folder yang kita gunakan adalah `visin-gcharts.`
3. Pastikan Xampp sudah berjalan dan akses melalui browser ke alamat `localhost/visin-gcharts.`

Instalasi Uikit
Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter. Berikut ini adalah langkah untuk mengintegrasikan Uikit kedalam Codeigniter:

Unduh [Uikit](https://getuikit.com/) dari web resmi. Versi yang kita gunakan adalah Uikit Versi 3.
Buat folder pada proyek Codeigniter dengan nama `vendor.` Simpan folder CSS dan JS dari Uikit kedalam folder `vendor/uikit/.`
Buka file `application/config/autoload.php` dan cari baris kode `$autoload['helper']=array().` Update menjadi `$autoload['helper']=array('url')` agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi seperti `base_url().`
Buat file `application/views/visin.php` dan isi dengan kode berikut;