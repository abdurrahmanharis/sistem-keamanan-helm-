# 🏍️ SISTEM KEAMANAN HELM MOTOR CERDAS BERBASIS FUSI SENSOR DAN KENDALI PUSH BUTTON

## Perancangan dan Implementasi Sistem Keamanan Helm Sepeda Motor Berbasis Sensor Getaran dan Sensor Ultrasonik dengan Mekanisme Kendali Push Button

**Dibuat oleh:** Muhammad Abdurrahman Haris (2306030025)

---

## 💡 Konsep Proyek

Proyek ini bertujuan untuk menciptakan solusi keamanan tambahan yang efektif terhadap pencurian helm sepeda motor. Sistem ini menggunakan **fusi dua sensor** untuk meningkatkan akurasi deteksi ancaman dan dilengkapi dengan mekanisme kendali *single-click* (mengaktifkan) dan *double-click* (menonaktifkan) yang efisien menggunakan satu tombol.

### Mekanisme Alarm (Buzzer Activation)

Alarm akan diaktifkan jika salah satu dari dua kondisi berikut terpenuhi **ketika sistem dalam mode *Armed***:

1.  **Analisis Getaran Adaptif:** Sensor getaran mendeteksi guncangan secara terus-menerus selama **5 detik** (menghindari alarm palsu).
2.  **Deteksi Proximity:** Sensor Ultrasonik mendeteksi objek mendekat dalam radius **100 cm**.

### Mekanisme Kendali Push Button

| Aksi Tombol | Interval Waktu | Status Sistem | Deskripsi |
| :--- | :--- | :--- | :--- |
| **1 Kali Tekan (Single-Click)** | N/A | **ARMED (Aktif)** | Sistem mulai memonitor kedua sensor. |
| **2 Kali Tekan (Double-Click)** | Dalam rentang **300 ms** | **DISARMED (Nonaktif)** | Sistem menghentikan monitoring dan mematikan alarm (jika sedang berbunyi). |

---

## 🛠️ Alat dan Bahan (Hardware Components)

| No. | Komponen | Deskripsi |
| :--- | :--- | :--- |
| 1. | **Arduino Uno** | Mikrokontroler utama sebagai pusat pemrosesan logika. |
| 2. | **Vibration Sensor (SW-420)** | Sensor getaran dengan output digital. |
| 3. | **Sensor Ultrasonik (HC-SR04)** | Untuk pengukuran jarak objek (Proximity). |
| 4. | **Buzzer Aktif** | Output alarm suara. |
| 5. | **Push Button** | Input untuk mengendalikan status *Arm* / *Disarm*. |
| 6. | **LED Indikator** (Merah & Hijau) | Menunjukkan status sistem (misalnya: Hijau = Armed, Merah = Disarmed). *(Disarankan untuk visualisasi)* |
| 7. | **Laptop** | Digunakan untuk pemrograman dan *debugging* Arduino IDE. |
| 8. | **Kabel Input** | Kabel Jumper (Male-Female/Male-Male) dan Kabel USB. |

---

## 🔌 Diagram Pengkabelan (Wiring Diagram Concept)

| Komponen | Pin Arduino Uno | Keterangan |
| :--- | :--- | :--- |
| **Vibration Sensor** (Output Digital) | D2 | Input deteksi getaran. |
| **Ultrasonic HC-SR04 - Trig** | D9 | Pin pemicu sinyal Ultrasonik. |
| **Ultrasonic HC-SR04 - Echo** | D10 | Pin penerima sinyal Ultrasonik. |
| **Buzzer Aktif** | D11 | Output alarm (HIGH = Bunyi). |
| **Push Button** | D3 | Input kendali sistem (dengan *Pull-up* internal). |
| **LED Hijau (Armed)** | D5 | Indikator sistem aktif. |
| **LED Merah (Disarmed)** | D6 | Indikator sistem nonaktif. |

---

## 💻 Struktur Kode (Arduino Sketch)

Kode ini harus mencakup implementasi logika waktu (*millis()*) untuk mendeteksi getaran 5 detik berkelanjutan dan logika *debounce* serta waktu untuk membedakan *single-click* dan *double-click*.

*(Catatan: Bagian ini akan diisi dengan kode sumber lengkap. Karena kompleksitas logika Double-Click dan 5-detik getaran, disarankan menggunakan *library* tambahan untuk *Push Button* atau mengimplementasikan *state machine* yang cermat.)*

### Variabel Utama

```cpp
// Batasan Waktu & Jarak
const long GETARAN_THRESHOLD = 5000; // 5 detik
const int JARAK_MAX = 100; // 100 cm
const int DOUBLE_CLICK_TIME = 300; // 300 ms

// Pin Sensor
const int VIB_PIN = 2;
const int TRIG_PIN = 9;
const int ECHO_PIN = 10;
const int BUTTON_PIN = 3;
const int BUZZER_PIN = 11;
// Pin LED
const int LED_ARMED = 5;
const int LED_DISARMED = 6;

// Variabel Status
bool isArmed = false; // Status awal: Nonaktif/Disarmed
unsigned long startTimeVibration = 0; // Pencatat waktu getaran
int clickCount = 0; // Hitungan klik tombol
unsigned long lastClickTime = 0; // Waktu klik terakhir
