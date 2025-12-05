#  Perancangan dan Implementasi Sistem Keamanan Helm Sepeda Motor Berbasis Sensor Getaran dan Sensor Ultrasonik dengan Mekanisme Kendali Push Button

## Latar Belakang
Helm merupakan salah satu perlengkapan keselamatan yang sangat penting bagi pengendara sepeda motor. Selain berfungsi sebagai pelindung kepala dari risiko cedera akibat kecelakaan, helm juga memiliki nilai ekonomis yang cukup tinggi, terutama helm dengan merek ternama dan berkualitas premium. Harga helm yang relatif mahal menjadikannya sebagai salah satu barang yang berpotensi tinggi untuk menjadi sasaran pencurian, khususnya di area parkir umum seperti kampus, pusat perbelanjaan, perkantoran, dan fasilitas umum lainnya.

Maraknya kasus kehilangan helm akibat pencurian menunjukkan bahwa sistem pengamanan helm yang selama ini digunakan masih tergolong lemah. Pada umumnya, pengendara hanya menggantungkan helm pada stang motor atau meletakkannya di atas spion tanpa pengamanan tambahan yang memadai. Kondisi ini sangat memudahkan pelaku kejahatan untuk mengambil helm tanpa kesulitan berarti, terlebih apabila helm tersebut memiliki merek yang mahal dan bergengsi.

Berdasarkan permasalahan tersebut, diperlukan sebuah solusi berupa alat pengaman tambahan yang mampu meningkatkan tingkat keamanan helm secara efektif. Oleh karena itu, dirancanglah sebuah alat pencegah pencurian helm berbasis sensor getaran dan sensor ultrasonik yang mampu mendeteksi adanya getaran akibat upaya pengambilan serta mendeteksi keberadaan objek yang mendekat di sekitar helm. Alat ini dilengkapi dengan sistem alarm sebagai peringatan dini serta mekanisme pengaktifan dan penonaktifan menggunakan push button agar dapat digunakan dengan mudah oleh pengguna.


## Rumusan Masalah
Berdasarkan latar belakang tersebut, rumusan masalah yang diangkat dalam proyek ini adalah sebagai berikut:

1. Bagaimana prinsip kerja alat keamanan helm berbasis sensor getaran dan sensor ultrasonik dalam mendeteksi adanya indikasi upaya pencurian?

2. Bagaimana merancang mekanisme kontrol berbasis push button tunggal yang mampu membedakan antara penekanan satu kali (single-click) untuk mengaktifkan sistem dan penekanan dua kali (double-click) dalam rentang waktu 300 ms untuk menonaktifkan sistem?

## Tujuan

Berdasarkan rumusan masalah yang telah ditetapkan, maka tujuan dari perancangan alat pencegah pencurian helm ini adalah sebagai berikut:

1. Untuk mengetahui dan menjelaskan prinsip kerja alat pencegah pencurian helm berbasis sensor getaran dan sensor ultrasonik dalam mendeteksi adanya indikasi upaya pencurian.

2. Untuk merancang dan mengimplementasikan mekanisme kontrol berbasis push button tunggal yang mampu membedakan penekanan satu kali (single-click) sebagai perintah untuk mengaktifkan sistem dan penekanan dua kali (double-click) dalam rentang waktu 300 ms sebagai perintah untuk menonaktifkan sistem.


## Cara Kerja
Alat keamanan helm ini bekerja dengan memanfaatkan dua jenis sensor, yaitu sensor getaran (vibration sensor) dan sensor ultrasonik sebagai pendeteksi adanya indikasi upaya pencurian. Sensor getaran berfungsi mendeteksi adanya gerakan atau guncangan pada helm, di mana apabila getaran terdeteksi secara terus-menerus selama 5 detik, maka sistem akan memberikan peringatan berupa bunyi alarm melalui buzzer. Sementara itu, sensor ultrasonik berfungsi mendeteksi keberadaan objek yang mendekat di sekitar helm dalam radius 100 cm, dan apabila jarak tersebut terpenuhi, buzzer juga akan aktif sebagai tanda peringatan. Pengoperasian sistem dilakukan menggunakan sebuah push button, di mana satu kali penekanan (single-click) digunakan untuk mengaktifkan sistem keamanan (armed), sedangkan dua kali penekanan (double-click) dalam rentang waktu 300 ms digunakan untuk menonaktifkan sistem (disarmed), sehingga alat dapat dioperasikan dengan mudah dan efisien oleh pengguna.

##  Alat dan Bahan
Pada proyek ini, alat dan bahan yang digunakan adalah sebagai berikut:
1. **Mikrokontroler**: Arduino Uno
2. **Sensor Getaran**: Mendeteksi guncangan atau getaran pada helm/motor.
3. **Sensor Ultrasonik**: Mengukur jarak objek asing di sekitar helm (radius deteksi 100 cm).
4. **Buzzer**: Sebagai indikator suara untuk memberikan peringatan audio dengan pola tertentu.
5. **Push Button**: Tombol fisik untuk mengaktifkan (single-click) dan menonaktifkan (double-click) sistem.
6. **Kabel jumper dan breadboard**: Untuk menyusun rangkaian prototipe.
7. **Sumber daya**: Daya dari port USB laptop/PC atau adaptor 5V untuk Arduino.
8. **Laptop**: Untuk memprogram Arduino menggunakan Arduino IDE dan memonitor keluaran melalui Serial monitor
   
> **Catatan:**  
>Jumlah komponen dapat bertambah sesuai perkembangan proyek. Saat ini, sistem masih dalam tahap pengembangan awal dan bersifat konvensional.
