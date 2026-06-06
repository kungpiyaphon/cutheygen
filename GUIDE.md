# คู่มือการเริ่มต้นใช้งาน HyperFrames

คู่มือนี้สรุปวิธีใช้งานการสร้าง/ตัดต่อวิดีโอด้วยโค้ด HTML, CSS, และ JavaScript ในโปรเจกต์นี้

---

## 🚀 เริ่มต้นใช้งานด่วน (Quick Start)

### 1. ดูผลลัพธ์วิดีโอแบบสด (Live Preview)
เปิด Terminal และรันคำสั่งด้านล่างนี้ในโฟลเดอร์โปรเจกต์เพื่อเปิด **Studio Preview** ในเว็บบราวเซอร์ของคุณ:
```bash
npx hyperframes preview
```
*ระบบจะเปิดเซิร์ฟเวอร์ขึ้นมาให้คุณดูหน้าตาการเคลื่อนไหวของวิดีโอแบบเรียลไทม์ และรองรับ Live Reload (แก้ไขโค้ดปุ๊บ หน้าพรีวิวจะอัปเดตทันที)*

### 2. นำเข้าไฟล์วิดีโอต้นฉบับ (Assets)
1. นำไฟล์วิดีโอต้นฉบับของคุณ (เช่น `.mp4`) มาวางไว้ในโฟลเดอร์นี้
2. เปลี่ยนชื่อไฟล์หรือตั้งชื่ออ้างอิงในโค้ด `index.html` ตรงแท็ก `<video>` เช่น:
   ```html
   <video src="ชื่อวิดีโอของคุณ.mp4" ...></video>
   ```

### 3. ส่งออกวิดีโอเป็น MP4 (Render)
เมื่อแก้ไขและจัดแต่งวิดีโอจนพอใจแล้ว ให้รันคำสั่งเรนเดอร์เพื่อสร้างไฟล์วิดีโอจริง ๆ:
```bash
npx hyperframes render -o output.mp4
```

---

## 🛠 โครงสร้างพื้นฐานของ Composition (ใน `index.html`)

ในการเขียน composition จะกำหนดคุณสมบัติ timing ผ่าน **data attributes** บน HTML element:

- `data-composition-id`: ตั้งชื่อ Composition ID เช่น `"main"`
- `data-start`: เวลาเริ่มต้น (หน่วยเป็นวินาที) เช่น `data-start="0"`
- `data-duration`: ความยาวของ Element/Composition (หน่วยเป็นวินาที) เช่น `data-duration="10"`
- `data-track-index`: ชั้น (Layer) ของแทร็ก สำหรับจัดลำดับการทับซ้อนกัน (คล้าย z-index ในวิดีโอ)
- `data-width` / `data-height`: ขนาด Resolution ของวิดีโอ (เช่น `1920` และ `1080` สำหรับ Full HD 16:9)

### ตัวอย่างการใช้ GSAP ควบคุมแอนิเมชัน:
ในไฟล์ `index.html` มีการผูกไทม์ไลน์แอนิเมชันผ่านตัวแปร `window.__timelines` เพื่อให้ระบบ HyperFrames ดึงไปเรนเดอร์แบบเฟรมต่อเฟรมอย่างแม่นยำ (Deterministic):
```javascript
const tl = gsap.timeline({ paused: true });

// นำแอนิเมชันเข้า
tl.to("#title", { opacity: 1, y: 0, duration: 1.5, ease: "power4.out" }, 1);

// ลงทะเบียนเข้ากับ HyperFrames
window.__timelines = window.__timelines || {};
window.__timelines.main = tl;
```

---

## 📦 การเรียกใช้ Component เสริม (Catalog Blocks)
คุณสามารถดึงส่วนประกอบแอนิเมชัน, เอฟเฟกต์ หรือทรานซิชันสำเร็จรูปจาก HyperFrames Registry มาใช้ได้ทันทีโดยใช้คำสั่ง:
```bash
npx hyperframes add [ชื่อบล็อก]
```
ดูบล็อกที่มีให้เลือกใช้งานทั้งหมดได้ที่ [HyperFrames Catalog](https://hyperframes.heygen.com/catalog/blocks/data-chart)
