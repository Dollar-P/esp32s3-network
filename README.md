# ESP32-S3 Network

Network Proof of Concept สำหรับโปรเจกต์หุ่นยนต์เดินตามคน (Human-Following Robot) โดยใช้ ESP32-S3 เชื่อมต่อ ChulaWiFi และ NETPIE ผ่าน MQTT ด้วย ESP-IDF

## Current Status

- [x] เชื่อมต่อ ChulaWiFi ผ่าน WPA2-Enterprise
- [x] รับ IP Address ผ่าน DHCP
- [x] เชื่อมต่อ NETPIE MQTT Broker และ Authentication สำเร็จ
- [ ] ออกแบบ Communication Protocol ร่วมกับทีม
- [ ] ทดสอบ MQTT Publish / Subscribe ตาม Protocol ที่ตกลงกัน
- [ ] ทดสอบ Wi-Fi / MQTT Reconnection
- [ ] รวม Network Module เข้ากับระบบหุ่นยนต์

## Architecture

```mermaid
flowchart TD
    A[ESP32-S3] --> B[ChulaWiFi - WPA2 Enterprise]
    B --> C[DHCP / IP Address]
    C --> D[ESP-MQTT Client]
    D --> E[NETPIE MQTT Broker]
```

MQTT Client เริ่มทำงานเมื่อได้รับ `IP_EVENT_STA_GOT_IP` โดยเรียก `netpie_start()` หลังจากได้รับ IP Address แล้ว มีการป้องกันการสร้าง MQTT Client ซ้ำเมื่อ Wi-Fi เชื่อมต่อใหม่ และใช้กลไก Automatic Reconnection ของ ESP-MQTT ซึ่งยังไม่ได้ทดสอบกรณีเครือข่ายหลุดจริง

## Requirements

- ESP32-S3 Development Board
- ESP-IDF v5.5.6
- USB cable สำหรับ Flash และ Serial Monitor
- บัญชี ChulaWiFi ของผู้ใช้งาน
- NETPIE Account และ Device Credentials

## Project Structure

```text
esp32s3-network/
├── main/
│   ├── wifi_enterprise_main.c      # Wi-Fi Enterprise connection
│   ├── netpie.c                    # MQTT connection and event handler
│   ├── netpie.h                    # Network interface
│   ├── netpie_credentials.example.h # Credentials template
│   ├── netpie_credentials.h         # Local only, ignored by Git
│   ├── Kconfig.projbuild            # Example Configuration (ตามโปรเจกต์เดิม)
│   ├── CMakeLists.txt
│   └── ca.pem                      # Public CA certificate (ถ้าต้องใช้)
├── CMakeLists.txt
├── .gitignore
└── README.md
```

แสดงเฉพาะไฟล์หลักของ Network Baseline; ไฟล์อื่น ๆ ของ ESP-IDF example อาจมีอยู่ด้วย

## Setup

### 1. Clone repository

เปิด ESP-IDF Terminal

```powershell
git clone https://github.com/Dollar-P/esp32s3-network.git
cd esp32s3-network
idf.py set-target esp32s3
```

### 2. Configure ChulaWiFi

```powershell
idf.py menuconfig
```

เข้า `Example Configuration` แล้วตั้งค่า SSID เป็น `ChulaWiFi` และกรอก EAP Identity / Username / Password ด้วยบัญชีของตัวเอง ตั้งค่า EAP Method และการตรวจสอบ Server Certificate ให้ตรงกับการตั้งค่าที่ทีมทดสอบสำเร็จและข้อกำหนดของเครือข่าย

ค่าที่เลือกผ่าน menuconfig จะถูกบันทึกลง `sdkconfig` ซึ่งเป็นไฟล์ local ไม่ควร commit ขึ้น GitHub หากมี credentials อยู่ภายใน

หากใช้ PEAP/TTLS ไม่จำเป็นต้องฝัง client certificate และ private key สำหรับ EAP-TLS ใน firmware; ให้ CMake ฝัง `client.crt` และ `client.key` เฉพาะเมื่อเลือก EAP-TLS เท่านั้น หากใช้ EAP-TLS จริง ให้จัดหาไฟล์ดังกล่าวจากแหล่งที่ได้รับอนุญาตและเก็บ private key ไว้ local

### 3. Configure NETPIE

1. เข้า [NETPIE Portal](https://portal.netpie.io/) แล้วสร้าง Project และ Device หรือใช้ Device ที่ทีมอนุญาตให้ใช้งาน
2. คัดลอกไฟล์ตัวอย่างเป็นไฟล์ configuration ส่วนตัว

```powershell
Copy-Item main/netpie_credentials.example.h main/netpie_credentials.h
```

3. เปิด `main/netpie_credentials.h` แล้วแทนค่า `YOUR_CLIENT_ID` และ `YOUR_TOKEN` ด้วยค่าจาก NETPIE Device

```c
#pragma once

#define NETPIE_BROKER_URI "mqtt://mqtt.netpie.io:1883"
#define NETPIE_CLIENT_ID  "YOUR_CLIENT_ID"
#define NETPIE_TOKEN      "YOUR_TOKEN"
```

MQTT configuration ที่ใช้ทดสอบสำเร็จ:

| Parameter | Value |
| --- | --- |
| Broker | `mqtt.netpie.io` |
| Port | `1883` |
| Transport | MQTT over TCP |
| Protocol | MQTT 3.1.1 |
| Client ID | NETPIE Device Client ID |
| Username | NETPIE Device Token |
| Password | ไม่ได้ระบุในการทดสอบนี้ |

ห้ามใช้ Client ID เดียวกันกับ MQTT Client หลายตัวที่เชื่อมต่อพร้อมกัน

### 4. Build, Flash and Monitor

```powershell
idf.py build
idf.py -p COM8 flash monitor
```

เปลี่ยน `COM8` ให้ตรงกับ Serial Port ของบอร์ด หากต้องการออกจาก Serial Monitor ให้กด `Ctrl+]`

## Verified Result

ทดสอบสำเร็จเมื่อ 4 ธันวาคม 2026 ด้วย ESP-IDF v5.5.6 ตัวอย่าง Log (ปกปิด IP ภายใน):

```text
I (555) example: Starting WiFi connection
I (795) example: WiFi connected. Waiting for IP
I (1815) example: SUCCESS! IP: xxx.xxx.xxx.xxx
I (1815) NETPIE: MQTT client started
I (3545) NETPIE: Connected to NETPIE!
```

ใช้เวลาประมาณ 3.545 วินาทีตาม Boot Log ในการทดสอบครั้งนี้ ไม่ใช่ค่ารับประกันสำหรับทุกการเชื่อมต่อ

## Security

- ห้าม commit `sdkconfig`, `netpie_credentials.h`, private keys และ build artifacts ที่อาจมี credentials
- ตรวจสอบ `sdkconfig.defaults` (ถ้ามี) และไฟล์อื่น ๆ ว่าไม่มีข้อมูลลับก่อนเผยแพร่
- ใช้บัญชี ChulaWiFi ของตัวเอง และส่งต่อ NETPIE credentials เฉพาะช่องทางที่ทีมอนุญาต
- Credentials ที่ Compile ลง firmware อาจอ่านได้จาก Flash หากไม่มีมาตรการป้องกันที่เหมาะสม; `.gitignore` ไม่ได้ป้องกันข้อมูลในบอร์ด
- MQTT Port 1883 ยังไม่มี TLS จึงเป็นการตั้งค่าสำหรับ Proof of Concept เท่านั้น ควรเปลี่ยนไปใช้ MQTT over TLS พร้อมตรวจสอบ Server Certificate ก่อนใช้งานจริง

## Known Limitations / Next Steps

- ยังไม่มี Communication Protocol, MQTT Topics หรือ Payload Schema ที่ตกลงร่วมกันกับทีม
- ยังไม่ได้ทดสอบ Publish / Subscribe หรือ Reconnection เมื่อเครือข่ายหลุด
- Boot Log ตรวจพบ Flash จริง 16 MB แต่ firmware ตั้งไว้ 2 MB และ Factory App Partition มีขนาด 1 MB ควรตรวจสอบ Flash Size และ Partition Table ก่อนรวมระบบ
- Repository นี้เก็บเฉพาะ Network Baseline ไม่ใช่ระบบควบคุมหุ่นยนต์ที่สมบูรณ์

## References

- [ESP-IDF Documentation — ESP32-S3](https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32s3/)
- [NETPIE Portal](https://portal.netpie.io/)
- [NETPIE Documentation](https://docs.netpie.io/)
