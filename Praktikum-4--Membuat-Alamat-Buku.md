1.buat folder Buku-Alamat dengan angular menggunakan perintah ng new buku-alamat

2.setelah itu kita pasangkan template nya dengan perintah ng add @angular/material

![image](https://user-images.githubusercontent.com/62320463/80181090-650a1a80-862e-11ea-9811-de5a497a1e16.png)

3.pada app.module.ts masukan codingan seperti gambar

![image](https://user-images.githubusercontent.com/62320463/80179447-c3cd9500-862a-11ea-91d8-18d1c0c2419e.png)

![image](https://user-images.githubusercontent.com/62320463/80179481-d942bf00-862a-11ea-80d1-f62f910e3326.png)

4.pada app.component.ts masukan fungsi" seperti dibawah

![image](https://user-images.githubusercontent.com/62320463/80179525-f5466080-862a-11ea-8bb6-597b476827eb.png)

![image](https://user-images.githubusercontent.com/62320463/80179583-15761f80-862b-11ea-8f0a-a4f3449f2b59.png)

5.pada app.component.html

![image](https://user-images.githubusercontent.com/62320463/80179710-53734380-862b-11ea-821c-4b500fbb6aa3.png)

6.pada app.component.css

![image](https://user-images.githubusercontent.com/62320463/80179786-73a30280-862b-11ea-8fb6-978a326018d7.png)

7.selanjutnya buat folder tambah-alamat dengan perintah ng g c tambah-alamat dan pada tambah-alamat.component.ts masukan coding dibawah ini

![image](https://user-images.githubusercontent.com/62320463/80179827-8e757700-862b-11ea-98d3-af7b0984acd4.png)

8.pada tambah-alamat.component.html masukan codingan seperti dibawah

![image](https://user-images.githubusercontent.com/62320463/80180016-fa57df80-862b-11ea-99fc-27a550d94ee4.png)

9.lalu buat juga folder detail-alamat dengan perintah ng g c detail-alamat dan pada detail-alamat.component.ts masukan coding seperti ini

![image](https://user-images.githubusercontent.com/62320463/80180126-40ad3e80-862c-11ea-8146-1ed24e4d9c3b.png)

10.pada detail-alamat.component.html kita isikan seperti dibawah

![image](https://user-images.githubusercontent.com/62320463/80180211-6a666580-862c-11ea-8195-801e83daa118.png)

11.buat juga dialog-konfirmasi dengan perintah ng g c dialog-konfirmasi dan pada dialog-konfirmasi.component.ts kita isikan seperti ini

![image](https://user-images.githubusercontent.com/62320463/80180249-8833ca80-862c-11ea-8557-1eba30ef229b.png)

12.dialog-konfirmasi.html

![image](https://user-images.githubusercontent.com/62320463/80180288-a1d51200-862c-11ea-9636-b9dfac31a7d7.png)

13.lalu download folder https://github.com/faridsurya/restapi_codeigniter3 setelah itu extract pada xampp/htdocs dan ubah nama folder extract menjadi rest-api

![image](https://user-images.githubusercontent.com/62320463/80180386-d6e16480-862c-11ea-93c9-136785c9fa12.png)

14.selanjutnya buat api.service.ts dengan perinta ng g service api lalu codingan dibawah diisikan pada api.service.ts

![image](https://user-images.githubusercontent.com/62320463/80180468-04c6a900-862d-11ea-980b-58238f7a15e7.png)

15.tambahkan codingan dibawah pada xampp\htdocs\rest-api\application\config\database.php

![image](https://user-images.githubusercontent.com/62320463/80180541-2a53b280-862d-11ea-8ebb-9a92696f8ac0.png)

16.xampp\htdocs\rest-api\application\controllers\api.php tambahkan juga code seperti dibawah

![image](https://user-images.githubusercontent.com/62320463/80180615-5cfdab00-862d-11ea-81a9-30af022fa807.png)

![image](https://user-images.githubusercontent.com/62320463/80180669-769ef280-862d-11ea-9f3c-34ad60c4a274.png)

17.lalu buatlah database buku_alamat dengan tabel alamat dan sesuaikan kolom seperti ini

![image](https://user-images.githubusercontent.com/62320463/80180731-9a623880-862d-11ea-8997-e6b7c574c725.png)

18.jalankan perintah ng build --base-href ./ dan pindahkan folder dist ke xampp/htdocs, ubah nama folder dist menjadi buku-alamat agar bisa dijalan dibrowser

![image](https://user-images.githubusercontent.com/62320463/80180807-bc5bbb00-862d-11ea-9f2a-82397335ffe6.png)

![image](https://user-images.githubusercontent.com/62320463/80180857-de553d80-862d-11ea-929a-bf4ab0905490.png)

19.hasil network pada browser

![image](https://user-images.githubusercontent.com/62320463/80180911-ffb62980-862d-11ea-9b47-9890efb412e6.png)
