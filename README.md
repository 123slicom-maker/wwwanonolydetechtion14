# ระบบเฝ้าระวังความผิดปกติของโครงสร้างอาคาร (Edge AI)

Arduino UNO Q + Modulino(R) MOVEMENT | โรงเรียนวังน้ำเย็นวิทยาคม

## โครงสร้างโฟลเดอร์
| ไฟล์ / โฟลเดอร์ | หน้าที่ |
| --- | --- |
| `index.html` | หน้าเว็บแดชบอร์ดแบบไฟล์เดียว (รวม CSS, JS และรูปทุกภาพฝังในไฟล์) เปิดผ่าน GitHub Pages ได้ทันที รูปไม่หาย |
| `assets/` | ไฟล์รูปต้นฉบับ (โลโก้, รูปคณะผู้จัดทำ, รูปครูที่ปรึกษา) |
| `source/` | ซอร์สโค้ดแบบแยกไฟล์ (`index.html`, `app.js`, `styles.css`, `world-map-data.js`, `assets/`) สำหรับแก้ไขต่อ |
| `ArduinoAppLab07/` | โปรเจกต์สำหรับ Arduino App Lab (sketch + python + web UI) |

## เปิดหน้าเว็บบน GitHub Pages
1. Settings > Pages > Branch: `main` / `(root)` > Save
2. เปิด `https://<ชื่อผู้ใช้>.github.io/<ชื่อ repo>/`

## ใช้งานกับ Arduino App Lab
1. Import โฟลเดอร์ `ArduinoAppLab07` ใน Arduino App Lab แล้วกด Run
2. เปิด Web UI > กด "เชื่อมต่อ UNO Q (App Lab)"
3. กด "แชร์ลิงก์ดูสด" เพื่อให้มือถือ / iPad ดูพร้อมกัน

## แจ้งเตือน Telegram
ตั้งค่า Bot Token และ Chat ID ในหน้าเว็บ (แท็บ "รับค่าเซ็นเซอร์อื่น" หัวข้อที่ 5)
ค่าจะถูกเก็บในเบราว์เซอร์ของผู้ใช้เท่านั้น ไม่ถูกเก็บไว้ในโค้ดหรือใน repo นี้
ควบคุมด้วยปุ่ม เริ่มส่ง / หยุดส่ง

> ห้ามใส่ Bot Token ลงในไฟล์ใน repo สาธารณะ

## แหล่งข้อมูลอ้างอิง
CESMD (USGS+CGS), PEER NGA-West2 (UC Berkeley), Worden et al. (2012), กรมอุตุนิยมวิทยา (TMD), มยผ. 1301/1302-61
