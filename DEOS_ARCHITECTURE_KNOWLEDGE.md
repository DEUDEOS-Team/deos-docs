# DEOS Firmware - Architectural Knowledge Base & Technical Context
*Bu dosya, yapay zeka (AI) asistanların önceki oturumlarda öğrenilen kritik sistem mimarisini, iletişim kurallarını ve geçmişte çözülen darboğazları hatırlaması için hazırlanmıştır.*

## 1. Network (Ağ) ve Full-Unicast Mimarisi
- **Saf Unicast (Full-Unicast):** DEOS ağındaki tüm mesajlar kesinlikle tekil hedefe (`src -> dst`) gider; `0xFE` ve `0xFF` broadcast adresleri devre dışıdır (`deos_send` ve `deos_router` tarafından reddedilir).
- **SSOT Topoloji & Doğrudan Acil Yayılım (`apps/common/include/vehicle/topology.h`):** Uç ECU'lar `CRITICAL` arızada `DEOS_VEHICLE_ALL_ACTIVE_NODES` içindeki tüm aktif düğümlere (`GROUND_CONTROL` ve `ROS_BRIDGE` dahil) doğrudan `PRIO_EMERGENCY` unicast `SET_STATE(FAULT/SAFE)` yollar (`MAIN_STM32` tek nokta bağımlılığı yoktur; `MAIN_STM32` bu durumda CAN-FD'ye tekrar basmadan `DEOS_FAULT_REMOTE_ECU_FAULT_ESCALATION` kaydedip yerel `IMU` ve CAN dışındaki hatlara bir kez daha bildirir). Ayrıca her düğüm yeni açılan `ERROR`/`CRITICAL` arızaları `DEOS_CMD_DIAG_FAULT_EVENT (0x05, DEOS_CLASS_EVENT)` ile tek paket olarak `DEOS_VEHICLE_FAULT_EVENT_TARGETS` hedeflerine (`GROUND_CONTROL`) iter.
- **Durum ve Acil Yayılım:** Operatör/otonomi `SET_STATE` komutları doğrudan `MAIN_STM32 (0x03)` hedefine gider; `MainApp::propagate_state_unicast()` durum değişimlerini tüm kritik ECU'lara, `BMS_GATEWAY`'e, yerel `IMU`'ya, `ROS_BRIDGE`'e ve `GROUND_CONTROL`'e unicast dağıtır. Uç düğümlerdeki kritik arızalar (`FAULT`/`SAFE`) `DEOS_PRIO_EMERGENCY` unicast ile `MAIN_STM32`'ye bildirilir; açılış Heartbeat'leri de `MAIN_STM32` hedefine unicast gider.

## 2. LoRa ve UART Optimizasyonları (Zero-Latency)
- LoRa (Ebyte) haberleşmesi STM32 ile **115200 baud** üzerinden donanım kesmesiyle (Interrupt) konuşur. Havadaki aktarım (Air Rate) kirliliğe karşı **2.4 kbps** gibi yavaş bir hıza ayarlıdır.
- **RX (Alma) Mimarisi:** Kesinlikle `k_msleep` (polling) kullanılmaz! UART'a bayt geldiğinde donanım kesmesi (IRQ) `ring_buf_put` yapar ve anında `k_sem_give` tetikleyerek `rx_thread`'i sıfır gecikmeyle (zero-latency) uyandırır. Bu optimizasyon sayede ping süreleri mükemmel tutarlılığa ulaşmıştır.
- **TX (Gönderme) Mimarisi:** Asenkron `k_msgq` (Message Queue) ve ayrı bir `tx_thread` kullanılır. CAN veya LoRa tarafında bir iletişim kopukluğu / kablo çıkması yaşanırsa, `deos_tx: TX Queue full, dropping message` uyarısı atılır ancak sistem **asla kilitlenmez**.

## 3. Router Kuralları (Split Horizon ve Loopback)
- **Kural:** Yönlendirici (Router), bir paketi geldiği arayüze **kesinlikle geri yönlendirmez** (Loopback Koruması / Split Horizon).
- **Test Yanılgısı:** Eğer Yer Kontrol (0x02), Router üzerinden sistemin LoRa ağını test etmek istiyorsa, hedefe kendini (0x02) yazamaz. Eğer yazarsa, Router paketin LoRa'dan geldiğini ve hedefin de LoRa'da olduğunu görüp paketi düşürür (Loop engelleme).
- **Doğru Test:** Yer Kontrol (0x02), Ana Beyin'e (STM32 -> 0x03) PING atmalıdır. STM32 bu PING'i alır, işler ve 0x02'ye PONG olarak cevap üretip LoRa'dan geri gönderir.

## 4. Routing Policy (Yönlendirme Politikası)
`TransportManager::routing_policy` güncel adres atamaları:
- `DEOS_NODE_MAIN_STM32 (0x03)`, `DEOS_NODE_IMU (0x13)` -> `DEOS_TRANSPORT_LOCAL`
- `DEOS_NODE_GROUND_CONTROL (0x02)` -> `DEOS_TRANSPORT_UART_LORA` üzerinden haberleşir. Python test araçları (Yer Kontrol) bu kimliği kullanır.
- `DEOS_NODE_ROS_BRIDGE (0x04)` -> `DEOS_TRANSPORT_ETH_ROS_BRIDGE` (Ethernet Connected-UDP Port 5001) üzerinden haberleşir.
- `DEOS_NODE_DIAG_TOOL (0xF0)` -> `DEOS_TRANSPORT_USB_CDC` (User USB CDC ACM + pasif trafik aynası) üzerinden haberleşir.
- `DEOS_NODE_TRACTION (0x10)` .. `DEOS_NODE_BMS_GATEWAY (0x30)` -> `DEOS_TRANSPORT_CAN_FD` üzerinden haberleşir.

## 5. Python Araçları (Tools)
- `lora_config/module_config.py`: Yalnızca Ebyte donanımının (M0=1, M1=1 modunda) Baudrate ve Kanal (Channel 23 vb.) ayarlarını yapmak içindir.
- `tools/lora_test_suite/`: Sistemin (GROUND_CONTROL - 0x02 kimliğiyle) test edildiği ana Python scriptleridir (`ping_sender.py`, `state_controller.py`, `listener_only.py`). Ajanlar test yaparken her zaman bu klasördeki scriptleri baz almalıdır.

> **AI İÇİN NOT:** Herhangi bir LoRa, UART, Kesme (Interrupt) veya Yönlendirme (Routing) mantığı yazacağınız zaman yukarıdaki asenkron ve semafor tabanlı zero-latency mimariyi bozmadığınızdan emin olun.
