# AI Usage Bar

**เห็นโควตา AI ทุกเจ้าในแถบเดียว** — โปรแกรมเล็ก ๆ บน taskbar Windows ที่อ่าน % การใช้งาน
Claude, Codex, Kimi, MiniMax, Antigravity แบบสด ๆ ตรงจากเว็บที่คุณล็อกอินค้างไว้

*A small Windows taskbar widget that shows live usage percentages for Claude, Codex, Kimi,
MiniMax and Antigravity — read straight from the provider pages you are already logged into.*

เว็บไซต์ / website: **https://baepat.com/ai-usage/**

---

## ดาวน์โหลด / Download

➡️ **[ดาวน์โหลดเวอร์ชันล่าสุด (.zip) / Download latest release](https://github.com/BaepatLabs/ai-usage-bar/releases/latest)**

1. แตกไฟล์ ZIP ออกมาก่อน วางไว้โฟลเดอร์ที่ไม่ย้ายบ่อย เช่น `C:\Tools\AiUsageBar`
2. ดับเบิลคลิก `AiUsageBar.exe` → แถบไปโผล่ที่ taskbar
3. เชื่อมบัญชี: เปิด Command Prompt ในโฟลเดอร์นั้นแล้วพิมพ์ `AiUsageBar.exe setup`

ไม่ต้องลง Python — ไฟล์เดียวฝังมาให้หมดแล้ว · Windows 10/11 64-bit

> ครั้งแรกที่เปิด Windows อาจขึ้น SmartScreen *"Windows protected your PC"* เพราะไฟล์ยังไม่ได้
> เซ็นใบรับรอง (code signing ราคาหลักหมื่น/ปี ยังไม่ได้ซื้อ) → กด **More info › Run anyway**
> เทียบค่า SHA-256 กับที่แปะไว้ในหน้า release ได้ถ้าอยากมั่นใจ

## มันทำอะไร / What it does

- อ่าน % โควตาจาก 5 เจ้า: Claude, Codex, Kimi, MiniMax, Antigravity
- แสดงเป็นแถบเล็ก ๆ บน taskbar อัปเดตอัตโนมัติ
- ซ่อนหน้าต่าง 5 ชั่วโมงอัตโนมัติเมื่อโควตาก้อนใหญ่เต็ม
- แจ้งเตือน Telegram ได้เมื่อโควตารีเซ็ต (ออปชัน)

## ความเป็นส่วนตัว / Privacy

อ่านอย่างเดียว ไม่มีอะไรออกจากเครื่อง — ตัวโปรแกรมเปิด Chrome debug instance ของคุณเอง
(user data dir แยกต่างหาก) อ่านเฉพาะ DOM ของหน้า usage แล้วเขียนตัวเลขลง taskbar เท่านั้น
ไม่มีเซิร์ฟเวอร์กลาง ไม่มี analytics ไม่มีการส่ง cookie/token ออกไปไหน

*Read-only. No proxy, no cloud, no analytics. Nothing leaves your machine.*

## ซอร์สโค้ด / Source

repo นี้ใช้แจกไฟล์ติดตั้งอย่างเดียว — ซอร์สโค้ดยังเป็น private
*This repository is for distribution only; the source is currently private.*

## เลี้ยงกาแฟ / Support

ฟรีทั้งหมด ถ้าชอบก็เลี้ยงกาแฟกันได้ที่ https://baepat.com/ai-usage/#donate

---

🔨 **BaeLabs Create** · made by [Baepat](https://baepat.com)
