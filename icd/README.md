# DEOS Arayüz Kontrol Dokümanları (ICD) Kılavuzu & İndeksi

Bu dizin, **DEOS (Dokuz Eylül Otonom Sistemler)** araç içi ve araç dışı dağıtık haberleşme ekosistemini tanımlayan resmi **Arayüz Kontrol Dokümanı (Interface Control Document - ICD)** şartnamesini içerir.

Protokolün tamamı **medya bağımsız çekirdek**, **platform servisleri**, **taşıma katmanları** ve **araç alan servisleri / düğümleri** olmak üzere **16 bağımsız modüler dokümana** ayrılmıştır.

> **Hızlı Referans Kartı (PDF Açmadan Geliştirme):** Tüm Node ID, Message Class, Service ID, Command ID, payload bayt düzeni ve birim ölçeklerinin tek sayfalık geliştirici özeti için [`docs/QUICK_REFERENCE.md`](../QUICK_REFERENCE.md) dokümanını kullanın.

---

## 1. Genel Metaveri & Versiyonlama

| Alan | Bilgi |
|---|---|
| **Protokol Wire Sürümü** | **v2.0** (`0x20`) |
| **Doküman Ailesi Sürümü** | **Sürüm 2.0** |
| **Doküman Sahibi & Yazar** | Emir Arkalı (`emirarkali07@gmail.com`) |
| **İlk Yayın Tarihi** | 28 Eylül 2026 |
| **Son Güncelleme** | 24 Aralık 2026 |
| **Durum** | Onaylandı / Aktif Normatif Şartname |

---

## 2. Modüler Doküman Kataloğu (16 ICD)

| Doküman Kodu | Dosya Adı | Kapsam ve Açıklama |
|---|---|---|
| **`DOC-ICD-CORE-001`** | [ICD_Core_Architecture.pdf](ICD_Core_Architecture.pdf) | Protokol v2.0 (`0x20`) çekirdeği, 6 sıfır-istisna mesaj sınıfı, 8 öncelik, sıkıştırılmış Node ID'ler, 2 katmanlı 11 servis, Desen A ve derleme-zamanı yanıt garantisi. |
| **`DOC-ICD-DATA-002`** | [ICD_Data_Types_Config.pdf](ICD_Data_Types_Config.pdf) | Sabit nokta kuralları, `DEOS_SERVICE_PARAMETERS` (`0x03` — `READ`/`WRITE`/`SAVE`/`RESTORE_DEFAULTS`), NVS kalıcılık ve `param_id` kayıt defteri. |
| **`DOC-ICD-NET-003`** | [ICD_Network_Management.pdf](ICD_Network_Management.pdf) | `DEOS_SERVICE_SYSTEM` (`0x00`): `STATE`, `MODE` (`MANUAL`/`AUTONOMOUS`/`SERVICE`/`TEST`), `NODE_INFO`, `HEARTBEAT`, `PING`, `SUBSCRIBE`/`UNSUBSCRIBE` + otomatik FNV-1a `ON_CHANGE`, `NET_STATS`. |
| **`DOC-ICD-DIAG-004`** | [ICD_Fault_Management.pdf](ICD_Fault_Management.pdf) | `DEOS_SERVICE_DIAGNOSTIC` (`0x01`): Global 16-bit `deos_dtc_id_t` (`0x0000`–`0x08FF`), birleşik `DEOS_CMD_DIAG_DTC` (`0x01`: 11 B `RESPONSE` @ 50 ms + 10 B otomatik `EVENT`), `CLEAR_DTCS` (`0x02`: 0 B tümü / 2 B tekil), eviction & spam koruması. |
| **`DOC-ICD-CAL-005`** | [ICD_Calibration.pdf](ICD_Calibration.pdf) | `DEOS_SERVICE_CALIBRATION` (`0x02`): Global `CALIBRATING` kuralı, 5 komut (`STATUS`, `START`, `ABORT`, `SAVE_RESULT`, `CLEAR_RESULT`), rutin defteri ve NVS depolama. |
| **`DOC-ICD-TRP-CANFD-006`** | [ICD_CANFD_Transport.pdf](ICD_CANFD_Transport.pdf) | CAN-FD (500 kbps / 2 Mbps BRS), 29-bit Extended ID yerleşimi, 4 B ortak başlık, DLC yuvarlama, acil TX kuyruğu ve donanım RX filtreleri. |
| **`DOC-ICD-TRP-ETH-007`** | [ICD_Ethernet_Transport.pdf](ICD_Ethernet_Transport.pdf) | Ethernet Connected-UDP (Port 5001, `192.168.1.10 <-> 192.168.1.20`), `1 B Length + 9+N Universal Frame`, `ROS_BRIDGE` (`0x03`) arayüzü. |
| **`DOC-ICD-TRP-LORA-008`** | [ICD_LoRa_Transport.pdf](ICD_LoRa_Transport.pdf) | LoRa UART/RF (`0xAA 0x55 + Flag + Length + 9+N Universal Frame + CRC16-CCITT`), ACK/Retry, AUX pini ve sıfır gecikmeli RX. |
| **`DOC-ICD-SRV-MOT-009`** | [ICD_Motion.pdf](ICD_Motion.pdf) | `DEOS_SERVICE_MOTION` (`0x04`, `SETPOINT`): Birleşik ham `CMD_VEL`, `LINEAR_VEL`, `ANGULAR_VEL`, `STEERING_ANGLE`, `BRAKE` yüksek frekanslı sürüş akışı. |
| **`DOC-ICD-NODE-TRAC-010`** | [ICD_Traction.pdf](ICD_Traction.pdf) | `DEOS_NODE_TRACTION` (`0x10`) / `DEOS_SERVICE_TRACTION` (`0x05`): 10 B işaretli tahrik telemetrisi (`STATUS`), `SET_TORQUE_LIMIT` ve parametreler. |
| **`DOC-ICD-NODE-STR-011`** | [ICD_Steering.pdf](ICD_Steering.pdf) | `DEOS_NODE_STEERING` (`0x11`) / `DEOS_SERVICE_STEERING` (`0x06`): 9 B direksiyon telemetrisi (`STATUS`), Hall/QDEC bayrakları ve parametreler. |
| **`DOC-ICD-NODE-BRK-012`** | [ICD_Brake.pdf](ICD_Brake.pdf) | `DEOS_NODE_BRAKE` (`0x12`) / `DEOS_SERVICE_BRAKE` (`0x07`): 9 B fren telemetrisi (`STATUS`), `SET_PARK` ve parametreler. |
| **`DOC-ICD-NODE-BMS-013`** | [ICD_BMS.pdf](ICD_BMS.pdf) | `BMS_MAIN` (`0x20`), `BMS_AUX` (`0x21`), `BMS_GATEWAY` (`0x22`) / `DEOS_SERVICE_BMS` (`0x08`): Toplu (batched) hücre voltajları/sıcaklıkları ve tek paket 5 B balans bitmask'i. |
| **`DOC-ICD-SRV-IMU-014`** | [ICD_IMU.pdf](ICD_IMU.pdf) | `DEOS_NODE_IMU` (`0x13`, `MAIN_STM32` üzerinde hosted) / `DEOS_SERVICE_IMU` (`0x09`): Bağımsız `ALL_DATA` (18 B), `ACCEL`, `GYRO`, `MAG` (6 B) eksen sorguları. |
| **`DOC-ICD-SRV-LGHT-015`** | [ICD_Lighting.pdf](ICD_Lighting.pdf) | `DEOS_SERVICE_LIGHTING` (`0x0A`, hedef `MAIN_STM32 = 0x01`): 6 B `STATUS` ve 2 B `SET_LIGHT` (`HAZARD = 0x05` dahil). |
| **`DOC-ICD-SRV-OTA-016`** | [ICD_OTA_Bootloader.pdf](ICD_OTA_Bootloader.pdf) | `DEOS_SERVICE_OTA` (`0x0B`, unicast-only): Zephyr MCUboot dual-bank OTA, 7 komut (`STATUS`/`BEGIN`/`DATA`/`FINISH`/`REBOOT`/`CONFIRM`/`ABORT`), CRC-16 + SHA-256 + ECDSA-P256 ve `0x0900`–`0x0905` DTC'leri. |

---

## 3. Dokümanları Derleme (PDF Üretimi)

Tüm 15 dokümanı ortak kurumsal şablon (`deos_icd_style.tex`) ile tek seferde derlemek ve geçici LaTeX dosyalarını temizlemek için:

```bash
cd docs/icd
./build_icd.sh
```
