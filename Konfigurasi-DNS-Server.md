Domain Name Server atau DNS adalah sebuah sistem yang menghubungkan Uniform Resource Locator (URL) dengan Internet Protocol Address (IP Address). Normalnya, untuk mengakses internet, Kita perlu mengetikkan IP Address sebuah website. Namun dengan DNS Kita hanya perlu mengingat nama domain dan memasukkannya dalam address bar.

DNS adalah sistem yang meringkas kegiatan tersebut. DNS akan menerjemahkan domain tersebut ke dalam IP Address yang komputer pahami. Misalkan, Kita ingin mengakses Google. Daripada harus menuliskan 172.217.0.142 ke dalam address bar, Kita hanya tinggal memasukkan alamat Google.com. Tanpa DNS, Kita harus mengetikkan IP Address secara lengkap ketika ingin mengunjungi sebuah website.

### Langkah-Langkah Konfigurasi

1. Masuk ke debian dan login sebagai user root. Persiapkan repositori terlebih dahulu kemudian update dengan **apt-get update**.

2. Install paket bind9 dengan perintah **apt-get  install bind9**.

![Screenshot_1](https://user-images.githubusercontent.com/78801234/109387757-d7761600-7935-11eb-808f-b9f02b00e456.jpg)

3. Kemudian ketik perintah **nano /etc/hostname**. Edit file dengan mengisi hostname yang ingin dipakai untuk dns. Save dengan tekan **ctrl+x** lalu 
**y** lalu **enter**.

![Screenshot_3](https://user-images.githubusercontent.com/78801234/109387759-d9d87000-7935-11eb-889a-26f8451ecd9e.jpg)

4. Masuk ke file hosts dengan perintah **nano /etc/hosts**. Kemudian edit menjadi _ip address dns_ dan juga _hostname dns_.

![Screenshot_4](https://user-images.githubusercontent.com/78801234/109387761-da710680-7935-11eb-9e75-f4e74b9c782d.jpg)

5. Ketikan perintah **nano /etc/network/interfaces**. Kemudian isikan interface enp0s8 dengan ip address yang sesuai.

![Screenshot_5](https://user-images.githubusercontent.com/78801234/109387764-db099d00-7935-11eb-9abd-600bf4392056.jpg)

6. Pindah ke direktori bind dengan perintah **cd /etc/bind** , kemudian ketik **ls** untuk melihat file yang ada.

![Screenshot_6](https://user-images.githubusercontent.com/78801234/109387765-dba23380-7935-11eb-9b16-70da2146f227.jpg)

7. Kemudian copy file _db.127_ dan file _db.local_. Tuliskan perintah **cp db.127 [namafile]** dan **cp db.local [namafile]** ,kemudian ls untuk melihat hasilnya.

![Screenshot_7](https://user-images.githubusercontent.com/78801234/109387766-dc3aca00-7935-11eb-8f07-cef5c1b01d69.jpg)

8. Selanjutnya ketikan **nano named.conf.default.zones.** Ubah 3 oktet ip nya menjadi 3 oktet pertama dari ip dns kita yang ditulis dari belakang ke depan serta ubah menjadi hostname dns kita dan ubah file menjadi file yang telah dicopy.  

![Screenshot_8](https://user-images.githubusercontent.com/78801234/109387768-dcd36080-7935-11eb-839a-9b71fc57ceae.jpg)

9. Tuliskan perintah **nano db.23**. Kemudian ubah _localhost_ menjadi _hostname domain_ dan _angka 1_ merupakan oktet terakhir dari _ip address_ dns saya. 

![Screenshot_9](https://user-images.githubusercontent.com/78801234/109387769-dcd36080-7935-11eb-8cbf-c90e3495f93b.jpg)

10. Tuliskan **nano db.domain**. Kemudian ubah _localhostnya_ menjadi _nama domain_ dan _ip_ nya menjadi _ip address dns_.

![Screenshot_10](https://user-images.githubusercontent.com/78801234/109387770-dd6bf700-7935-11eb-979d-c9313505d1c6.jpg)

11. Kemudian ketikan **nano /etc/resolv.conf** dan ubah _nameserver_ menjadi _ip address_ dan _search_ menjadi _domain_.

![Screenshot_11](https://user-images.githubusercontent.com/78801234/109387771-de048d80-7935-11eb-8f3c-03cda6d6b0ed.jpg)

12. Restart network nya dengan perintah **/etc/init.d/networking restart** hingga status nya ok.

![Screenshot_12](https://user-images.githubusercontent.com/78801234/109387772-de9d2400-7935-11eb-8ce0-e68c60f5ec86.jpg)

> Jika status failed coba cek pada konfigurasi sebelumnya. Tuliskan perintah **journalctl -x** untuk melihat letak errornya.

13. Kemudian cek apakah dns telah listen dengan perintah **netstat -tulpen**.

![Screenshot_15](https://user-images.githubusercontent.com/78801234/109387776-dfce5100-7935-11eb-9f4d-85c5ef0d0525.jpg)

> Jika belum muncul cobalah untuk **reboot** terlebih dahulu

14. Install paket dnsutils dengan perintah **apt-get install dns-utils**.

![Screenshot_13](https://user-images.githubusercontent.com/78801234/109387773-de9d2400-7935-11eb-8a59-2c8fc0d74bfa.jpg)

15. Kemudian cek apakah dns sudah berhasil atau belum dengan perintah **nslookup [ip address]**.

![Screenshot_16](https://user-images.githubusercontent.com/78801234/109387777-e066e780-7935-11eb-8568-49b1c86f4b0d.jpg)

16. Coba cek lagi dengan **nslookup [domain name]**. Jika hasil seperti ini maka dns sudah berhasil.

![Screenshot_17](https://user-images.githubusercontent.com/78801234/109387778-e0ff7e00-7935-11eb-92fd-cef829bc18ed.jpg)
