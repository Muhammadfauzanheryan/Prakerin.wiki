### Instalasi Web Server Apache  
Pada kali ini saya akan melakukan instalasi web server apache yang dilakukan di virtualbox. Sebelum itu ada beberapa bahan yang perlu disiapkan, diantaranya:  
1. Aplikasi VM Virtualbox.  
2. Sistem Operasi Linux. Disini saya menggunakan debian 9.5.  

### Tahap penginstalan:  
1. Buka sistem operasi debian 9.5 yang sudah terinstall pada virtualbox. Kemudian Login dengan username dan password kalian dan masuk ke root dengan perintah **_su_** kemudian isikan password root.  
![Screenshot_1](https://user-images.githubusercontent.com/78801234/107638612-68948e00-6ca2-11eb-8593-497e9be4198d.jpg)

2. Selanjutnya ketikan perintah **_apt-get install apache2_** untuk menginstall apache nya dan konfirmasi dengan ketik **_y_** .  
![Screenshot_2](https://user-images.githubusercontent.com/78801234/107638704-85c95c80-6ca2-11eb-8245-d861524b2bbe.jpg)  

3. Kemudian akan ada perintah untuk memasukkan ISO debian binary-1.  
![Screenshot_3](https://user-images.githubusercontent.com/78801234/107638710-87932000-6ca2-11eb-885f-b9f775d0cfcd.jpg)

4. Klik menu **device** pada bagian atas kemudian pilih **optical drive** dan pilih **DVD-1 iso**. Jika sudah tekan **Enter** untuk melanjutkan proses penginstalan dan tunggu hingga prosesnya selesai.   
![Screenshot_4](https://user-images.githubusercontent.com/78801234/107638711-882bb680-6ca2-11eb-8d7b-93199a4b0c3d.jpg)

5. Kemudian masukkan perintah _**apt-get install net-tools**_.  
![Screenshot_5](https://user-images.githubusercontent.com/78801234/107638714-895ce380-6ca2-11eb-9adb-890f9656f589.jpg)

6. Ketikkan perintah **_ifconfig_** untuk melihat ip address pada debian ini.  
![Screenshot_6](https://user-images.githubusercontent.com/78801234/107638719-8a8e1080-6ca2-11eb-85e1-52b620f920d0.jpg)

7. Masukkan perintah **_cd /var/www/_** untuk berpindah ke direktori tersebut, kemudian ketik **_ls -lah_** untuk menampilkan isi direktori tersebut.  
![Screenshot_7](https://user-images.githubusercontent.com/78801234/107638721-8b26a700-6ca2-11eb-95e4-225594c1f54f.jpg)

8. Kemudian buatlah direktori baru, disini saya akan membuatnya dengan nama **prakerin**. Masukkan perintah **_mkdir -p prakerin_** untuk membuat direktori prakerin.  
![Screenshot_8](https://user-images.githubusercontent.com/78801234/107638723-8b26a700-6ca2-11eb-98f0-fb8a82b38423.jpg)

9. Selanjutnya masukkan perintah _chmod -R 755 (nama file)_, karena nama file saya prakerin jadi perintahnya **_chmod -R 755 prakerin_**.  
![Screenshot_9](https://user-images.githubusercontent.com/78801234/107638729-8cf06a80-6ca2-11eb-87b8-43c64ba23dc7.jpg)

10. Kemudian pindah ke direktori yang kita buat tadi dengan perintah **_cd prakerin_** dan buatlah file baru, disini saya akan membuat filenya dengan nama test dengan perintah **_touch test.txt_**.   
![Screenshot_10](https://user-images.githubusercontent.com/78801234/107638730-8d890100-6ca2-11eb-80c8-edd0434b84bd.jpg)

11. Selanjutnya masuk ke file yang telah dibuat tadi dengan perintah **_nano test.txt_**.  
![Screenshot_11](https://user-images.githubusercontent.com/78801234/107638733-8e219780-6ca2-11eb-821a-839e9af287c1.jpg)

12. Kemudian tulislah suatu kalimat dalam file tersebut, misalnya saya menulis **webserver prakerin**. Jika sudah simpan file dengan tekan **ctrl+x - y - Enter**.  
![Screenshot_12](https://user-images.githubusercontent.com/78801234/107638734-8eba2e00-6ca2-11eb-93a1-ffabdfb97979.jpg)

13. Selanjutnya pindah direktori dengan perintah **_cd /etc/apache2_**, kemudian **_cd /sites-available_**. Jika sudah ketik perintah **_ls -lah_** untuk menampilkan file yang terdapat di direktori tersebut.  
![Screenshot_13](https://user-images.githubusercontent.com/78801234/107638737-8f52c480-6ca2-11eb-8561-b921c3457eb3.jpg)

14.   
![Screenshot_14](https://user-images.githubusercontent.com/78801234/107638739-8f52c480-6ca2-11eb-8756-f794070dedf4.jpg)