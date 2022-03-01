### **Product Available On MNC**
1. **E-Biz**\
   E-Biz adalah aplikasi berbasis CMS (Corporate Management System) yang berguna untuk mengelola aktifitas finansial dalam lingkup perusahaan - perusahaan yang menjadi nasabah daripada MNC Bank.
   Kegiatan finansial yang dimaksud antara lain:
   - Pengalolaan Transaksi Pindah buku
   - Pengelolaan Transaksi Deposito
   - Pengelolaan Transaksi SKN/RTGS
   - Pengelolaan Transaksi VA
   - Pengelolaan Transaksi Penggajian
   - Basis informasi Rate Suku Bunga dan Valas

2. **ATM**\
   Aplikasi ATM berfungsi sebagai controller dan pengelolaan dari device - device ATM di MNC Bank.

3. **IVR**\
   Aplikasi IVR berfungsi sebagai controller dari fitur IVR di MNC Bank

4. **CAM**\
   Card Access Management (CAM) berfungsi sebagai interface segaligus UI bagi user MNC Bank untuk melayani pengelolaan kartu (debit maupun kredit)

5. **API Mobile**\
   Berfungsi sebagai antar muka bagi aplikasi backend mobile banking milik MNC Bank agar dapat berkomunikasi dengan baik pihak core maupun third party lainnya melalui middleware **Proswitching**
  
6. **Middleware Proswitching**\
   Berfungsi sebagai pusat control dan routing seluruh lalu lintas data dan messaging yang tersedia dalam environment **Proswitching**

7. **Interface Third Party Lain**\
   Selain product - product di atas, terdapat pula product - product lain sebagai pendukung. Contoh:
   - AJ
   - Prima
   - FX One
   - Gemalto
   - Biller
   - dll


### **Jaringan Server**

Berikut daftar server yang tersedia di MNC (Production)


| Role                 | IP           | Other Description                                                                 |
| -------------------- | ------------ | --------------------------------------------------------------------------------- |
| Server EBiz          | 10.172.1.201 | Terletak dalam DMZ                                                                |
| Server UM            | 10.5.37.200  | Berfungsi sebagai server aplikasi Corporate User Management dan Backend bagi EBiz |
| Server DB            | 10.5.37.202  | Sebagai server database bagi Server EBiz maupun Server UM                         |
| Server PSW           | 10.5.37.100  | Sebagai server middleware dan koneksi ke Core dan juga Proswitch Controller       |
| Server 3rd Interface | 10.5.37.101  | Sebagai server tempat semua interface 3rd party terpasang                         |
| Server ATM           | 10.5.37.103  | Sebagai server tempat semua aplikasi ATM terpasang                                |
| Server Repository    | 10.5.37.104  | Sebagai server penampungan sementara file - file backup log dan database          |

### **Lokasi Server**

Posisi atau lokasi server terhadap keseluruhan jaringan di MNC Bank


<img src="resources/mnc_server_map.png" width="520" height="380">

### **Topology Service**
####  **1. EBiz**
####  **2. ATM**
####  **3. IVR**
####  **4. CAM**
####  **5. Motion Middleware**


