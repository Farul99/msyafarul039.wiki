# 10. Data Penjualan Berdasarkan Bulan di Tahun Tertentu
Struktur data yang diharapkan untuk menampilkan data penjualan berdasdarkan bulan di tahun tertentu adalah sebagai berikut:
![image](https://user-images.githubusercontent.com/64056842/80683220-0fca7f00-8aee-11ea-9d5c-3e0c6b70be2d.png)
Struktur diatas akan menghasilkan data yang dikelompokkan berdasarkan bulan dan tahun.

Update file `controllers/Visin.php`:
![image](https://user-images.githubusercontent.com/64056842/80683561-9ed79700-8aee-11ea-8504-97f142cdcd9f.png)

Variabel `$result` yang dihasilkan dari program diatas memiliki struktur sebagai berikut:
![image](https://user-images.githubusercontent.com/64056842/80683742-dd6d5180-8aee-11ea-96b3-f43837faf127.png)
Bilangan ‘1' dan ‘2' merupakan bulan yang diperoleh dari data `OrderDate`. Struktur terebut belum sesuai dengan struktur yang diharapkan. Oleh sebab itu perlu dilakukan proses lebih lanjut untuk memperoleh struktur data yang diharapkan.

Selanjutnya, update juga file `views/visin.php`:
![image](https://user-images.githubusercontent.com/64056842/80684044-48b72380-8aef-11ea-905d-5f44987969df.png)

Tampilan yang dihasilkan dari program diatas adalah:
![image](https://user-images.githubusercontent.com/64056842/80684154-74d2a480-8aef-11ea-9a0e-efff9906eaab.png)
