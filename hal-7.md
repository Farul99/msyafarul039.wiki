# 7. Data Penjualan Berdasarkan Region
Format Tabulasi
Format tabulasi yang kita harapkan adalah:


Central n
***


West n
***


East n
***


## Algoritma Konversi
Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi yang diharapkan. Ikuti algoritma berikut untuk membuatnya:

1. Buatlah variabel array C.
2. Lakukan perulangan untuk setiap data.
3. Jika belum terdapat region yang sama didalam C simpan 
4. variabel region dan unit.

Jika terdapat region yang sama dalam C maka jumlahkan unit.
Algoritma diatas kita konversi dalam PHP:
![image](https://user-images.githubusercontent.com/64056842/80678899-02a99200-8ae6-11ea-880b-98facb2572a4.png)

Perhitungan tabulasi menggunakan fungsi `region($data)`. Buka browser maka akan muncul hasil sebagai berikut:

![image](https://user-images.githubusercontent.com/64056842/80679026-48665a80-8ae6-11ea-94e0-3efc5aacfeda.png)

Data akumulasi jumlah units berdasarkan region sudah diperoleh. Tapi format data tersebut belum seperti yang diharapkan. Sekarang kita perlu untuk mengkonversi data tersebut agar sesuai. Lakukan prosedur konversi sehingga fungsi region() menjadi seperti kode berikut:
![image](https://user-images.githubusercontent.com/64056842/80679999-32f23000-8ae8-11ea-9640-b4381af7a17d.png)


Perubahan kode diatas akan menghasilkan luaran sebagai berikut:
![image](https://user-images.githubusercontent.com/64056842/80679300-cfb3ce00-8ae6-11ea-9339-c869e2963d95.png)

Format data diatas sudah sesuai dengan tabulasi yang diharapkan. Selanjutnya kita dapat menggunakan data tersebut untuk divisualisasikan.

## Visualisasi
Jika format data sudah sesuai maka selanjutnya adalah memvisualkan data menggunakan Google Charts. Pertama, pastikan kode pada file `controllers/Visin.php` adalah seperti berikut:
![image](https://user-images.githubusercontent.com/64056842/80679569-4bae1600-8ae7-11ea-946c-109031af1504.png)

Selanjutnya update kode Javascript yang ada pada file view/visin.php menjadi seperti berikut ini:
![image](https://user-images.githubusercontent.com/64056842/80679718-9d56a080-8ae7-11ea-83ce-e10228ddd451.png)
Kode di atas menunjukkan bahwa proses menggambar grafik dilakukan oleh fungsi `drawChart(dataArray,type,container)`. Teknik ini dipakai untuk mengurangi penulisan kode secara berulang. Parameter pada fungsi `drawChart()` diantaranya adalah:

* dataArray
Data dalam format Array yang diperoleh dari hasil parsing data yang diperoleh dari variabel PHP. Proses parsing data dilakukan menggunakan Javascript menggunakan fungsi `JSON.parse()`.

* type
Tipe chart yang digunakan (‘pie', ‘bar', ‘column')

* container
Nama id dari elemen yang akan digunakan sebagai container grafik. Menampilkan data penjualan berdasarkan region dilakukan oleh kode berikut:
![image](https://user-images.githubusercontent.com/64056842/80680242-92504000-8ae8-11ea-9f35-a59bc8d1bab6.png)
Kode diatas menjukkan bahwa grafik digambar pada elemen dengan id region seperti yang ditunjukkan pada elemen HTML dibawah ini. (lihat kode pada bagian layout)
![image](https://user-images.githubusercontent.com/64056842/80680307-b6138600-8ae8-11ea-8c48-6e77dff69901.png)
Jalankan browser maka akan terlihat tampilan seperti berikut:
![image](https://user-images.githubusercontent.com/64056842/80680563-3934dc00-8ae9-11ea-95e1-5cb45d7350e3.png)
