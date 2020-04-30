# 4. Menentukan Data Row
Data row dapat bersumber dari berbagai macam sumber daya terstruktur misalnya sql, json, excel, csv, atau xml. Data row tersebut harus disesuaikan dengan framework pengembangan yang kita gunakan. Misalnya jika kita menggunakan Codeigniter sebagai framework pengembangan maka data row harus tersedia dalam format array PHP. Sumber data dapat berupa sql database atau JSON file.

Studi kasus ini menggunakan sumber data dalam format file JSON. Oleh sebab itu kita memerlukan prosedur untuk mengkonversi data pada file JSON menjadi data dalam format Array PHP.

## Menyiapkan Data dalam File JSON
Studi kasus ini adalah menggunakan sumber data dari file JSON. Anda dapat memperoleh data tersebut di repostori [Github](https://github.com/faridsurya/dataset). 
Untuk menggunakan file JSON tersebut pada project Codeigniter, buat folder pada proyek Codeigniter `visin-gcharts/assets` dan letakkan file json di dalamnya.

## Membaca File JSON
Update file `application/controllers/Visin.php` menjadi seperti berikut ini:
![image](https://user-images.githubusercontent.com/64056842/80675066-beb28f00-8add-11ea-8c00-e72fc1092882.png)

Untuk sementara kode `$this->load->view('visin');` dinonaktifkan terlebih dahulu untuk memeriksa apakah file json sudah berhasil dibaca. Pembacaan file json tersebut menggunakan fungsi `file_get_contens()`. Buka browser utuk memastikan file berhasil terbaca.
![image](https://user-images.githubusercontent.com/64056842/80675249-3680b980-8ade-11ea-87f4-51180f540ed8.png)
Jika tampilan sudah seperti diatas maka file json sudah berhasil dibaca. Selanjutnya adalah memahami struktur data json untuk dilakukan konversi sesuai dengan struktur yang sesuai dengan data row yang diharapkan.

## Memahami Struktur Data JSON
Struktur data yang berhasil dibaca adalah sebagai berikut:
![image](https://user-images.githubusercontent.com/64056842/80675374-7a73be80-8ade-11ea-9098-e5f2f20cd377.png)

Kita asumsikan bahwa file json tersebut didefinisika sebagai varibell `data`. Maka untuk mengakses data row pada data json tersebut adalah `data[2]['data']`. Bilangan `2` merupakan index dari `data` dimana lokasi data row berada.

Data row yang kita harapkan adalah sebagai berikut:

23-01-2009 Central Kivell Binder 50 19.99 999.50
Mengkonversi data JSON menjadi Array PHP
Setelah memahami struktur data json yang akan diolah, tahap berikutnya adalah mengkonversi data json tersebut dalam format Array PHP. Update kode pada `Visin.php` menjadi seperti berikut ini:
![image](https://user-images.githubusercontent.com/64056842/80675577-02f25f00-8adf-11ea-8117-04b5befd388c.png)

Kode diatas memiliki tiga tahapan untuk dapat memperoleh data row. Tahapan tersebut adalah:

1. Memaca file json dalam bentuk string dengan variabel `$dataStringJson.`
2. Mengkonversi data string json menjadi Array Json menggunakan `json_decode().`
3. Mengakses data row yang diperlukan. Dalam kasus ini data row berada pada index 2 dan variabel `data`.
Variabel `$data=$dataJson[2]->data;` merupakan variabel yang akan kita olah lebih lanjut.

