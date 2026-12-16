# NSW After Bell — Standalone WebSocket Server

เซิร์ฟเวอร์ WebSocket แยกเดี่ยวสำหรับเกม **NSW After Bell** (`ab_*`) โดยไม่ปะปนกับเกมอื่น (Mini World / Pixel Arena)

## รันทดสอบบนเครื่อง (Local)

```bash
cd nsw-after-bell/ws_server
npm install
npm start
```

- ค่าเริ่มต้นจะรันที่พอร์ต `3002` (`ws://localhost:3002`)
- สามารถเปิด `http://localhost:3002` เพื่อดูสถานะ JSON (`ab_online`, `ab_queue`, `ab_matches`, `br_rooms`)

## Deploy ขึ้น Render (แยก Service)

1. สร้าง **Web Service** ใหม่บน Render (เชื่อมกับ repo ที่เก็บโฟลเดอร์ `nsw-after-bell/ws_server`)
2. ตั้งค่า:
   - **Root Directory**: `nsw-after-bell/ws_server` (หากอยู่ใน repo เดียวกับเว็บหลัก) หรือปล่อยว่าง (หากแยก repo เฉพาะโฟลเดอร์นี้)
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
3. เมื่อได้ URL เช่น `https://nsw-after-bell-ws.onrender.com` ให้นำไปแก้ที่จุดเดียวในไฟล์:
   - `nsw-after-bell/config.php` -> เปลี่ยนค่า `'wsUrl'` เป็น `'wss://nsw-after-bell-ws.onrender.com'`
4. หลังจากทดสอบใช้งานบนเซิร์ฟเวอร์ใหม่เรียบร้อยแล้ว ค่อยลบส่วน `abRoom` ออกจาก `next/ws_server/server.js` ได้เลย
