FTP (File Transfer Protocol) adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengirimkan file ke komputer (download) atau mengirimkan file ke server (upload). 

Sebelum melalukan konfigurasi instal terlebih dahulu WinSCP untuk melakukan pengujian. WinSCP dapat didonwload pada situs resminya yaitu [https://winscp.net/eng/download.php](https://winscp.net/eng/download.php)

### Langkah-Langkah Konfigurasi

1. Login ke Debian sebagai _super user_ atau _root_.

2. Persiapkan repositori terlebih dahulu pada **nano etc/apt/sources.list**. Jika sudah maka update dengan **apt-get update**.

3. Install paket _ProFTP_ dengan perintah **apt-get install proftpd**. 

![Screenshot_1](https://user-images.githubusercontent.com/78801234/109409736-cece2000-79c7-11eb-9140-5880238b158b.jpg)

4. Buatlah user baru untuk mengkases FTP dengan perintah **adduser [nama user]** , buat password nya kemudian _enter_ saja pada bagian selanjutnya , kemudian tulis _y_.

![Screenshot_2](https://user-images.githubusercontent.com/78801234/109409738-d097e380-79c7-11eb-9cf6-ced162e56b41.jpg)

5. Pindah ke direktori proftpd dengan perintah **cd /etc/proftpd**.

![Screenshot_3](https://user-images.githubusercontent.com/78801234/109409741-d1307a00-79c7-11eb-87a9-d57f99aa7696.jpg)

6. Buat direktori baru dengan perintah **mkdir [namafolder]**.

![Screenshot_4](https://user-images.githubusercontent.com/78801234/109409742-d1c91080-79c7-11eb-8d2a-e036fa55c13d.jpg)

7. Ubah permission nya dengan perintah **chmod 655 [namafolder]**.

![Screenshot_5](https://user-images.githubusercontent.com/78801234/109409743-d261a700-79c7-11eb-8c67-f1fba589a1e5.jpg)

8. Buat group baru dengan perintah **addgroup [namagroup]**. 

![Screenshot_6](https://user-images.githubusercontent.com/78801234/109409744-d2fa3d80-79c7-11eb-895b-aa2e332fa7e9.jpg)

9. Restart FTP nya dengan perintah **systemctl restart proftpd**.

![Screenshot_7](https://user-images.githubusercontent.com/78801234/109409746-d392d400-79c7-11eb-9fe1-a0937ad0d2c4.jpg)
 
10. Cek status FTP sudah running atau belum dengan perintah **systemctl status proftpd.**

![Screenshot_8](https://user-images.githubusercontent.com/78801234/109409747-d42b6a80-79c7-11eb-90a7-e35b84b1e40c.jpg)

### Pengujian

11. Buka WinSCP yang sudah diinstall. Login dengan memasukan _ip address_ pada bagian hostname. Masukkan _username_ dan _password_ yang tadi telah dibuat.

![Screenshot_10](https://user-images.githubusercontent.com/78801234/109437284-ae997200-7a56-11eb-9835-644edfae6bd5.jpg)

12. Transfer file dari file manager kita ke FTP server dengan cara men-drag file nya.

![Screenshot_11](https://user-images.githubusercontent.com/78801234/109409751-d55c9780-79c7-11eb-96c8-d37b154b9ff8.jpg)

Klik ok untuk mentransfer filenya.

![Screenshot_12](https://user-images.githubusercontent.com/78801234/109409752-d5f52e00-79c7-11eb-97b2-fb56f83abd8d.jpg)

13. Kemudian buka FTP server pada browser dengan menuliskan ftp://ipaddress . Login dengan mengisikan username dan password yang telah dibuat. 

![Screenshot_14](https://user-images.githubusercontent.com/78801234/109438271-cfb09180-7a5b-11eb-85d2-d44b6d41b7e4.jpg)

14. Jika sudah tampil file seperti ini, download file tersebut dengan meng-klik file tersebut.

![Screenshot_13](https://user-images.githubusercontent.com/78801234/109409753-d68dc480-79c7-11eb-8ec7-9a30aef3dba1.jpg)

![Screenshot_16](https://user-images.githubusercontent.com/78801234/109438276-d17a5500-7a5b-11eb-837d-66e28167bb25.jpg)