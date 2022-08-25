## Install Ubuntu Server

Sebelum melakukan instalasi ubuntu server, hal pertama yang harus kita lakukan adalah menginstall tools virtual machine serta meng-unduh file ISO server terlebih dahulu.Pada materi kali ini, kita akan menggunakan tool VirtualBox


Silahkan klik link dibawah untuk meng-unduh tools yang diperlukan.
### VirtualBox: <a href ="https://www.virtualbox.org/wiki/Downloads">Download</a>
### Ubuntu Server : <a href ="https://releases.ubuntu.com/20.04/ubuntu-20.04.4-live-server-amd64.iso">Download</a>

# Installation Ubuntu Server

### 1.Buka Virtual machine kalian, untuk contohnya disini menggunakan VirtualBox. Jika sudah langsung klik saja di bagian Mesin Kemudian Pilih Baru

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(2).png)

### 2.Nama Dan Sistem Operasi Diisi Dengan Nama Masing - Masing Dan Folder Mesin Tipe Linux Versi Ubuntu 64Bit

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(4).png)

### 3.Ukuran Memori 1GB Dan Klik Lanjut

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(8).png)

### 4.Pilih Buat Hardsik Virtual Sekarang Dan Klik Buat

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(9).png)

### 5.Pilih VDI(VirtualBox Disk Image) Dan Klik Lanjut

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(10).png)

### 6.Pilih Dialokasikan Secara Dinamik Dan Klik Lanjut

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(11).png)

### 7.Lokasi Dan Ukuran Berkas Pilih 10GB Dan Klik Buat

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(12).png)

### 8.Klik Mesin Yang Berada Di Pojok Kiri Atas Kemudian Pilih Pengaturan

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(15).png)

### 9.Klik Sistem Kemudian Hilangkan Centangnya di Floppy

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(17).png)

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(18).png)

### 10.Klik Penyimpanan Kemudian Disk Yang Kosong Diisi Dengan Disk iso Ubuntu Server

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(19).png)

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(20).png)

### 11.Klik Jaringan Dan Pilih Adaptor Ter-Bridge Dan Jangan Lupa Mode Promiscuous Izinkan Semua Kemudian Pilih Nama Jaringan Kalau Mau Pakai Kabel Lan Maka Memakai Realtek Kalau Mau Menggunakan Wifi Maka Memakai Qualcomm Wirelles (Tergantung Nama Hardware Wifi Dan Kabel Lan Masing - Masing

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(22).png)

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(23).png)

### 12.Selesai Dan Kemudian Jalankan Klik Mulai Atau Bisa Juga Di Double Click Kiri Mouse

![](https://github.com/Angga6699/Tugas/blob/main/Screenshot%20(24).png)

### 13.Jika sudah kalian akan muncul tampilan seperti gambar dibawah ini. Setelah itu pilih bahasa yang ingin digunakan English

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_18_50_18.png)

### 14.Pilih Install Ubuntu Server

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_18_52_05.png)

### 15.Jika sudah kalian akan muncul tampilan seperti gambar dibawah ini. Setelah itu pilih bahasa yang ingin digunakan English

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_18_54_14.png)

### 16.Pilih Continue Without Updating

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_18_54_41.png)

### 17.Klik Done

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_18_54_49.png)

### 18.Selanjutnya kita akan ubah konfigurasinya dari yang awalnya itu DHCPv4 menjadi Static.

### Keterangan:

### DHCP (Dynamic Host Protocol Configuration) : Alamat IP yang dapat berubah-ubah pada perangkat yang tersambung setiap kali terhubung kembali pada
### jaringan tersebut (otomatis).
### Static : Alamat IP tidak berubah-ubah dari yang telah diberikan oleh adminisitrator (setting manual)

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_18_55_00.png)

### 19.Pilih di bagian enp0s3, setelah itu pada bagia IPv4 Method ubah dari yang awalnya automatic menjadi manual. Setelah itu masukan detail IP pada form yang tersedia(kalian bisa masukkan saja IP yang sudah tertera di bagian DHCPv4). Jika sudah langsung tekan saja Save.

### Keterangan:

### Subnet : Istilah teknologi Informasi yang membedakan Network ID dan Host ID atau sebagai penentu porsi Network ID dan Host ID pada deretan kode biner
### Address : Alamat IP yang akan digunakan untuk Virtual Machine yang akan kalian buat. (kalian dapat mengisi bagian ini dengan IP yang sudah ada di bagian DHCP)
### Gateway : Perangkat komputer yang berfungsi untuk mengkoneksikan sebuah Jaringan komputer terhadap satu jaringan komputer yang lain.
### Name servers : Dibagian Name servers ini kalian cukup memasukkan IP DNS dari google supaya dapat terhubung dengan browser.

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_52_21.png)

### 20.Jika konfigurasi sudah selesai maka akan ada perubahan di bagian DHCPv4 tadi menjadi static

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_01_05.png)

### 21.Pada tahap selanjutnya kalian bisa skip dengan klik Done.

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_01_32.png)

### 22.Pada tahap selanjutnya kalian bisa skip lagi dengan klik Done.

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_01_38.png)

### 23.Disini kita dapat memilih bagian Custom storage layout. Kenapa kita memilih Custom storage layout karena kita akan membuat 2 buah partisi, jika sudah kalian pilih setelah itu langsung saja klik Done.

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_02_27.png)

### 24.Selanjutnya disini kita akan membuat 2 buah partisi untuk root dan swap. Langsung pilih saja di bagian /dev/sda lalu pilih di bagian Add GPT Partition. Untuk kapasitasnya kalian bisa samakan saja dengan gambar dibawah (kecuali untuk swap, kalian bisa setting semau kalian apabila merasa kurang).

### Keterangan :

### root adalah tempat dimana sistem kita itu ter-install.
### swap adalah suatu memory cadangan yang akan digunakan untuk server kita apabila memory utama sudah penuh.

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_04_45.png)

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_05_18.png)

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_06_09.png)

### 25.Jika sudah disini kita sudah berhasil membuat 2 partisi untuk root dan swap. Jika sudah langsung saja klik Done.

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_06_24.png)

### 26.Lalu akan muncul notifikasi untuk mengkonfirmasi semua konfigurasi yang sudah kita buat. Jika sudah langsung klik saja Continue.

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_06_41.png)

### 27.Selanjutnya masukan informasi seperti nama, username, dan password untuk server yang kalian buat. Jika sudah klik saja Done.

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_07_50.png)

### 28.Skip Aja Dengan Pilih Done

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_08_28.png)

### 29.Ditahapan ini jangan lupa untuk checklist bagian Install OpenSSH server gunanya adalah untuk me-remote server yang kita buat.

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_09_15.png)

### 30.Pada tahap selanjutnya skip dengan klik Done.

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_09_30.png)

### 31.Kita sudah selesai untuk tahapan instalasinya. Tunggu saja proses instalasi sampai selesai jika sudah selesai langsung saja klik Reboot Now.

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_19_09_49.png)

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga2_23_08_2022_20_50_30.png)

### 32.Jika tahapan installasi sudah selesai. Masukkan id beserta password yang sudah kalian set-up sebelumnya, Jika sudah maka kalian telah berhasil melakukan instalasi ubuntu server.

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_20_52_54.png)

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_20_52_42.png)

### 33.Untuk make sure apakah server yang kalian buat ini sudah terhubung ke dalam internet bisa gunakan perintah dibawah ini

### ping google.com

### Jika server kalian sudah terhubung ke dalam internet maka akan muncul seperti gambar dibawah ini.

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga_23_08_2022_20_56_37.png)

![](https://github.com/Angga6699/Tugas/blob/main/VirtualBox_Angga2_23_08_2022_20_55_57.png)

