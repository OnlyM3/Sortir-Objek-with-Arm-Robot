# Sortir Objek berdasarkan Perbedaan Bentuk menggunakan Arm Robot yang Terintegrasi FreeRTOS & Model AI FOMO
Tugas Besar Sistem Tertanam - Kelompok 4

Anggota Kelompok:
- Raffi Maulana (101022400096) jobdesk: electrical & program
- Wisnu Cahyo Widianto (101022400205) jobdesk: mechanical & dokumentasi
- Ahmad Malik Saputra (101022400165) jobdesk: AI program & training

Link terkaitr:
- Link Youtube:
- Link Wokwi:

Isi Folder :
- \code : berisi kode-kode program utama dan library yang dibutuhkan
- \doc  : berisi Laporan *.docx dan slide presentasi
- \datasheet : berisi file-file datasheet board, sensor dan aktuator yang dipakai

# Deskripsi
Robot arm ini akan memisahkan dan memindahkan objek yang berserakan berdasarkan perbedaan bentuk objek tersebut

Robot arm diintegrasikan dengan model AI FOMO sebagai model yang mengklasifikasi dan identifikasi perbedaan bentuk objek, lalu memindahkannya ke wadah yang sesuai dengan bentuk objeknya

Robot ini menggunakan FreeRTOS untuk menunjang task dari sistem robot itu sendiri, sehingga sistem kerja robot dapat berjalan dengan teratur dan stabil

Kami memakai ESP32-S3 Cam + cam OV2640 sebagai mikrokontroller yang memproses program sistem
