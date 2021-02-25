# Hak Akses dan Kepemilikan

**CHMOD** adalah kependekan dari CHange MODe, atau terjemahan bebasnya adalah merubah mode. Mode disini adalah mode akses dari suatu file / direktori di sistem operasi Linux. Chmod berfungsi untuk mengatur hak akses atau permission terhadap suatu file/direktori kepada user, group dan other. Ada tiga jenis hak akses yang biasanya dipakai chmod beserta simbolnya, yaitu:

* r = read
* w = write
* x = execute  

Setiap file dan folder mempunyai kepemilikan yaitu owner dan group. Sedangkan others digunakan untuk user yang tidak menjadi pemilik serta tidak di dalam group yang sama. Semua file yang ada di dalam Linux mempunyai tiga tipe user

* owner = Semua user yang membuat dan memiliki file/direktori.
* group = Semua user merupakan anggota dari group yang sama.
* others = Semua user lain di dalam sistem yang bukan owner atau member dari sebuah group.

Jadi pada permission file linux akan seperti ini

**d rwx rwx rwx**

**d** diartikan sebagai direktori, _**rwx pertama**_ merupakan permission untuk _**owner**_ , _**rwx kedua**_ merupakan permission untuk _**group**_ , _**rwx ketiga**_ merupakan permission untuk _**other**_ dan tanda **-** yang berarti _**tidak ada permission**_.

Perintah chmod juga dapat menggunakan angka/numerik untuk mendeklarasikan tipe hak akses yang diinginkan.

* 0 = — = No permission
* **1 = –x = Execute**
* **2 = -w- = Write**
* 3 = -wx = Write and Execute
* **4 = r– = Read**
* 5 = r-x = Read and Execute
* 6 = rw- = Read and Write
* 7 = rwx = Read, Write, and Execute

Atau 7 berasal dari 1+2+4 yang artinya 1 (execute), 2 (write), 4 (read) jadi 7 menjadi (execute, write, dan read).

## Tugas

1. Sebelum melakukan edit permission terdapat beberapa hal yang perlu dilakukakn seperti buat user, grup, folder dan file. Pertama login dulu sebagai user root.  
![Screenshot_1](https://user-images.githubusercontent.com/78801234/109171537-76730480-77b4-11eb-8d92-eb1f15ca5aad.jpg)  
2. Selanjutnya buatlah user baru dengan perintah **useradd [namauser]** sebanyak yang diperlukan.  
![Screenshot_2](https://user-images.githubusercontent.com/78801234/109171546-783cc800-77b4-11eb-80e7-1728b7b331fb.jpg)  
3. Jika sudah buat grup dengan perintah **groupadd [namagroup]** sebanyak yang diperlukan.   
![Screenshot_3](https://user-images.githubusercontent.com/78801234/109171549-78d55e80-77b4-11eb-8fc7-cb6f170ea8c8.jpg)
4. Kemudian buat folder baru dengan perintah **mkdir -p [namafolder]**.  
![Screenshot_4](https://user-images.githubusercontent.com/78801234/109171550-796df500-77b4-11eb-8d14-afa2b34b4e85.jpg)
5. ![Screenshot_5](https://user-images.githubusercontent.com/78801234/109171554-7a068b80-77b4-11eb-9d30-99fbb35ba63a.jpg)
6. Kemudian masuk ke folder yang telah dibuat dan buatlah file baru dengan perintah **touch [namafile.txt]**.  
![Screenshot_6](https://user-images.githubusercontent.com/78801234/109171557-7a9f2200-77b4-11eb-845f-e008647b437b.jpg)
![Screenshot_7](https://user-images.githubusercontent.com/78801234/109171560-7a9f2200-77b4-11eb-9907-ae496b2d003c.jpg)
