# Smart-Trash-Bin-IoT

> **Archived project notice:** This is an older repository from December 2023. The README, secret handling (`.env`, `ESP32_Code/secrets.h`, `.gitignore`), and server-side Telegram notification were updated later so the repository can be kept publicly without committed credentials. The original prototype firmware and web code otherwise remain as written, including the known issues listed below.

A prototype smart trash bin built with an ESP32 DevKit, an ESP32-CAM QR reader, and a PHP/MySQL web dashboard. Users identify themselves with a student ID (NIM) via keypad or QR code, drop a plastic or metal bottle into the bin, earn points, and redeem those points for drinks on the dashboard.

## Repository layout

- `ESP32_Code/ProjectCerbin.ino`: main ESP32 controller sketch (keypad, I2C LCD, ultrasonic sensor, inductive proximity sensor, servo, ESP-NOW receiver, HTTP calls)
- `ESP32_Code/SenderEspcam.ino`: AI-Thinker ESP32-CAM sketch that reads QR codes and sends the payload over ESP-NOW
- `ESP32_Code/secrets.h.example`: template for WiFi credentials, backend URLs, and ESP-NOW peer MAC addresses
- `Fritzing/Rangkaian.fzz`: Fritzing source file
- `Fritzing/Rangkaian.jpg`: breadboard wiring diagram
- `Fritzing/Rangkaian_schem.jpg`: schematic diagram
- `Website/env.php`: `.env` loader and server-side Telegram notification helper
- `Website/koneksi.php`: MySQL connection and shared queries for `trashbin` and `minuman`
- `Website/index.php`: auto-refreshing table of users and points (refreshes every 5 seconds)
- `Website/login.php`: NIM login form
- `Website/dashboard.php`: user QR code, point balance, and drink redemption page
- `Website/update_points.php`: deducts points on redemption and sends a Telegram notification
- `Website/skrip.php`: GET endpoint used by the ESP32 to check whether a NIM exists
- `Website/skrip2.php`: GET endpoint used by the ESP32 to add points (`1` for plastic, `2` for metal)
- `Website/qrcode.php`: standalone QR generation script (incomplete; see known issues)
- `Website/phpqrcode/`: vendored `phpqrcode` v1.1.4 library
- `Website/public/`: vendored Bootstrap v5.3.0-alpha3 assets and leftover starter files
- `.env.example`: template for database and Telegram settings

## How it works

1. The user enters a NIM on the 4x4 keypad (`#` submits, the `*` key position deletes a digit) or scans a QR code in front of the ESP32-CAM.
2. The ESP32-CAM forwards valid QR payloads to the main ESP32 over ESP-NOW.
3. The main ESP32 sends the NIM to `Website/skrip.php`. If the NIM exists in the `trashbin` table, the bin enters bottle-detection mode for 10 seconds (`batasWaktu = 10000`).
4. When the HC-SR04 measures a distance under 5 cm, the ESP32 reads the inductive proximity sensor:
   - `LOW` (metal bottle): rotates the servo to `180` degrees and calls `Website/skrip2.php` with `data=2` (+2 points).
   - `HIGH` (plastic bottle): rotates the servo to `0` degrees and calls `Website/skrip2.php` with `data=1` (+1 point).
   - The servo then returns to `90` degrees.
5. On the web side, users sign in at `Website/login.php` with their NIM, view their balance and QR code on `Website/dashboard.php`, and redeem drinks through `Website/update_points.php`, which triggers a Telegram bot notification from the server if `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` are set.

## Hardware and wiring

Components shown in the Fritzing files and sketches:

- ESP32 DevKit (labeled `MH-ET LIVE ESP32 DEVKIT` in the schematic)
- AI-Thinker ESP32-CAM (powered separately via a 4xAAA battery pack in the breadboard diagram)
- HC-SR04 ultrasonic sensor
- Inductive proximity sensor (`LJC18A3-H-Z/BX` in the schematic)
- Servo motor
- 4x4 matrix keypad (mislabeled `Keypad4x1` in the schematic text)
- I2C LCD (`0x27`; `ProjectCerbin.ino` sets `16x2`, while the schematic labels `I2C LCD2004`)

Pin assignments from `ESP32_Code/ProjectCerbin.ino` and `Fritzing/Rangkaian_schem.jpg`:

| Component | ESP32 GPIO |
| --- | --- |
| HC-SR04 TRIG | 5 |
| HC-SR04 ECHO | 18 |
| Inductive proximity sensor signal | 2 |
| Servo signal | 12 |
| Keypad rows | 25, 26, 27, 15 |
| Keypad columns | 13, 32, 33, 23 |
| I2C LCD SDA (schematic) | 21 |
| I2C LCD SCL (schematic) | 22 |

Breadboard diagram:

![Breadboard wiring diagram](Fritzing/Rangkaian.jpg)

Schematic diagram:

![Circuit schematic](Fritzing/Rangkaian_schem.jpg)

## Setup

### 1. Database

No `.sql` export was committed with the original 2023 project. Based on the queries in `Website/*.php`, the backend expects a MySQL/MariaDB database named `mahasiswa` with two tables:

```sql
CREATE DATABASE mahasiswa;
USE mahasiswa;

CREATE TABLE trashbin (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nama VARCHAR(100) NOT NULL,
  data VARCHAR(50) NOT NULL UNIQUE,
  points INT NOT NULL DEFAULT 0
);

CREATE TABLE minuman (
  id INT AUTO_INCREMENT PRIMARY KEY,
  minuman VARCHAR(100) NOT NULL,
  harga_poin INT NOT NULL
);
```

### 2. Web backend configuration

Copy `.env.example` to `.env` in the repository root (outside `Website/` so it stays out of the web root when serving `Website/`):

```powershell
Copy-Item .env.example .env
```

Fill in your values in `.env`:

- `DB_HOST`: database host and port (originally `localhost:3307`)
- `DB_USERNAME`: MySQL user
- `DB_PASSWORD`: MySQL password
- `DB_NAME`: database name (`mahasiswa`)
- `TELEGRAM_BOT_TOKEN`: bot token from `@BotFather` (leave blank to skip notifications)
- `TELEGRAM_CHAT_ID`: numeric chat ID receiving redemption messages
- `TELEGRAM_BOT_USERNAME`: optional bot username reference

Serve `Website/` with PHP (the `.env` loader was tested with PHP 8.2.4; cURL is used for Telegram requests when enabled, with a stream-context fallback).

### 3. ESP32 firmware configuration

Copy `ESP32_Code/secrets.h.example` to `ESP32_Code/secrets.h`:

```powershell
Copy-Item ESP32_Code\secrets.h.example ESP32_Code\secrets.h
```

Fill in `WIFI_SSID`, `WIFI_PASSWORD`, `SERVER_URL_CHECK_NIM`, `SERVER_URL_UPDATE_POINTS`, `ESPCAM_MAC_ADDRESS`, and `RECEIVER_MAC_ADDRESS`. You can read each board's MAC address from Serial output (`WiFi.macAddress()`) after flashing.

Arduino libraries referenced by the sketches:

- Main ESP32 (`ProjectCerbin.ino`): `WiFi`, `HTTPClient`, `Ultrasonic`, `ESP32Servo`, `esp_now`, `Keypad`, `LiquidCrystal_I2C`
- ESP32-CAM (`SenderEspcam.ino`): `Arduino`, `ESP32QRCodeReader`, `esp_now`, `WiFi`

Both `.env` and `ESP32_Code/secrets.h` are listed in `.gitignore`.

## Known issues

Because this is an archived 2023 prototype, several issues remain unfixed in the code:

- `ESP32_Code/ProjectCerbin.ino` is missing punctuation and operators throughout (`<`, `>`, `"`, `//`, `*`, `/`, `:`), so it will not compile without restoring the syntax first.
- `ESP32_Code/ProjectCerbin.ino` defines both `LED_BUILTIN` and `inductivePin` on GPIO `2`, and sends an empty `data=` GET request to `skrip.php` on every loop iteration inside `state2()`.
- All database queries in `Website/koneksi.php`, `Website/login.php`, `Website/skrip.php`, `Website/skrip2.php`, and `Website/update_points.php` concatenate input directly into SQL strings instead of using prepared statements. Do not expose this app directly to the public internet without fixing them.
- `Website/skrip.php` and `Website/skrip2.php` do not authenticate requests from the ESP32.
- `Website/update_points.php` reads `$_SESSION["nim"]` without checking whether a user is logged in, and the logout link in `Website/dashboard.php` (`login.php?logout=true`) is not handled by `Website/login.php`.
- `Website/koneksi.php` echoes `No data found.` on include when a query returns zero rows, which breaks JSON parsing in `Website/update_points.php`.
- `Website/dashboard.php` overwrites one shared `Website/qrcodes/qrcode.png` file for every logged-in user and loads item thumbnails from `source.unsplash.com` (deprecated).
- `Website/qrcode.php` stores generated PNG bytes in `$imageData` without sending headers or output.
- `Website/public/index.php` requires a missing `../app/init.php` file, and `Website/public/js/script.js` contains unused console logging.
- `Website/phpqrcode/-errors.txt` is already tracked in git from the original upload despite now being listed in `.gitignore`.

## License

No root `LICENSE` file is included in this repository. The vendored `phpqrcode` library carries its own license at `Website/phpqrcode/LICENSE`.
