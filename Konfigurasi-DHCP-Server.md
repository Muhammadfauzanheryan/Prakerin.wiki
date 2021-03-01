DHCP (Dynamic Host Configuration Protocol) adalah protokol yang dipakai untuk memudahkan penyebaran alamat IP (internet protocol) secara otomatis ke perangkat lainnya. Tanpanya, konfigurasi harus dilakukan secara manual pada setiap komputer supaya mendapatkan alamat IP yang berbeda. Hal ini tentu akan merepotkan dan menghabiskan banyak waktu. 

Dalam jaringan komputer, terdapat istilah server dan client. DHCP server adalah sebuah perangkat yang bertugas untuk mengatur dan memberikan alamat IP secara otomatis kepada komputer client yang ada. Sementara itu, komputer /perangkat lain seperti handphone yang menerima alamat IP dari DHCP server disebut DHCP client. DHCP server biasanya memberikan alamat IP khusus yang dinamis pada setiap komputer client. Jadi, alamat IP yang dikirim oleh DHCP server dapat kadaluarsa pada waktu yang ditetapkan. 

Itulah penjelasan mengenai DHCP server , berikut ini langkah-langkah konfigurasi DHCP server

### Langkah-Langkah Konfigurasi
1. Pertama persiapkan dulu repositori nya pada **nano /etc/apt/sources.list**. Jika sudah save dengan tekan **ctrl+x** lalu klik **y** lalu **enter**.

![Screenshot_1](https://user-images.githubusercontent.com/78801234/109377701-9f53e080-78ff-11eb-94fb-a528452abdbc.jpg)

![Screenshot_2](https://user-images.githubusercontent.com/78801234/109377703-a0850d80-78ff-11eb-9df4-676880504d16.jpg)

2. Kemudian update repositori dengan perintah **apt-get update**.   

![Screenshot_3](https://user-images.githubusercontent.com/78801234/109377704-a11da400-78ff-11eb-835d-80af85cd64a5.jpg)

3. Install paket untuk dhcp servernya dengan perintah **apt-get install isc-dhcp-server**.  

![Screenshot_4](https://user-images.githubusercontent.com/78801234/109377705-a1b63a80-78ff-11eb-95d0-5ceb8a52be13.jpg)

4. Selanjutnya buka file dhcpd.conf dengan ketik perintah **nano /etc/dhcp/dhcpd.conf**.  

![Screenshot_5](https://user-images.githubusercontent.com/78801234/109377706-a24ed100-78ff-11eb-9c74-8a73997a19bf.jpg)  

Edit pada bagian slightly. Hilangkan tanda **#** dari subnet hingga tanda **}** dan edit konfigurasi ip dan domain untuk dhcp server yang sesuai.  

![Screenshot_6](https://user-images.githubusercontent.com/78801234/109377707-a2e76780-78ff-11eb-8913-7fa8618531bf.jpg)

5. Kemudian ketik perintah **nano /etc/default/isc-dhcp-server**.  

![Screenshot_7](https://user-images.githubusercontent.com/78801234/109377708-a37ffe00-78ff-11eb-9fe1-e8dbbc653c53.jpg)

Edit pada bagian interfaceipv4 dengan mengisi interfacenya yaitu **enp0s8**.   

![Screenshot_8](https://user-images.githubusercontent.com/78801234/109377709-a37ffe00-78ff-11eb-97b9-fb4910b7a541.jpg)

7. Selanjutnya ketik **nano /etc/network/interfaces**.  

![Screenshot_9](https://user-images.githubusercontent.com/78801234/109377710-a4189480-78ff-11eb-82ad-e7d171585dd1.jpg)

Tambahkan interface enp0s8 dengan mengisikan ip address, gateaway untuk dhcp server yang sesuai.  

![Screenshot_10](https://user-images.githubusercontent.com/78801234/109377712-a4b12b00-78ff-11eb-89d3-23563e0cbe48.jpg)

8. Kemudian ketik perintah **nano /etc/resolv.conf**.  

![Screenshot_11](https://user-images.githubusercontent.com/78801234/109377713-a549c180-78ff-11eb-9720-002dcf8d1daa.jpg)

Edit nameserver sesuai ip address dhcp dan edit search nya dengan hostnamenya.  

![Screenshot_12](https://user-images.githubusercontent.com/78801234/109377714-a549c180-78ff-11eb-9137-316dbc88346d.jpg)

9. Tulis perintah **/etc/init.d/networking restart** untuk merestart network hingga statusnya ok.   

![Screenshot_13](https://user-images.githubusercontent.com/78801234/109377715-a5e25800-78ff-11eb-943e-de9d3da881e8.jpg)

> Jika ada masalah silahkan cek konfigurasi sebelumnya.

10. Kemudian reboot sistemnya dengan peirntah **systemctl reboot**.  

![Screenshot_14](https://user-images.githubusercontent.com/78801234/109377717-a67aee80-78ff-11eb-9b3e-d6108231af14.jpg)

11. Selanjutnya restart dhcp servernya dengan perintah **systemctl restart isc-dhcp-server**.  

![Screenshot_15](https://user-images.githubusercontent.com/78801234/109377718-a67aee80-78ff-11eb-9073-2339966e72bf.jpg)

> Jika saat restart terdapat masalah maka ketik **journalctl -x** untuk melihat letak errornya, kemudian perbaiki errornya. 

12. Cek status dhcp server aakah sudah aktif atau belum dengan perintah **systemctl status isc-dhcp-server**  

![Screenshot_19](https://user-images.githubusercontent.com/78801234/109377721-a844b200-78ff-11eb-91ae-15bf67169be1.jpg)

### Pengujian
13. Untuk perngujian saya menggunakan debian 9.5 dengan tampilan GUI. Buka komputer client kemudian lihat detait networknya.  

![Screenshot_16](https://user-images.githubusercontent.com/78801234/109377719-a7138500-78ff-11eb-932d-308c2013cc9a.jpg)

14. Bisa dilihat client telah mendapatkan ip address dari dhcp server yang telah dibuat.

![Screenshot_18](https://user-images.githubusercontent.com/78801234/109377720-a7ac1b80-78ff-11eb-9731-11eb848fbe73.jpg)
