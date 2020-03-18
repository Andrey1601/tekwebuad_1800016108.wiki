-.** NodeJs**

Singkat cerita, NodeJS adalah sebuah framework Javascript yang dapat dijalankan di server dan dapat mengelola maupun mengolah request data dari client. Tentu saja prosedur pengolahan maupun pengembangan NodeJS tidak sama dengan server side programming pada umumnya seperti PHP atau pun ASP. Prosedur dan pengolahan antara NodeJS dan bahasa pemrograman web lain akan saya bahas pada artikel lain.

NodeJS datang bersama sebuah manajer paket (Package Manager) yang sangat sering dipakai oleh developer Javascript maupun web pada umumnya, yakni NPM (Node Package Manager). Manajer paket ini berbasis CLI (Command Line Interface), dan dapat dipakai untuk ‘mencuplik’ library Javascript lain di server NPM itu sendiri. Salah satu library yang populer di NPM tentunya adalah Cordova / Phonegap.

Berkaitan dengan Phonegap, pada artikel tutorial ini penulis akan mempraktikkan bagaimana melakukan instalasi NodeJS & NPM pada komputer berspesifikasi Windows untuk kebutuhan pengembangan (development) aplikasi berbasis Phonegap terbaru maupun pengembangan aplikasi NodeJS itu sendiri._ Selamat mencoba teman-teman_ !

-.** cara menginstal NodeJS*

    1.Bagi pengguna Windows, NodeJS Installer tersedia pada situs resmi NodeJS, yakni dialamat 
      https://nodejs.org/download/. Pilih Windows Installer dan jangan lupa untuk menyesuaikan kondisi versi Windows 
      pembaca, apakah sistem dengan 32 bit atau 64 bit ?

    2.Cukup mudah memasang NodeJS pada komputer dengan spesifikasi Windows begitu juga Linux. Pada praktik ini Penulis 
      menggunakan OS Windows 7. Berikut adalah detail langkah-langkah yang perlu pembaca ketahui :

      Lakukan instalasi step by step seperti biasa.
      Sesampai pada bagian Custom Setup, pembaca perlu berhenti sejenak dan memahami bahwa Installer NodeJS akan 
      melakukan pengesetan otomatis Path NPM / Node pada environment variable Windows.

-. **mengecek hasil instalasi NodeJS**
Untuk melakukan verifikasi apakah NodeJS / NPM telah terpasang dengan sempurna di Windows, pembaca hanya cukup 
membuka CMD (Command Line) Windows dan mengetikkan perintah npm  kemudian Enter


       ![](https://www.google.com/search?safe=strict&tbs=simg:CAQSpwIJ8CJ-AYXylq8amwILELCMpwgaYApeCAMSJgjLA1LUAckDjxnKA-UW0gG6DOcz1TOBJ880_1Ty_1NM402z3oM-I9GjAH7jsM8bi2rEwXNkcQOsbzc3XtE0JjmU9OARG8VFQMoewcNdHDmtT-Cb7qFNI_1ZHMgBAwLEI6u_1ggaCgoICAESBEqIv3MMCxCd7cEJGpUBCh0KCnNjcmVlbnNob3TapYj2AwsKCS9tLzAxemJudwoYCgZudW1iZXLapYj2AwoKCC9tLzA1ZndiChoKCHN5bW1ldHJ52qWI9gMKCggvbS8wZjI4bQoiCg9ibGFjay1hbmQtd2hpdGXapYj2AwsKCS9tLzAxZzZncwoaCghwcmludGluZ9qliPYDCgoIL20vMGM1bXEM&q=screenshot&tbm=isch&sa=X&ved=2ahUKEwiZ27KdnKPoAhXKYisKHRW3B04Qwg4oAHoECAsQJw)

Jika hasil command seperti tampilan diatas, maka instalasi NodeJS sudah berhasil.