# Permission ( Hak Akses ) & Kepemilikan

**Chown** merupakan perintah di Linux yang berasal dari singkatan dari change owner (ubah mode). Perintah ini digunakan untuk mengubah kepemilikan pada suatu file atau folder kepada user tertentu. Tujuannya adalah supaya hanya user yang mempunyai file atau folder itu yang bisa membukanya.

**CHMOD** adalah kependekan dari CHange MODe, atau terjemahan bebasnya adalah merubah mode. Mode disini adalah mode akses dari suatu file / direktori di sistem operasi Linux. Chmod berfungsi untuk mengatur hak akses atau permission terhadap suatu file/direktori kepada user, group dan other. Ada tiga jenis hak akses yang biasanya dipakai chmod beserta simbolnya, yaitu:

* r = read
* w = write
* x = execute  

Setiap file dan folder mempunyai kepemilikan yaitu owner dan group. Sedangkan others digunakan untuk user yang tidak menjadi pemilik serta tidak di dalam group yang sama. Semua file yang ada di dalam Linux mempunyai tiga tipe user

* owner/user = Semua user yang membuat dan memiliki file/direktori.
* group = Semua user merupakan anggota dari group yang sama.
* others = Semua user lain di dalam sistem yang bukan owner atau member dari sebuah group.

Jadi kepemilikan file linux menjadi 

**Ugo** . u yaitu user . g yaitu group dan o yaitu other.

Dan permission file linux akan seperti ini

**d rwx rwx rwx**

**d** diartikan sebagai direktori, _**rwx pertama**_ merupakan permission untuk _**user**_ , _**rwx kedua**_ merupakan permission untuk _**group**_ , _**rwx ketiga**_ merupakan permission untuk _**other**_ dan tanda **-** yang berarti _**tidak ada permission**_.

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

1. Sebelum melakukan edit permission terdapat beberapa hal yang perlu dilakukan seperti membuat user, grup, folder dan file. Pertama login dulu sebagai super user atau root.  

![Screenshot_1](https://user-images.githubusercontent.com/78801234/109171537-76730480-77b4-11eb-8d92-eb1f15ca5aad.jpg)  

2. Selanjutnya buatlah user baru dengan perintah **useradd [namauser]** sebanyak yang diperlukan.  

![Screenshot_2](https://user-images.githubusercontent.com/78801234/109171546-783cc800-77b4-11eb-80e7-1728b7b331fb.jpg)  

3. Jika sudah, buat grup dengan perintah **groupadd [namagroup]** sebanyak yang diperlukan.   

![Screenshot_3](https://user-images.githubusercontent.com/78801234/109171549-78d55e80-77b4-11eb-8fc7-cb6f170ea8c8.jpg)

4. Kemudian buat folder baru dengan perintah **mkdir -p [namafolder]**.  

![Screenshot_4](https://user-images.githubusercontent.com/78801234/109171550-796df500-77b4-11eb-8d14-afa2b34b4e85.jpg)

5. Selanjutnya atur user yang dengan membaginya kedalam grup yang berbeda.  

![Screenshot_5](https://user-images.githubusercontent.com/78801234/109171554-7a068b80-77b4-11eb-9d30-99fbb35ba63a.jpg)  

6. Cek apakah user telah masuk kedalam grup yang tadi dibuat dengan perintah **cat /etc/group**.  

![Screenshot_11](https://user-images.githubusercontent.com/78801234/109254795-4dd72300-7825-11eb-9233-2769f71a43a5.jpg)  

Bisa dilihat user telah masuk ke grupnya masing masing.  

![Screenshot_11a](https://user-images.githubusercontent.com/78801234/109254796-4e6fb980-7825-11eb-9c24-8d006b87b925.jpg)

7. Kemudian masuk ke folder yang telah dibuat dan buatlah file baru dengan perintah **touch [namafile.txt]**.  

![Screenshot_6](https://user-images.githubusercontent.com/78801234/109171557-7a9f2200-77b4-11eb-845f-e008647b437b.jpg)  

Lakukan pada setiap folder yang telah dibuat.  

![Screenshot_7](https://user-images.githubusercontent.com/78801234/109171560-7a9f2200-77b4-11eb-9907-ae496b2d003c.jpg)  

### g+w filename

1. Pindah direktori dengan perintah **cd /tkj-a** kemudian ketik **ls -lah** untuk menampilkan permission dan kepemilikan flie nya.  

![Screenshot_15](https://user-images.githubusercontent.com/78801234/109252595-8a545000-7820-11eb-807f-83bc1d366bcf.jpg)

2. Ubah permission filenya dengan perintah **chmod -R [namafile]**   

![Screenshot_16](https://user-images.githubusercontent.com/78801234/109252597-8c1e1380-7820-11eb-8277-605e1357c8f6.jpg)

3. Ubah kepemilikan filenya dengan perintah **chown -R [namauser]:[namagrup] [namafile]**.   

![Screenshot_17](https://user-images.githubusercontent.com/78801234/109252601-8cb6aa00-7820-11eb-845c-1bd9c1eab444.jpg)

4. Masuk sebagai user fauzan untuk mengetes permission dan kepemilikan dengan perintah **su fauzan** kemudian **nano fauzan.txt**   

![Screenshot_18](https://user-images.githubusercontent.com/78801234/109252604-8de7d700-7820-11eb-9325-759e1e63acf7.jpg)

5. Coba edit filenya kemudian save dengan **ctrl x** lalu ketik **y** lalu **enter**. Maka file dapat disimpan karena telah mendapat hak akses dan diedit oleh pemilik folder.  

![Screenshot_19](https://user-images.githubusercontent.com/78801234/109252607-8de7d700-7820-11eb-868d-f13275415c0e.jpg)

6. Selanjutnya coba untuk mengedit filenya dengan user lain yang beda group.  

![Screenshot_20](https://user-images.githubusercontent.com/78801234/109252608-8e806d80-7820-11eb-827a-cca6af2c2dc1.jpg)

7. Maka ketika di save akan terdapat error permission denied.  

![Screenshot_21](https://user-images.githubusercontent.com/78801234/109252610-8f190400-7820-11eb-861d-e6151ebc154b.jpg)

### g-wx filename 

1. Masuk ke folder lain dengan perintah **cd [namafolder]** kemudian **ls -lah** untuk melihat hak akases dan kepemilikan filenya.  

![Screenshot_22](https://user-images.githubusercontent.com/78801234/109372315-80dbee00-78db-11eb-920c-5adcd627cabb.jpg)

2. Ubah hak akses dengan perintah **chmod g+wx [namafile]**.  

![Screenshot_23](https://user-images.githubusercontent.com/78801234/109372316-81748480-78db-11eb-875d-4bef483a1b39.jpg)

3. Kemudian coba ubah lagi hak aksesnya dengan perintah **chmod g-wx**.  

![Screenshot_24](https://user-images.githubusercontent.com/78801234/109372317-820d1b00-78db-11eb-9048-918990d29284.jpg)

4. Ubah kepemilikan dengan perintah **chown**.  

![Screenshot_25](https://user-images.githubusercontent.com/78801234/109372319-82a5b180-78db-11eb-9174-3af91f516abf.jpg)

5. Selanjutnya tes edit file dengan masuk sebagai user yang memegang kepemilikan file.  

![Screenshot_26](https://user-images.githubusercontent.com/78801234/109372320-833e4800-78db-11eb-9306-4ad6783cd6c5.jpg)

6. Terdapat tulisan _is not writable_ yang berarti file dapat diedit.  

![Screenshot_27](https://user-images.githubusercontent.com/78801234/109372322-83d6de80-78db-11eb-81a4-5c588c3a0c59.jpg)

7. Selanjutnya ke user yang berbeda group dan coba edit filenya.  

![Screenshot_28](https://user-images.githubusercontent.com/78801234/109372324-83d6de80-78db-11eb-89b3-bb9cbc8d353c.jpg)

8. Terdapat tulisan _is unwritable_ yang berarti file tersebut tidak dapat diedit karena tidap mendapat hak akses.  

![Screenshot_29](https://user-images.githubusercontent.com/78801234/109372327-846f7500-78db-11eb-9d65-6466ef1d6654.jpg)
  

### o+w  

1. Masuk ke folder dengan perintah cd kemudian ls -lah.  

![Screenshot_30](https://user-images.githubusercontent.com/78801234/109372701-86d2ce80-78dd-11eb-88c8-e52e0053046b.jpg)

2. Ubah kepemilikan fle dengan chown.  

![Screenshot_31](https://user-images.githubusercontent.com/78801234/109372703-8803fb80-78dd-11eb-918e-4bce3d19d539.jpg)

3. Ubah permission file dengan perintah chmod.  

![Screenshot_32](https://user-images.githubusercontent.com/78801234/109372704-8803fb80-78dd-11eb-927e-f0598ad791b1.jpg)

4. Masuk sebagai user yang berbeda group atau sebagai other.  

![Screenshot_33](https://user-images.githubusercontent.com/78801234/109372705-889c9200-78dd-11eb-8979-e7500e1d8c0e.jpg)

5. File tersebut dapat diedit karena dengan mendapat permission untuk other atau user yang berbeda group.  

![Screenshot_34](https://user-images.githubusercontent.com/78801234/109372706-89352880-78dd-11eb-842f-74244f25e663.jpg)

6. Kemudian masuk sebagai user di grou yang sama.  

![Screenshot_35](https://user-images.githubusercontent.com/78801234/109372707-89cdbf00-78dd-11eb-814b-8308d286d8e9.jpg)

7. Maka file tidak dapat diedit karena user di group yang sama tidak mendapat permission file.   

![Screenshot_36](https://user-images.githubusercontent.com/78801234/109372708-8a665580-78dd-11eb-8148-c59224ee223e.jpg)


### o-rwx  

1. Pindah ke direktori utama dengan perintah **cd ..** kemudian **ls -lah**.   

![Screenshot_37](https://user-images.githubusercontent.com/78801234/109373053-5429d580-78df-11eb-9a72-071a04700ed6.jpg)

2. Ubah permission folder nya dengan **chmod** kemudian **ls -lah**.  

![Screenshot_38](https://user-images.githubusercontent.com/78801234/109373054-555b0280-78df-11eb-8591-12b81f0e2818.jpg)

3. Pindah kefolder yang telah diubah permission nya kemudian masuk sebagai salah satu user di group yang berbeda atau other dan buka salah satu file didalamnya.  

![Screenshot_39](https://user-images.githubusercontent.com/78801234/109373055-55f39900-78df-11eb-9502-b6770f2f6c37.jpg)

4. Maka akan ada _error permission denied_ karena user yang berada diluar grup tidak mendapatkan akses raed, write dan execute.  

![Screenshot_40](https://user-images.githubusercontent.com/78801234/109373058-55f39900-78df-11eb-8ada-711fa74722b7.jpg)
