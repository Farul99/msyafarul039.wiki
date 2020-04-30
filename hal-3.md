# 3. Tahapan Visualisasi
Untuk dapat menyajikan sejumlah besar informasi sekaligus maka kita perlu mengerjakan visualiasasi ini secara bertahap. Tahapan yang dapat kita lakukan adalah sebagi berikut:

1. Menentukan data row yang akan kita olah. Data row merupakan sekumpulan baris data yang memuat beberapa variabel informasi. Tabel dibawah ini merupakan contoh data row. Data row dapat berasal dari satu atau beberapa tabel dalam sql, misalnya, atau berasal dari sumber lain misalnya API sebuah sistem atau file excel. Tahap pertama yang harus kita siapkan dalam visualisasi data adalah **memastikan bahwa data yang kita miliki sudah dalam bentuk terstruktur** dalam baris data. Contoh struktru baris data adalah sebagai berikut:

| nim | gender |semester| ipk |

| — | — | — | — |

| 0786373 | L | 3 | 3.25 |

| 0786374 | P | 3 | 3.45 |


1. Menyusun problem statement. Data row pada poin 1 memuat variabel gender, semester, dan ipk untuk mahasiswa dengan nim tertentu. Tabel tersebut sudah memiliki informasi, misalnya, mahasiswa dengan nim 0786373 adalah laki-laki yang sedang menempuh semester 3 dan memiliki IPK 3.25. Tetapi data tersebut belum memiliki informasi secara menyeluruh yang dapat memberikan pengetahuan tertentu. Oleh sebab itu kita perlu untuk menyusun problem statemen yang dapat menggambarkan informasi apa saja yang akan disampaikan kepada pengguna.

Contoh problem statement berdasarkan baris data pada poin 1, misalnya; a) Bagaimana rata-rata IPK berdasarkan semester. b) Bagaimana perbandingan jumlah mahasiswa laki-laki dan perempuan. c) Bagaimana perbandingan jumlah mahasiswa laki-laki dan perempuan berdasarkan semester. d) Bagaimana perbandingan jumlah mahasiswa berdasdarkan semester. e) Bagaimana perbandingan jumlah mahasiswa berdasarkan rentang IPK tertentu.

1. Membuat data tabel dalam format cross tabulation. Langkah berikutnya adalah menyusun cross tabulation berdasarkan baris data dan problem statement. Satu probem statement akan menghasilkan satu cross tabulation. Mungkin tahap ini akan memerlukan algoritma untuk membuat data row menjadi format cross tabulation yang kita inginkan.
2. Menentukan teknik visualisasi. Teknik visualisasi merupakan bentuk visual yang digunakan untuk menampilkan data. Secara umum teknik visualisasi terdiri dari Pie Chart (diagram lingkaran), Bar Chart (diagram batang), line chart (diagram garis), atau gabungan antara bar chart dan line chart. Pada tahap ini, kita menganisa teknik yang tepat untuk setiap cross tabulation yang sudah dibuat pada tahap sebelumnya.
3. Menentukan layout. Tahap layouting merupakan tahap menentukan posisi dari setiap visualisasi pada layar utama visualisasi agar pengguna dapat menerima sejumlah besar informasi sekaligus. Oleh sebab itu halaman visualisasi sebaiknya merupakan single page sehingga aspek penyampaian informasi secara sekaligus dapat terpenuhi.

> Tutorial ini menggunakan satu data row yang akan kita dimonstrasikan secara menyeluruh menggunakan tahap visualisasi.