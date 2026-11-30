# ✂️ Code Separator

Web Utility ฝั่ง Client-Side สำหรับแยกข้อความยาวๆ Token หรือชุดโค้ด ให้กลายเป็น Card ย่อยที่กดคัดลอกไปใช้งานต่อได้ทันที พัฒนาด้วย Vanilla JavaScript และ Modern Web APIs โดยไม่พึ่งพา Library หรือ Build Tools ภายนอก

## 🚀 Features

* **Regex-Based Splitting:** แยกข้อความด้วย Regular Expression (`/\s+/`) รองรับทั้ง Space, Tab และการขึ้นบรรทัดใหม่ พร้อมกรองค่าว่างทิ้งด้วย `.filter(Boolean)`
* **Async Clipboard Integration:** กดคัดลอกได้ในคลิกเดียวผ่าน `Clipboard API` (`navigator.clipboard.writeText()`) พร้อมระบบเปลี่ยนสถานะปุ่ม (`COPIED!`) เพื่อยืนยันการทำงาน
* **XSS-Safe DOM Rendering:** ป้องกันการโจมตีแบบ DOM-based Cross-Site Scripting (XSS) ด้วยการ Render ข้อมูลผ่าน `textContent` แทน `innerHTML`
* **100% Client-Side & Zero-Build:** ประมวลผลทั้งหมดบน Browser ไม่มี Latency จากฝั่ง Server ข้อมูลไม่ถูกส่งออกไปภายนอก ปลอดภัยและเป็นส่วนตัว
* **Responsive Grid UI:** จัดวาง Layout แบบ Grid รองรับการใช้งานทุกขนาดหน้าจอด้วย Tailwind CSS

## 🛠️ Tech Stack

* **Core:** HTML5, Vanilla JavaScript (ES6+)
* **Styling:** Tailwind CSS (CDN)

## 📦 Getting Started

ไม่จำเป็นต้องติดตั้ง Node.js, Package Manager หรือรัน Local Server

1. Clone Repository:
   ```bash
   git clone [https://github.com/your-username/code-separator.git](https://github.com/your-username/code-separator.git)