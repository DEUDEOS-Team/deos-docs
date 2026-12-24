# DEOS Firmware - Architectural Knowledge Base & Technical Context
*Bu dosya, yapay zeka (AI) asistanların ve geliştiricilerin kritik sistem mimarisini, sıfır-gecikme kurallarını, Split Horizon yönlendirmesini ve v2.0 (`0x20`) ağ topolojisini hızla hatırlaması için hazırlanmıştır.*

## 1. Network (Ağ) ve Broadcast Mimarisi (v2.0)
- **Global Broadcast (`0xFF`):** Sisteme bağlı tüm arayüzlere (CAN-FD, LoRa UART, Ethernet, USB CDC) gönderilir. Acil durumlar (E-STOP / `SAFE`) ve kritik global `STATE` geçişleri gibi tüm araç düğümlerinin ve yer istasyonunun anında duyması gereken durumlar için kullanılır.
- **CAN Broadcast (`0xFE`):** Sadece donanımsal CAN-FD hattına gönderilir. LoRa (2.4 kbps) gibi dar bant genişlikli kanalları tıkamamak için 20–50 Hz `DEOS_SERVICE_MOTION / CMD_VEL` (`DEOS_CLASS_SETPOINT`) ve periyodik `HEARTBEAT` (`DEOS_CLASS_STATUS`) yalnızca CAN-FD üzerinde akar.

## 2. LoRa ve UART Optimizasyonları (Zero-Latency)
- LoRa (Ebyte) haberleşmesi STM32 ile **115200 baud** üzerinden donanım kesmesiyle (Interrupt) konuşur; havadaki aktarım hızı (Air Rate) parazit dayanımı için **2.4 kbps** düzeyindedir.
- **RX (Alma) Mimarisi:** Kesinlikle `k_msleep` (polling) kullanılmaz! UART'a bayt geldiğinde donanım kesmesi (IRQ) `ring_buf_put` yapar ve anında `k_sem_give` tetikleyerek `rx_thread`'i sıfır gecikmeyle (zero-latency) uyandırır.
- **TX (Gönderme) Mimarisi:** Asenkron `k_msgq` (Message Queue) ve ayrı bir `tx_thread` kullanılır. CAN, Ethernet veya LoRa hattı kopsa dahi kuyruk dolduğunda paket düşürülür (`tx_dropped` artar) ve sistem **asla kilitlenmez**.

## 3. Router Kuralları (Split Horizon, Anti-Spoofing ve ACL)
- **Split Horizon (Loopback Koruması):** Yönlendirici (Router), bir paketi geldiği fiziksel arayüze **kesinlikle geri yönlendirmez** (`DEOS_FAULT_ROUTER_LOOPBACK_DETECTED`, `0x0023`).
- **Test Yanılgısı:** Yer Kontrol (`0x02`) kendi kendine (`0x02`) paket gönderirse Router paketin LoRa'dan geldiğini ve hedefin de LoRa'da olduğunu görüp paketi düşürür.
- **Doğru Test:** Yer Kontrol (`0x02`), Ana Beyin'e (`DEOS_NODE_MAIN_STM32 = 0x01`) `DEOS_CLASS_REQUEST / DEOS_SERVICE_SYSTEM (0x00) / DEOS_CMD_SYSTEM_PING (0x05)` gönderir. STM32 bu `PING`'i işler ve `DEOS_CLASS_RESPONSE` (`[0x00, 4B ping_id]`) olarak LoRa'dan geri döner.
- **Katman-1 Anti-Spoofing & Katman-2 ACL:** `AccessPolicy`, her taşıyıcı hattan yalnızca o hatta ait `source` ID'lerine izin verir (`DEOS_FAULT_ROUTER_SOURCE_SPOOFING`, `0x0025`) ve rol/mod kurallarını denetler (`DEOS_FAULT_ROUTER_ACCESS_DENIED`, `0x0026`).

## 4. Routing Policy (v2.0 Adres Eşlemesi)
`apps/main_node/src/MainApp.cpp` içerisindeki güncel yönlendirme politikası:
- `DEOS_NODE_MAIN_STM32 (0x01)` ve barındırdığı `DEOS_NODE_IMU (0x13)` -> Yerel düğümler (Main STM32).
- `DEOS_NODE_GROUND_CONTROL (0x02)` -> `DEOS_TRANSPORT_LORA_UART (0x04)`.
- `DEOS_NODE_ROS_BRIDGE (0x03)` -> `DEOS_TRANSPORT_ETH_ROS_BRIDGE (0x03)` (Connected-UDP `192.168.1.10:5001 <-> 192.168.1.20:5001`).
- `DEOS_NODE_DIAG_TOOL (0xF0)` -> `DEOS_TRANSPORT_USB_CDC (0x02)` (User USB CDC ACM).
- `TRACTION (0x10)`, `STEERING (0x11)`, `BRAKE (0x12)`, `BMS_MAIN (0x20)`, `BMS_AUX (0x21)`, `BMS_GATEWAY (0x22)` -> `DEOS_TRANSPORT_CAN_FD (0x01)`.

## 5. Python & Web Araçları (`tools/`)
- `tools/lora_test_suite/`: `DEOS_NODE_GROUND_CONTROL (0x02)` kimliğiyle v2.0 (`0x20`) paketlerini test eden Python araçları (`ping_sender.py`, `pong_responder.py`, `state_controller.py`, `fault_viewer.py`, `subscriber.py`, `dummy_node.py`).
- `tools/can_diagnostics_web/`: Web Serial / simülatör üzerinden v2.0 (`0x20`) çerçevelerini çözen tarayıcı teşhis aracı.

> **AI İÇİN NOT:** LoRa, UART, Kesme (Interrupt) veya Yönlendirme (Routing) mantığı değiştirilirken asenkron semafor tabanlı zero-latency mimari, Split Horizon koruması ve v2.0 derleme-zamanı handler API'leri kesinlikle korunmalıdır.
