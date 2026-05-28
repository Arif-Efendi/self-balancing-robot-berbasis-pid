# Self Balancing Robot - ESP32, MPU6050, dan PID

Project ini adalah implementasi robot self-balancing berbasis ESP32 yang menggunakan sensor MPU6050 untuk membaca kemiringan robot, kontrol PID untuk menghitung koreksi keseimbangan, dan motor controller untuk menggerakkan dua motor DC.

Program utama berada pada file `PROGRAM_TERBARU.ino`. Sketch membaca data akselerometer dari MPU6050, menghitung sudut kemiringan, memprosesnya melalui PID, lalu mengirim output koreksi ke motor agar robot dapat mempertahankan posisi seimbang.

## Fitur Utama

- Menggunakan ESP32 sebagai board utama.
- Membaca sudut kemiringan robot menggunakan sensor MPU6050.
- Menggunakan kontrol PID untuk menjaga keseimbangan.
- Mengatur dua motor DC melalui driver motor H-bridge kompatibel.
- Menampilkan nilai sudut dan output PID melalui Serial Monitor.
- Parameter PID dan setpoint dapat disesuaikan untuk proses tuning.

## Komponen Hardware

Komponen yang digunakan atau dibutuhkan untuk menjalankan project ini:

- Board ESP32.
- Sensor MPU6050.
- Driver motor H-bridge kompatibel.
- Dua motor DC gearbox.
- Roda dan chassis robot.
- Baterai atau power supply yang sesuai dengan kebutuhan ESP32, motor, dan driver motor.
- Kabel jumper dan konektor pendukung.

> Pastikan sumber daya untuk motor dan ESP32 stabil. Motor biasanya membutuhkan arus lebih besar dibanding board mikrokontroler, sehingga kualitas power supply sangat berpengaruh pada kestabilan robot.

## Library yang Dibutuhkan

Install library berikut melalui Arduino IDE sebelum melakukan upload program:

- `Adafruit MPU6050`
- `Adafruit Unified Sensor`
- `PID_v1`
- `LMotorController`
- `Wire` bawaan Arduino

Jika library `LMotorController` tidak tersedia melalui Library Manager, tambahkan library tersebut secara manual ke folder library Arduino.

## Konfigurasi Pin

Konfigurasi pin berikut diambil langsung dari sketch `PROGRAM_TERBARU.ino`.

| Fungsi | Pin ESP32 |
| --- | ---: |
| ENA | 18 |
| IN1 | 5 |
| IN2 | 17 |
| ENB | 2 |
| IN3 | 16 |
| IN4 | 4 |

Pastikan wiring pada driver motor mengikuti konfigurasi pin tersebut. Jika arah putaran motor terbalik, cek kembali koneksi `IN1`, `IN2`, `IN3`, dan `IN4`, atau tukar polaritas motor sesuai kebutuhan mekanik robot.

## Parameter PID

Nilai PID awal yang digunakan pada sketch:

| Parameter | Nilai |
| --- | ---: |
| `Kp` | 60 |
| `Ki` | 270 |
| `Kd` | 2.2 |
| `setpoint` | 172.50 |
| `MIN_ABS_SPEED` | 30 |
| `Sample Time` | 10 ms |
| `Output Limit` | -255 sampai 255 |

Nilai tersebut adalah titik awal tuning. Setiap robot dapat membutuhkan nilai PID yang berbeda karena perbedaan berat, posisi sensor, jenis motor, diameter roda, tegangan baterai, dan desain mekanik.

## Cara Menggunakan

1. Buka Arduino IDE.
2. Install board ESP32 melalui Boards Manager jika belum tersedia.
3. Install semua library yang dibutuhkan.
4. Buka file `PROGRAM_TERBARU.ino`.
5. Pilih board ESP32 yang sesuai.
6. Pilih port serial yang terhubung ke ESP32.
7. Upload program ke board.
8. Buka Serial Monitor dengan baud rate `115200`.
9. Amati nilai `Angle` dan `Output` untuk membantu proses tuning.

Contoh output pada Serial Monitor:

```text
Angle: -7.42 Output: 125.36
Angle: -6.98 Output: 118.54
Angle: -6.51 Output: 111.20
```

## Tuning dan Kalibrasi

Untuk mendapatkan keseimbangan yang baik, lakukan tuning secara bertahap:

1. Pastikan sensor MPU6050 terpasang kuat dan tidak mudah bergeser.
2. Letakkan robot pada posisi mendekati tegak.
3. Cek nilai sudut pada Serial Monitor.
4. Sesuaikan `setpoint` jika posisi tegak robot tidak sesuai dengan nilai awal.
5. Atur `Kp` untuk menentukan respons utama terhadap error sudut.
6. Tambahkan `Kd` untuk meredam osilasi atau gerakan berlebihan.
7. Sesuaikan `Ki` untuk mengurangi error jangka panjang.
8. Uji perubahan sedikit demi sedikit agar perilaku robot mudah diamati.

Catatan tuning:

- Jika robot lambat merespons, nilai `Kp` mungkin terlalu kecil.
- Jika robot bergetar atau terlalu agresif, nilai `Kp` atau `Ki` mungkin terlalu besar.
- Jika robot berosilasi, nilai `Kd` dapat dinaikkan secara bertahap.
- Jika motor tidak bergerak ketika koreksi kecil, sesuaikan `MIN_ABS_SPEED`.

## Troubleshooting

| Masalah | Kemungkinan Penyebab | Solusi |
| --- | --- | --- |
| MPU6050 tidak terdeteksi | Wiring I2C salah, sensor tidak mendapat daya, atau alamat sensor tidak terbaca | Periksa koneksi VCC, GND, SDA, SCL, lalu pastikan sensor terpasang dengan benar |
| Motor tidak bergerak | Driver motor tidak mendapat daya, pin salah, atau library motor belum benar | Periksa power driver, wiring pin, dan instalasi `LMotorController` |
| Motor bergerak berlawanan arah | Polaritas motor atau input driver terbalik | Tukar kabel motor atau sesuaikan koneksi input driver |
| Robot langsung jatuh | Setpoint belum sesuai atau nilai PID belum stabil | Kalibrasi posisi tegak dan lakukan tuning PID bertahap |
| Robot bergetar kuat | Nilai PID terlalu agresif atau mekanik tidak kokoh | Kurangi parameter PID tertentu dan pastikan chassis serta sensor terpasang kuat |
| Serial Monitor tidak menampilkan data | Baud rate salah atau board belum berjalan | Gunakan baud rate `115200` dan reset board |

## Struktur Repository

```text
.
|-- PROGRAM_TERBARU.ino
`-- README.md
```

## Upload ke GitHub

Jika folder project belum menjadi repository Git, jalankan perintah berikut dari folder project:

```bash
git init
git add PROGRAM_TERBARU.ino README.md
git commit -m "Add self balancing robot project"
git branch -M main
git remote add origin https://github.com/username/nama-repository.git
git push -u origin main
```

Ganti `username` dan `nama-repository` sesuai akun serta repository GitHub yang digunakan.

Jika menggunakan GitHub Desktop:

1. Pilih menu `File` > `Add Local Repository`.
2. Pilih folder project ini.
3. Buat repository jika diminta.
4. Commit file `PROGRAM_TERBARU.ino` dan `README.md`.
5. Publish repository ke GitHub.

## Catatan Pengembangan

- Jangan mengubah nilai PID secara ekstrem dalam satu percobaan.
- Pastikan baterai dalam kondisi cukup sebelum pengujian.
- Lakukan pengujian awal dengan memegang robot agar tidak jatuh keras.
- Perubahan mekanik kecil dapat memengaruhi tuning PID secara signifikan.

## Lisensi

Belum ada lisensi khusus yang ditambahkan pada repository ini. Tambahkan file lisensi jika project akan dibagikan dengan aturan penggunaan tertentu.
