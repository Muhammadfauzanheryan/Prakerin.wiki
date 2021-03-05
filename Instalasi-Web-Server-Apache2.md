### Instalasi Web Server Apache2 

Apache2 adalah  server web yang dapat dijalankan di banyak sistem operasi (Unix, BSD, Linux, Microsoft Windows dan Novell Netware serta platform lainnya) yang berguna untuk melayani dan memfungsikan situs web. Protokol yang digunakan untuk melayani fasilitas web/www ini menggunakan HTTP.

Web server adalah software yang dibuat untuk menyimpan file-file website seperti html, css, javascript, PHP, perl, python dan masih banyak lagi.

Pada kali ini saya akan melakukan instalasi web server apache yang dilakukan di virtualbox. Sebelum itu ada beberapa bahan yang perlu disiapkan, diantaranya:  
1. Aplikasi VM Virtualbox.  
2. File ISO debian 9.5 DVD-1.
3. Sistem Operasi Linux yang telah ter-install. Saya menggunakan sistem operasi debian 9.5.   
4. Aplikasi Browser. Misalnya chrome dan mozilla firefox.

### Tahap penginstalan:  
1. Buka sistem operasi debian 9.5 yang sudah terinstall pada virtualbox. Kemudian Login dengan username dan password kalian dan masuk ke root dengan perintah **_su_** kemudian isikan password root kalian.  

![Screenshot_1](https://user-images.githubusercontent.com/78801234/107638612-68948e00-6ca2-11eb-8593-497e9be4198d.jpg)

2. Selanjutnya ketikan perintah **_apt-get install apache2_** untuk menginstall apache nya dan konfirmasi dengan ketik **_y_** .  

![Screenshot_2](https://user-images.githubusercontent.com/78801234/107638704-85c95c80-6ca2-11eb-8245-d861524b2bbe.jpg)  

3. Kemudian akan ada perintah untuk memasukkan ISO debian binary-1.  

![Screenshot_3](https://user-images.githubusercontent.com/78801234/107638710-87932000-6ca2-11eb-885f-b9f775d0cfcd.jpg)

4. Klik menu **device** pada bagian atas kemudian pilih **optical drive** dan pilih **DVD-1.iso**. Jika sudah tekan **Enter** untuk melanjutkan proses penginstalan dan tunggu hingga prosesnya selesai.   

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

13. Selanjutnya pindah direktori dengan perintah **_cd /etc/apache2_**, kemudian **_cd sites-available_**. Jika sudah ketik perintah **_ls -lah_** untuk menampilkan file yang terdapat di direktori tersebut.  

![Screenshot_13](https://user-images.githubusercontent.com/78801234/107638737-8f52c480-6ca2-11eb-8561-b921c3457eb3.jpg)

14. Kemudian copy file **000-default.conf** dengan nama yang berbeda, disini saya akan meng-copy nya dengan nama **prakerin.conf**. Ketikkan perintah **_cp 000-default.conf prakerin.conf_** untuk meng-copy nya. Jika sudah buka file yang telah dicopy dengan perintah **_nano prakerin.conf_**.  

![Screenshot_14](https://user-images.githubusercontent.com/78801234/107638739-8f52c480-6ca2-11eb-8756-f794070dedf4.jpg)

15. Pada bagian **document root** tambahkan nama direktori yang telah dibuat tadi. Karena tadi saya membuat dengan nama prakerin, jadi tambahkan saja **/prakerin** setelah **/html** contohnya seperti gambar. Jika sudah silahkan di save.  

![Screenshot_15](https://user-images.githubusercontent.com/78801234/107851153-55b4c180-6e3a-11eb-8126-8cef20c36db1.jpg)

16. Selanjutnya masukkan perintah **_a2ensite prakerin.conf_** untuk mengaktifkan vhost yang telah dibuat pada apache.  

![Screenshot_16](https://user-images.githubusercontent.com/78801234/107851154-577e8500-6e3a-11eb-8b27-4df1fe5a2933.jpg)

17. Kemudian masukkan perintah **_cd /var/www_** untuk berpindah kedirektori **/var/www**. Selanjutnya pindahkan direktori prakerin ke dalam folder html dengan perintah **_mv prakerin -t html_** dan ketikkan **_ls -lah_** untuk melihat isi direktori **/var/www**.    

![Screenshot_17](https://user-images.githubusercontent.com/78801234/107851156-58afb200-6e3a-11eb-9c5b-639ad0367af2.jpg)

18. Selanjutnya masuk ke direktori **html** dengan perintah **_cd html_** dan ketikkan perintah **_ls -lah_** untuk melihat direktori **prakerin** yang telah dipindahkan tadi telah ada atau tidak.  

![Screenshot_18](https://user-images.githubusercontent.com/78801234/107851157-59484880-6e3a-11eb-881e-98bbdd670d1e.jpg)

19. Kemudian masukkan perintah **_systemctl restart apache2_** untuk merestart apache nya.  

![Screenshot_19](https://user-images.githubusercontent.com/78801234/107851158-59e0df00-6e3a-11eb-8288-0c399064507c.jpg)

20. Salanjutnya akses webserver apache pada browser dengan menuslikan **ip address/(namafolder)**, Misalnya untuk mengaksesnya saya menulis _**192.168.0.109/prakerin**_ pada pencarian browser. Kemudian klik file **_test.txt_** untuk melihatnya.   

![Screenshot_20](https://user-images.githubusercontent.com/78801234/107851159-5a797580-6e3a-11eb-8ade-01aa381cea93.jpg)

21. Dan webserver apache2 telah berhasil dibuat.  

![Screenshot_21](https://user-images.githubusercontent.com/78801234/107851160-5baaa280-6e3a-11eb-843e-39393ce4631e.jpg)