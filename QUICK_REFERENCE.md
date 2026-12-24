# DEOS Protocol v2.0 (`0x20`) — Geliştirici Hızlı Referans Kılavuzu (Quick Reference)

> **Amaç:** Bu doküman, PDF ICD'leri tek tek açmadan herhangi bir gömülü, ROS 2 veya Yer İstasyonu geliştiricisinin **DEOS Protokol v2.0 (`0x20`)** altındaki tüm Düğüm ID'lerini, Mesaj Sınıflarını, Servis/Komut haritasını, bayt-seviyesi payload düzenlerini, birim ölçeklerini, derleme-zamanı API kurallarını ve abonelik mekanizmasını tek sayfadan okuyup doğrudan kod yazabilmesi için hazırlanmıştır.
>
> **Tek Doğruluk Kaynağı (SSOT):** `lib/deos_protocol/include/deos/deos_icd.h` & `deos_types.h`
> **Detaylı Normatif PDF Şartnameleri:** [`docs/icd/README.md`](icd/README.md) (15 modüler ICD dokümanı)

---

## 1. Temel Protokol Kuralları (v2.0 Özet)

| Özellik | Değer / Kural |
|---|---|
| **Protokol Sürümü (`version`)** | `0x20` (v2.0 — v1.2 `0x12` ile geriye dönük uyumsuz temiz şema) |
| **Bayt Sırası (Endianness)** | Tüm çok baytlı tamsayı ve float alanlar **Little-Endian (LE)** |
| **Maksimum Payload** | `60 Byte` (CAN-FD 64 B − 4 B ortak başlık; Evrensel Çerçeve 9 + N ≤ 69 B) |
| **Desen A (Tek Komut ID)** | Aynı komut kodu gelen `Message Class`'a göre anlam kazanır; `GET_` ön eki ve ayrı `PONG` komutu yoktur |
| **Yanıt Zorunluluğu** | `REQUEST` ve unicast `COMMAND` **her zaman** `RESPONSE` döner (Byte 0 = `deos_result_t`). `SETPOINT`, `EVENT`, `STATUS`, `RESPONSE` **asla** yanıt dönmez |
| **Derleme-Zamanı Koruma** | Uygulamalar `deos_register_telemetry_handler()` / `deos_register_command_handler()` kullanır; `REQUEST`/unicast `COMMAND` yanıtları çekirdek (`deos_core`) tarafından otomatik gönderilir |
| **Otomatik `ON_CHANGE`** | `SUBSCRIBE(period_ms = 0xFFFF)`: Çekirdek her 50 ms'de telemetri üreticisini çağırıp FNV-1a 32-bit hash karşılaştırır; veri değiştiğinde otomatik `STATUS` basar (uygulama ekstra kod yazmaz) |
| **Ağ Taşıyıcıları** | CAN-FD (`0x01`, 500k/2M BRS), USB CDC (`0x02`), Ethernet Connected-UDP (`0x03`, `192.168.1.10:5001 <-> 192.168.1.20:5001`), LoRa UART (`0x04`, `0xAA 0x55` + CRC16) |

---

## 2. Çerçeve Anatomisi

### 2.1. 29-Bit CAN-FD Extended Identifier
```text
Bit  28..26  | 25..22        | 21..16     | 15..8       | 7..0
     Priority| Message Class | Service ID | Destination | Source
     (3 bit) | (4 bit: 0..5) | (6b: 0..A) | (8 bit)     | (8 bit)
```
CAN-FD Veri Alanı: `[0: Version=0x20] [1: Seq] [2: Cmd] [3: Len (0..60)] [4..3+Len: Payload]` (DLC 0..8, 12, 16, 20, 24, 32, 48, 64 B yuvarlanır, fazlası `0x00`).

### 2.2. Evrensel Çerçeve (9 + N Byte — Ethernet UDP & LoRa)
```text
[0: dst] [1: src] [2: prio] [3: ver=0x20] [4: class] [5: svc] [6: cmd] [7: seq] [8: len] [9..8+len: payload]
```
* **Ethernet UDP (Port 5001):** `[1 B FrameLen (9+N)] + [Universal Frame (9+N B)]`
* **LoRa UART (115200 baud):** `[0xAA] [0x55] [Flag] [Len (9+N)] [Universal Frame (9+N B)] [CRC16-CCITT LE (2 B)]`

---

## 3. Sabit Kayıt Defterleri (Registries)

### 3.1. Mesaj Sınıfları (`deos_message_class_t` — 6 Sıfır-İstisna Sınıf)
| ID | Sembol | Yön / Kullanım | Yanıt (`RESPONSE`) |
|---|---|---|---|
| `0x0` | `DEOS_CLASS_SETPOINT` | 20–50 Hz sürekli sürüş/hareket referansları | **ASLA** |
| `0x1` | `DEOS_CLASS_COMMAND` | Ayrık durum/aksiyon/parametre yazma komutları | **Unicast: ZORUNLU** / Broadcast: Sessiz |
| `0x2` | `DEOS_CLASS_EVENT` | İstenmeksizin itilen asenkron olay/arıza bildirimi | **ASLA** |
| `0x3` | `DEOS_CLASS_STATUS` | Periyodik veya `ON_CHANGE` ham telemetri yayını (`result_code` yok) | **ASLA** |
| `0x4` | `DEOS_CLASS_REQUEST` | Sorgu / okuma / abonelik isteği | **Unicast: ZORUNLU** / Broadcast: Yoksay |
| `0x5` | `DEOS_CLASS_RESPONSE` | `REQUEST` veya unicast `COMMAND` cevabı (`Byte 0 = deos_result_t`) | **ASLA** |

### 3.2. Öncelikler (`deos_priority_t`)
`0`: `EMERGENCY` · `1`: `CRITICAL_CONTROL` · `2`: `CONTROL` · `3`: `STATUS` · `4`: `SERVICE` · `5`: `NETWORK` · `6`: `LOW` · `7`: `BACKGROUND`

### 3.3. Düğüm Adresleri (`deos_node_id_t` — Sıkıştırılmış v2.0)
| ID | Sembol | Rol / Barındırma |
|---|---|---|
| `0x00` | `DEOS_NODE_INVALID` | Geçersiz adres |
| `0x01` | `DEOS_NODE_MAIN_STM32` | Ana Araç Kontrolcüsü (VCU, Router, State Authority, Lighting) |
| `0x02` | `DEOS_NODE_GROUND_CONTROL` | Yer Kontrol İstasyonu (LoRa UART) |
| `0x03` | `DEOS_NODE_ROS_BRIDGE` | Otonom Sürüş Köprüsü (Ethernet Connected-UDP Port 5001) |
| `0x10` | `DEOS_NODE_TRACTION` | Tahrik / İnvertör ECU |
| `0x11` | `DEOS_NODE_STEERING` | Direksiyon ECU |
| `0x12` | `DEOS_NODE_BRAKE` | Fren ECU |
| `0x13` | `DEOS_NODE_IMU` | 9-DOF IMU (GY-85 — `MAIN_STM32` üzerinde hosted sanal düğüm) |
| `0x20` | `DEOS_NODE_BMS_MAIN` | Ana Batarya (20S — `BMS_GATEWAY` üzerinde hosted) |
| `0x21` | `DEOS_NODE_BMS_AUX` | Yardımcı 24V Batarya (7S — `BMS_GATEWAY` üzerinde hosted) |
| `0x22` | `DEOS_NODE_BMS_GATEWAY` | Classic CAN ↔ CAN-FD BMS Ağ Geçidi |
| `0xF0` | `DEOS_NODE_DIAG_TOOL` | Teşhis / Servis Aracı (User USB CDC ACM) |
| `0xFE` | `DEOS_NODE_CAN_BROADCAST` | Sadece CAN-FD Hattı Yayını (`MOTION/CMD_VEL`, `HEARTBEAT`) |
| `0xFF` | `DEOS_NODE_GLOBAL_BROADCAST` | Tüm Taşıyıcılara Genel Yayın (E-STOP, Global `STATE`) |

### 3.4. Durumlar (`deos_state_t`), Modlar (`deos_mode_t`) ve Sonuç Kodları (`deos_result_t`)
* **State:** `0x00 INIT` · `0x01 STANDBY` · `0x02 READY` · `0x03 ACTIVE` · `0x04 CALIBRATING` · `0x05 SAFE` · `0x06 FAULT` · `0xFF UNKNOWN`
* **Mode:** `0x00 MANUAL` (açılış varsayılanı) · `0x01 AUTONOMOUS` · `0x02 SERVICE` · `0x03 TEST` · `0xFF UNKNOWN`
* **Result:** `0x00 SUCCESS` · `0x01 UNSUPPORTED` · `0x02 INVALID_PARAMETER` · `0x03 OUT_OF_RANGE` · `0x04 NOT_ALLOWED` · `0x05 BUSY` · `0x06 NOT_READY` · `0x07 INTERNAL_ERROR`

---

## 4. Servis ve Komut Hızlı Kataloğu (`0x00` – `0x0A`)

### `0x00` — `DEOS_SERVICE_SYSTEM` (Platform)
| Cmd | Sembol | Sınıf | Payload (Gelen → Dönen / Yayın) |
|---|---|---|---|
| `0x01` | `DEOS_CMD_SYSTEM_STATE` | `REQUEST` / `COMMAND` / `STATUS` | `REQ`: 0 B → `RESP`: `[res, u8 state]` · `CMD`: `[u8 target_state]` → `RESP`: `[res, u8 actual_state]` |
| `0x02` | `DEOS_CMD_SYSTEM_MODE` | `REQUEST` / `COMMAND` / `STATUS` | `REQ`: 0 B → `RESP`: `[res, u8 mode]` · `CMD`: `[u8 target_mode]` → `RESP`: `[res, u8 actual_mode]` |
| `0x03` | `DEOS_CMD_SYSTEM_NODE_INFO` | `REQUEST` | `REQ`: 0 B → `RESP`: `[res, 20 B]` (`u8 node_id, ver, fw_maj, fw_min, fw_patch, hw_rev, u16 rsv, u32 uptime_ms, u32 cap_flags, u32 boot_reason`) |
| `0x04` | `DEOS_CMD_SYSTEM_HEARTBEAT` | `STATUS` / `REQUEST` | `STATUS`: 1 B `[u8 current_state]` (1 Hz veya abonelik ile) |
| `0x05` | `DEOS_CMD_SYSTEM_PING` | `REQUEST` | `REQ`: 4 B `[u32 ping_id]` → `RESP`: 5 B `[res, u32 ping_id]` |
| `0x06` | `DEOS_CMD_SYSTEM_SUBSCRIBE` | `REQUEST` | `REQ`: 6 B `[u8 svc, u8 cmd, u16 period_ms (0xFFFF=ON_CHANGE), u16 timeout_ms]` → `RESP`: 5 B `[res, u8 svc, u8 cmd, u16 granted_period_ms]` |
| `0x07` | `DEOS_CMD_SYSTEM_UNSUBSCRIBE` | `REQUEST` | `REQ`: 2 B `[u8 svc, u8 cmd]` → `RESP`: 1 B `[res]` |

### `0x01` — `DEOS_SERVICE_DIAGNOSTIC` (Platform — Birleşik DTC)
| Cmd | Sembol | Sınıf | Payload |
|---|---|---|---|
| `0x01` | `DEOS_CMD_DIAG_DTC` | `REQUEST` | `REQ`: 0 B → **11 B `RESPONSE` akışı** (50 ms aralıklı + `dtc_id=0x0000` EOF): `[u8 res=0x00, u16 dtc_id, u8 sev, u8 state, u16 count, u32 last_ms]` (meşgulken 1 B `[0x05]`) |
| `0x01` | `DEOS_CMD_DIAG_DTC` | `EVENT` | **10 B ham** (EOF & `result_code` yok): yeni DTC, durum geçişi (`INACTIVE↔ACTIVE↔LATCHED`) veya severity yükselmesinde `DEOS_VEHICLE_DTC_EVENT_TARGETS` hedeflerine otomatik unicast push |
| `0x02` | `DEOS_CMD_DIAG_CLEAR_DTCS` | `COMMAND` | `CMD`: 0 B (tümü) veya 2 B `[u16 dtc_id LE]` (tekil) → `RESP`: `[res]` |
| `0x03` | `DEOS_CMD_DIAG_NET_STATS` | `REQUEST` | `REQ`: 0 B (`0xFF`=tümü) veya 1 B `[u8 trp_id]` → `RESP`: `[res, 30 B]` (`u8 trp_id, u8 link_up, u32 tx_ok, tx_drop, rx_ok, rx_drop, crc_err, bus_err, u32 uptime_ms`) |

> **Global DTC ID Blokları (`deos_dtc_id_t`):** `0x0001..00BF` Core/Transport/Supervisor · `0x0100+` Traction · `0x0200+` Steering · `0x0300+` Brake · `0x0400+` BMS · `0x0500+` BMS Gateway · `0x0600+` IMU · `0x0700+` Lighting · `0x0800+` Calibration. Severity: `INFO=1, WARNING=2, ERROR=3, CRITICAL=4`. State: `INACTIVE=0, ACTIVE=1, LATCHED=2`.

### `0x02` — `DEOS_SERVICE_CALIBRATION` (Platform)
| Cmd | Sembol | Sınıf | Payload |
|---|---|---|---|
| `0x01` | `DEOS_CMD_CAL_STATUS` | `REQUEST` / `STATUS` | 8 B: `[u8 cal_state, u8 routine_id, u8 progress_pct, u8 step_id, u16 last_dtc_id, u16 valid_mask]` |
| `0x02` | `DEOS_CMD_CAL_START` | `COMMAND` | 8 B: `[u8 routine_id, u8 flags (b0:AUTO_SAVE, b1:DRY_RUN), u16 timeout_s, i32 arg0]` → `RESP [res]` |
| `0x03` | `DEOS_CMD_CAL_ABORT` | `COMMAND` | 0 B → `RESP [res]` |
| `0x04` | `DEOS_CMD_CAL_SAVE_RESULT` | `COMMAND` | 1 B `[u8 routine_id]` → `RESP [res]` |
| `0x05` | `DEOS_CMD_CAL_CLEAR_RESULT` | `COMMAND` | 1 B `[u8 routine_id (0x00=all)]` → `RESP [res]` |

*Rutin ID'leri:* `0x00 ALL_AUTO` · `0x10 THROTTLE_ZERO` · `0x11 WHEEL_CIRCUM` · `0x20 STEERING_ZERO_CENTER` · `0x21 STEERING_ENDSTOPS` · `0x30 BRAKE_TARE` · `0x31 BRAKE_KISS_POINT` · `0x32 BRAKE_FULL` · `0x40 IMU_STATIC_BIAS` · `0x41 IMU_MAG_HARD_IRON`.

### `0x03` — `DEOS_SERVICE_PARAMETERS` (Platform — Uzaktan Ayar Servisi)
| Cmd | Sembol | Sınıf | Payload |
|---|---|---|---|
| `0x01` | `DEOS_CMD_PARAM_READ` | `REQUEST` | `REQ`: 2 B `[u16 param_id]` → `RESP`: `[res, u16 param_id, value (1..8 B LE)]` |
| `0x02` | `DEOS_CMD_PARAM_WRITE` | `COMMAND` | `CMD`: `[u16 param_id, value (1..8 B LE)]` → `RESP [res]` (RAM'e yazar) |
| `0x03` | `DEOS_CMD_PARAM_SAVE` | `COMMAND` | `CMD`: 0 B → `RESP [res]` (RAM → Flash/NVS kalıcı kayıt) |
| `0x04` | `DEOS_CMD_PARAM_RESTORE_DEFAULTS` | `COMMAND` | `CMD`: 0 B → `RESP [res]` (NVS sil + fabrika varsayılanları) |

### `0x04` — `DEOS_SERVICE_MOTION` (Sürüş Referans Akışı — `DEOS_CLASS_SETPOINT`, Yanıtsız)
| Cmd | Sembol | Boyut | Bayt Düzeni & Birimler (Little-Endian) |
|---|---|---|---|
| `0x01` | `DEOS_CMD_MOTION_CMD_VEL` | 4 B | `i16 linear_x` (`0.001 m/s`, +ileri), `i16 angular_z` (`0.001 rad/s`, +sol) |
| `0x02` | `DEOS_CMD_MOTION_LINEAR_VEL` | 4 B | `i16 linear_x` (`0.001 m/s`), `i16 target_accel` (`0.01 m/s²`) |
| `0x03` | `DEOS_CMD_MOTION_ANGULAR_VEL` | 2 B | `i16 angular_z` (`0.001 rad/s`, +sol) |
| `0x04` | `DEOS_CMD_MOTION_STEERING_ANGLE` | 4 B | `i16 target_angle` (`0.01 deg`, +sol), `u16 target_angular_velocity` (`0.01 deg/s`) |
| `0x05` | `DEOS_CMD_MOTION_BRAKE` | 4 B | `u16 target_brake_demand` (`0.01 %`, 0..10000), `i16 target_deceleration` (`0.01 m/s²`) |

### `0x05` — `DEOS_SERVICE_TRACTION` (Hedef: `0x10`)
| Cmd | Sembol | Sınıf | Payload |
|---|---|---|---|
| `0x01` | `DEOS_CMD_TRACTION_STATUS` | `REQUEST`/`STATUS` | 10 B: `i16 current_speed` (`0.001 m/s`), `i16 motor_current` (`0.1 A`, +sürüş/-regen), `i16 inverter_temp` (`0.1 °C`), `i16 motor_temp` (`0.1 °C`), `u8 flags` (`b0:SLIP, b1:REGEN, b2:TORQUE_LIM`), `u8 torque_limit_pct` (`0..100%`) |
| `0x02` | `DEOS_CMD_TRACTION_SET_TORQUE_LIMIT` | `COMMAND` | 2 B: `u16 torque_limit` (`0.01 %`, 0..10000) → `RESP [res]` |

### `0x06` — `DEOS_SERVICE_STEERING` (Hedef: `0x11`)
| Cmd | Sembol | Sınıf | Payload |
|---|---|---|---|
| `0x01` | `DEOS_CMD_STEERING_STATUS` | `REQUEST`/`STATUS` | 9 B: `i16 current_angle` (`0.01 deg`, +sol), `i16 motor_current` (`0.1 A`), `i16 motor_temp` (`0.1 °C`), `i16 chassis_yaw_rate` (`0.01 deg/s`), `u8 flags` (`b0:TRACKING, b1:HOMED, b2:HALL_ACTIVE, b3:CONFIGURED`) |

### `0x07` — `DEOS_SERVICE_BRAKE` (Hedef: `0x12`)
| Cmd | Sembol | Sınıf | Payload |
|---|---|---|---|
| `0x01` | `DEOS_CMD_BRAKE_STATUS` | `REQUEST`/`STATUS` | 9 B: `u16 current_position` (`0.01 mm`), `u16 actuator_force` (`1 N`), `i16 motor_current` (`0.1 A`), `i16 chassis_longitudinal_accel` (`0.01 m/s²`), `u8 flags` (`b0:ACTIVE, b1:PARK_ENGAGED`) |
| `0x02` | `DEOS_CMD_BRAKE_SET_PARK` | `COMMAND` | 1 B: `u8 target_park_brake` (`0: Release, 1: Engage`) → `RESP [res]` |

### `0x08` — `DEOS_SERVICE_BMS` (Hedef: `0x20` Main / `0x21` Aux — Batched CAN-FD)
| Cmd | Sembol | Sınıf | Payload |
|---|---|---|---|
| `0x01` | `DEOS_CMD_BMS_STATUS` | `REQUEST`/`STATUS` | 16 B: `u16 pack_v` (`0.01 V`), `i16 pack_i` (`0.1 A`), `u16 soc` (`0.01%`), `i16 temp` (`0.1 °C`), `u16 min_cell_mv`, `u16 max_cell_mv`, `u16 nom_v` (`0.01 V`), `u8 cell_cnt`, `u8 temp_cnt` |
| `0x02` | `DEOS_CMD_BMS_CELL_VOLTAGES` | `REQUEST`/`STATUS` | `2 + 2K` B ($K \le 28$): `[u8 start_idx (1-based), u8 count, u16 mV[K]]` |
| `0x03` | `DEOS_CMD_BMS_TEMPERATURES` | `REQUEST`/`STATUS` | `2 + 2K` B ($K \le 28$): `[u8 start_idx (1-based), u8 count, i16 dC[K] (0.1 °C)]` |
| `0x04` | `DEOS_CMD_BMS_BALANCING` | `REQUEST`/`STATUS` | 5 B: `[u8 cell_count, u32 balancing_mask]` (`bit i` = `(i+1).` hücre aktif) |

### `0x09` — `DEOS_SERVICE_IMU` (Hedef: `0x13` — Hosted on `MAIN_STM32`)
| Cmd | Sembol | Sınıf | Payload |
|---|---|---|---|
| `0x01` | `DEOS_CMD_IMU_ALL_DATA` | `REQUEST`/`STATUS` | 18 B: `i16 accel[3]` (`0.01 m/s²`), `i16 gyro[3]` (`0.01 deg/s`), `i16 mag[3]` (`0.1 µT`) |
| `0x02` | `DEOS_CMD_IMU_ACCEL` | `REQUEST`/`STATUS` | 6 B: `i16 x, y, z` (`0.01 m/s²`) |
| `0x03` | `DEOS_CMD_IMU_GYRO` | `REQUEST`/`STATUS` | 6 B: `i16 x, y, z` (`0.01 deg/s`) |
| `0x04` | `DEOS_CMD_IMU_MAG` | `REQUEST`/`STATUS` | 6 B: `i16 x, y, z` (`0.1 µT`) |

### `0x0A` — `DEOS_SERVICE_LIGHTING` (Hedef: `0x01` `MAIN_STM32`)
| Cmd | Sembol | Sınıf | Payload |
|---|---|---|---|
| `0x01` | `DEOS_CMD_LIGHTING_STATUS` | `REQUEST`/`STATUS` | 6 B: `[u8 headlight, brake, turn_l, turn_r, hazard, fault_flags]` (`0:OFF, 1:ON, 2:BLINK, 3:FAULT`) |
| `0x02` | `DEOS_CMD_LIGHTING_SET_LIGHT` | `COMMAND` | `CMD`: 2 B `[u8 light_id (01:HEAD, 02:BRAKE, 03:LEFT, 04:RIGHT, 05:HAZARD, FF:ALL), u8 state (0/1)]` → `RESP`: `[res, 6 B status]` |

### `0x0B` — `DEOS_SERVICE_OTA` (Unicast-Only, Fiziksel MCU, Oturum Timeout'u Yok)
| Cmd | Sembol | Sınıf | Payload |
|---|---|---|---|
| `0x01` | `DEOS_CMD_OTA_STATUS` | `REQUEST` | 0 B → `RESP`: `[res, 16 B]` (`state`, `err`, `flags`, `hw_type`, `bytes_written`, `expected_size`, `fw_ver`, `session_src`) |
| `0x02` | `DEOS_CMD_OTA_BEGIN` | `COMMAND` | 12 B (`size`, `target_node_id`, `expected_hw_type`, `fw_ver`, `flags`) → `RESP`: `[res, 11 B]` (`max_chunk=52`, `win=1`, `resume_off`, `slot_cap`) |
| `0x03` | `DEOS_CMD_OTA_DATA` | `COMMAND` | `6 + N` B ($1 \le N \le 52$): `[u32 off, u16 crc16, data[N]]` → `RESP`: `[res, u32 next_expected_off]` |
| `0x04` | `DEOS_CMD_OTA_FINISH` | `COMMAND` | 32 B (`SHA-256`) → `RESP`: `[res, u32 bytes_written]` (`flash_img_check` + MCUboot hdr + `boot_request_upgrade`) |
| `0x05` | `DEOS_CMD_OTA_REBOOT` | `COMMAND` | 2 B (`u16 delay_ms`, 0→300 ms) → `RESP`: `[res]` → soğuk reset |
| `0x06` | `DEOS_CMD_OTA_CONFIRM` | `COMMAND` | 0 B → `RESP`: `[res, u8 confirmed]` (`boot_write_img_confirmed()`) |
| `0x07` | `DEOS_CMD_OTA_ABORT` | `COMMAND` | 0 B → `RESP`: `[res]` |

---

## 5. Geliştirici İçin `deos_core` Handler Kullanım Şablonu

```c
/* 1) Telemetri (REQUEST + SUBSCRIBE + otomatik FNV-1a ON_CHANGE tek fonksiyonda!) */
static deos_result_t on_my_status(const deos_message_t *req,
                                  uint8_t *out_buf, uint8_t *out_len, void *ctx) {
    /* Sadece ham payload doldurulur; REQUEST gelirse core [res, payload] RESPONSE doner,
       SUBSCRIBE / ON_CHANGE tetiklenirse core ham STATUS basar! */
    *out_len = sizeof(my_status);
    memcpy(out_buf, &my_status, sizeof(my_status));
    return DEOS_RESULT_SUCCESS;
}

/* 2) Ayrık Komut (COMMAND — unicast RESPONSE zorunluluğu derleme zamanında garanti) */
static deos_result_t on_my_cmd(const deos_message_t *cmd,
                               uint8_t *out_buf, uint8_t *out_len, void *ctx) {
    if (cmd->payload_len < 1U) return DEOS_RESULT_INVALID_PARAMETER;
    *out_len = 0U; /* Ek yanıt gövdesi yoksa 0; core [DEOS_RESULT_SUCCESS] döner */
    return DEOS_RESULT_SUCCESS;
}

/* 3) Kayıt */
deos_register_telemetry_handler(DEOS_SERVICE_TRACTION, DEOS_CMD_TRACTION_STATUS, on_my_status, NULL);
deos_register_command_handler(DEOS_SERVICE_TRACTION, DEOS_CMD_TRACTION_SET_TORQUE_LIMIT, on_my_cmd, NULL);
deos_register_handler(DEOS_SERVICE_MOTION, DEOS_CMD_MOTION_CMD_VEL, on_cmd_vel_setpoint); /* Yanıtsız SETPOINT */
```
