# DEOS Protokolü - Hızlı Mühendislik Referans Kartı (Quick Reference)

Bu doküman; **Firmware (STM32)**, **Otonom Sürüş (ROS 2)**, **Yer Kontrol İstasyonu (Python)** ve **Sensör/BMS Entegrasyonu** geliştiren mühendislerin günlük çalışmada aynı dili konuşması, hızlıca değerleri teyit etmesi ve entegrasyon hatalarını önlemesi için hazırlanmış tek sayfalık pratik referans özetidir.

* **Protokol Wire Sürümü:** `v1.2` (`0x12`)
* **Doküman Seti:** `DOC-ICD-CORE-001` - `DOC-ICD-SRV-CAL-013`
* **Bayt Dizilimi (Endianness):** **TÜM VERİLER LITTLE-ENDIAN (LSB İLK).**

---

## 1. Düğüm Kimlikleri (Node ID Registry)

| Node ID | Sembol | Düğüm Türü | Çalıştığı Donanım / Hat | Barındırdığı Birincil Servisler |
|:---:|---|---|---|---|
| `0x00` | `DEOS_NODE_INVALID` | Tanımsız | - | Geçersiz / Hatalı Adres |
| `0x01` | `DEOS_NODE_TEXTUAL` | Rezerve | *(Kullanılmıyor — ICD'de rezerve)* | - |
| `0x02` | `DEOS_NODE_GROUND_CONTROL` | Sanal / Uzak | Yer İstasyonu PC (LoRa UART) | SYSTEM (`0x00`), Telemetri |
| `0x03` | `DEOS_NODE_MAIN_STM32` | Fiziksel Cihaz | STM32H563ZI (Araç Ana Beyni) | SYSTEM (`0x00`), CALIBRATION (`0x05`), DIAGNOSTIC (`0x06`), LIGHTING (`0x08`), Router |
| `0x04` | `DEOS_NODE_ROS_BRIDGE` | Sanal / Köprü | RPi / Jetson / PC (Ethernet UDP) | SYSTEM (`0x00`), Otonom Sürüş Telemetri & Komut |
| `0x10` | `DEOS_NODE_TRACTION` | Fiziksel ECU | STM32 Traction ECU (CAN-FD) | TRACTION (`0x01`), SYSTEM (`0x00`), DIAGNOSTIC (`0x06`) |
| `0x11` | `DEOS_NODE_STEERING` | Fiziksel ECU | STM32 Steering ECU (CAN-FD) | STEERING (`0x02`), SYSTEM (`0x00`), DIAGNOSTIC (`0x06`) |
| `0x12` | `DEOS_NODE_BRAKE` | Fiziksel ECU | STM32 Brake ECU (CAN-FD) | BRAKE (`0x03`), SYSTEM (`0x00`), DIAGNOSTIC (`0x06`) |
| `0x13` | `DEOS_NODE_IMU` | Sanal / Hosted | STM32 Main Node Üzerinde Lokal (GY-85 I2C) | SENSORS (`0x07`), CALIBRATION (`0x05`), SYSTEM (`0x00`) |
| `0x20` | `DEOS_NODE_BMS_MAIN` | Sanal / Hosted | BMS Gateway Üzerinde Lokal (20S / 72 V) | BMS (`0x04`), SYSTEM (`0x00`), DIAGNOSTIC (`0x06`) |
| `0x21` | `DEOS_NODE_BMS_AUX` | Sanal / Hosted | BMS Gateway Üzerinde Lokal (7S / 25.2 V) | BMS (`0x04`), SYSTEM (`0x00`), DIAGNOSTIC (`0x06`) |
| `0x30` | `DEOS_NODE_BMS_GATEWAY` | Fiziksel Cihaz | CAN Gateway Donanımı (CAN-FD + Daly CAN) | SYSTEM (`0x00`), DIAGNOSTIC (`0x06`), Classic CAN Köprüsü |
| `0xF0` | `DEOS_NODE_DIAG_TOOL` | Sanal / Test | User USB CDC ACM / CAN-FD Teşhis Aracı | SYSTEM (`0x00`), DIAGNOSTIC (`0x06`) |
| `0xFE`..`0xFF` | *(Rezerve)* | Devre Dışı | — | Full-unicast mimaride broadcast kapalıdır (`deos_send`/`deos_router` reddeder) |

---

## 2. Ortak Servis Kimlikleri (Service IDs)

| Service ID | Sembol | Fonksiyonel Alan |
|:---:|---|---|
| `0x00` | `DEOS_SERVICE_SYSTEM` | GET/SET_STATE, GET/SET_MODE, RESET_NODE, GET_NODE_INFO (Zorunlu), HEARTBEAT, PING/PONG, SUBSCRIBE/UNSUBSCRIBE |
| `0x01` | `DEOS_SERVICE_TRACTION` | Hız hedefi, vites, tork tavanı, motor devri, invertör durumu |
| `0x02` | `DEOS_SERVICE_STEERING` | Direksiyon açısı hedef/mevcut, kalibrasyon, motor akımı |
| `0x03` | `DEOS_SERVICE_BRAKE` | Fren basıncı, park freni, prefill, aktüatör pozisyonu |
| `0x04` | `DEOS_SERVICE_BMS` | Paket durumu, hücre voltajları, sıcaklıklar, balans durumu |
| `0x05` | `DEOS_SERVICE_CALIBRATION` | Kalibrasyon rutinleri (`START`/`ABORT`/`GET_STATUS`/`SAVE`/`CLEAR`) |
| `0x06` | `DEOS_SERVICE_DIAGNOSTIC` | `GET_HEALTH (0x01)`, `GET_FAULTS (0x02)`, `CLEAR_FAULTS (0x03)`, `GET_NET_STATS (0x04)`, `FAULT_EVENT (0x05)` |
| `0x07` | `DEOS_SERVICE_SENSORS` | IMU 9-eksen ivme/jiro/manyetometre (`IMU_DATA = 0x01`) |
| `0x08` | `DEOS_SERVICE_LIGHTING` | Farlar, sinyaller, fren lambası (Hedef: `DEOS_NODE_MAIN_STM32`) |

---

## 3. Taşıma Ortamları, Portlar ve Parametreler (`deos_transport_t`)

```
[ROS 2 Otonom / RPi]        [Yer İstasyonu / GUI]        [Teşhis / Web Serial]
     │ Connected-UDP 5001          │ LoRa (115200 Baud)         │ User USB CDC ACM
     ▼ (0x02)                      ▼ (0x03)                     ▼ (0x04 + Traffic Mirror)
┌─────────────────────────────────────────────────────────────────────────────┐
│                          DEOS_NODE_MAIN_STM32 (0x03)                        │
│                           Merkezi Ağ Yönlendirici                           │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ CAN-FD 500k / 2M BRS (0x01)
        ┌──────────────────────┬───────┴────────┬──────────────────────┐
        ▼                      ▼                ▼                      ▼
 [Traction 0x10]        [Steering 0x11]   [Brake 0x12]        [BMS Gateway 0x30]
                                                               (BMS_MAIN 0x20, AUX 0x21)
```

| ID | Ortam | Protokol / Fiziksel | Port / Parametre | Çerçeveleme (Framing) Kuralı |
|:---:|---|---|---|---|
| `0x01` | **Araç İçi Omurga (`CAN_FD`)** | CAN-FD Fiziksel Katman | 500 kbps Nominal / 2 Mbps Data (BRS) | 29-bit Extended CAN ID + 4B Common Header + N Byte Payload |
| `0x02` | **ROS 2 Köprüsü (`ETH_ROS_BRIDGE`)** | Ethernet Connected-UDP (`CONFIG_NET_TCP=n`) | `192.168.1.10:5001 <-> 192.168.1.20:5001` | `[1B Length] [9+N Universal Frame]` *(SO_SNDTIMEO=50 ms)* |
| `0x03` | **Yer Kontrolü (`UART_LORA`)** | LoRa / UART Seri Port | 115200 Baud, Kanal 23, 2.4 kbps | `[0xAA 0x55] [Flag] [Len] [9+N Universal Frame] [CRC16_LE]` |
| `0x04` | **Teşhis & Aynalama (`USB_CDC`)** | User USB CDC ACM (PA11/PA12) | 115200 / USB Full-Speed (Mirror Tap) | `[0xAA 0x55] [Flag] [Len] [9+N Universal Frame] [CRC16_LE]` |

---

## 4. Standart DEOS Paket Anatomisi

### 9 Baytlık Evrensel Başlık (Universal Frame Header)
Tüm medya katmanlarında (`UDP`, `USB_CDC`, `LoRa`) taşınan standart çekirdek başlıktır (`deos_frame.h`):

```
 Byte 0      Byte 1      Byte 2      Byte 3      Byte 4      Byte 5      Byte 6      Byte 7      Byte 8
┌───────────┬───────────┬───────────┬───────────┬───────────┬───────────┬───────────┬───────────┬───────────┐
│ Dest Node │ Src Node  │ Priority  │ Version   │ Class     │ Service   │ Command   │ Sequence  │ Length N  │
│ (1 Byte)  │ (1 Byte)  │ (1 Byte)  │ (0x12)    │ (1 Byte)  │ (1 Byte)  │ (1 Byte)  │ (0-255)   │ (0-60)    │
└───────────┴───────────┴───────────┴───────────┴───────────┴───────────┴───────────┴───────────┴───────────┘
```

* **Öncelik Seviyeleri (Priority):**
  * `0x00`: `EMERGENCY` | `0x01`: `CRITICAL_CONTROL` | `0x02`: `CONTROL` | `0x03`: `STATUS` | `0x04`: `CONFIG` | `0x05`: `NETWORK` | `0x06`: `LOW` | `0x07`: `BACKGROUND`
* **Mesaj Sınıfları (Class):**
  * `0x0`: `SAFETY` | `0x1`: `COMMAND` | `0x2`: `STATUS` | `0x3`: `EVENT` | `0x4`: `REQUEST` | `0x5`: `RESPONSE` | `0x6`: `CONFIG` | `0x7`: `NETWORK`

---

## 5. Mühendislik Birimleri ve Standart Ölçekleme (Units & Scaling)

Takımlar arasında birim karmaşasını (örn: radyan mı derece mi, m/s mi km/h mı) önlemek için **tüm sistemde uygulanan kesin kurallar**:

| Sinyal Adı | Veri Tipi | Birim | Çarpan / Ölçek | Örnek Ham Değer | Gerçek Fiziksel Değer |
|---|---|:---:|:---:|:---:|:---:|
| **Hedef / Mevcut Hız** | `uint16_t` | m/s | `0.01` ($10^{-2}$) | `500` | $5.00\text{ m/s}$ ($18\text{ km/h}$) |
| **Hedef / Mevcut İvme** | `int16_t` | m/s² | `0.01` ($10^{-2}$) | `150` | $1.50\text{ m/s}^2$ |
| **Direksiyon Açısı** | `int16_t` | Derece (°) | `0.01` ($10^{-2}$) | `+1500` / `-1500` | $+15.00^\circ$ / $-15.00^\circ$ |
| **Tork / Gaz Talebi** | `uint16_t` | % | `0.01` ($10^{-2}$) | `10000` | $100.00\%$ |
| **Fren Talebi** | `uint16_t` | % | `0.01` ($10^{-2}$) | `5000` | $50.00\%$ |
| **Batarya Paketi Voltajı** | `uint16_t` | Volt (V) | `0.01` ($10^{-2}$) | `7200` | $72.00\text{ V}$ |
| **Hücre Voltajı** | `uint16_t` | mV | `1.0` | `3650` | $3.650\text{ V}$ |
| **Batarya Akımı** | `int16_t` | Amper (A) | `0.1` ($10^{-1}$) | `+350` / `-120` | $+35.0\text{ A}$ / $-12.0\text{ A}$ |
| **BMS Sıcaklığı** | `int16_t` | °C | `0.1` ($10^{-1}$) | `385` | $38.5^\circ\text{C}$ |
| **IMU İvme ($X, Y, Z$)** | `int16_t` | m/s² | `0.01` ($10^{-2}$) | `981` | $9.81\text{ m/s}^2$ |
| **IMU Açısal Hız ($X, Y, Z$)** | `int16_t` | °/s | `0.01` ($10^{-2}$) | `250` | $2.50^\circ\text{/s}$ |

---

## 6. Kritik Sistem & Mimari Kuralları (Golden Rules)

1. **Saf Unicast (Full-Unicast) & Split Horizon Koruması:**
   * DEOS protokolü saf unicast (`src -> dst`) çalışır; `0x00` ve `0xFE..0xFF` rezerve hedef adresleri `deos_send()` ve `deos_router` tarafından doğrudan reddedilir.
   * STM32 Router, bir arayüzden (örn. LoRa) aldığı paketi **asla aynı arayüze geri basmaz** (`DEOS_FAULT_ROUTER_LOOPBACK_DETECTED`).
   * *Test Tuzağı:* Yer İstasyonundan (`0x02`) ağ testi yaparken hedef adrese `0x02` yazmayın; test için `DEOS_NODE_MAIN_STM32` (`0x03`) hedefine PING atın.
2. **Unicast Durum, Doğrudan Acil Yayılım & `FAULT_EVENT`:**
   * **Açılış Heartbeat:** Uç düğümler açılış `STANDBY` heartbeat'ini doğrudan `DEOS_NODE_MAIN_STM32` (`0x03`) hedefine unicast gönderir.
   * **E-STOP / Sistem Geneli `SET_STATE`:** Operatör veya `MAIN_STM32` kaynaklı geçişlerde `MAIN_STM32`, `vehicle/topology.h` içindeki tüm `DEOS_VEHICLE_ALL_ACTIVE_NODES` hedeflerine tekil unicast `SET_STATE` dağıtır. Herhangi bir uç ECU `CRITICAL` arıza üretirse doğrudan tüm `DEOS_VEHICLE_ALL_ACTIVE_NODES` düğümlerine (`GROUND_CONTROL` ve `ROS_BRIDGE` dahil) `DEOS_PRIO_EMERGENCY` unicast `SET_STATE(FAULT)` basar; `MAIN_STM32` ise CAN-FD'ye tekrar basmadan `REMOTE_ECU_FAULT_ESCALATION` kaydedip CAN dışındaki hatlara (`ROS_BRIDGE`, `GROUND_CONTROL`) bir kez daha bildirir.
   * **Otomatik `FAULT_EVENT (0x05)`:** Herhangi bir düğümde `ERROR` veya `CRITICAL` arıza ilk kez açıldığında (`edge-triggered`), `DEOS_CLASS_EVENT` sınıfıyla tek 10 B paket (`END_OF_LIST` yok) `DEOS_VEHICLE_FAULT_EVENT_TARGETS` hedeflerine (`GROUND_CONTROL`) itilir.
3. **Zorunlu `GET_NODE_INFO` & `GET_NET_STATS`:**
   * Her birincil, hosted ve harici düğüm unicast `GET_NODE_INFO (0x06)` yanıtlamak zorundadır.
   * Tüm `deos_core` düğümleri `DIAGNOSTIC / GET_NET_STATS (0x04)` ile kayıtlı hatlarının RX/TX/drop/CRC sayaçlarını 30 B Little-Endian yanıtla verir (kayıtlı olmayan hatlar için fault üretmeden `DEOS_RESULT_UNSUPPORTED` döner).
4. **Aydınlatma (Lighting) Servis Rolü:**
   * Araçta bağımsız bir "Lighting ECU" yoktur; `DEOS_SERVICE_LIGHTING (0x08)` komutları `DEOS_NODE_MAIN_STM32 (0x03)` hedefine gönderilir.
5. **Dinamik Hat Boyutu (Airtime Tasarrufu):**
   * Hat üzerinde asla boş baytlar basılmaz; daima **`9 + payload_len`** baytlık Universal Frame aktarılır.
