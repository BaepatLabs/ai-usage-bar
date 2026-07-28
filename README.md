# AI Usage Bar

**เห็นโควตา AI ทุกเจ้าในแถบเดียว** — โปรแกรมเล็ก ๆ บน taskbar Windows ที่อ่าน % การใช้งาน
Claude, Codex, Kimi, MiniMax, Gemini, Antigravity แบบสด ๆ ตรงจากเว็บที่คุณล็อกอินค้างไว้

*A small Windows taskbar widget that shows live usage percentages for Claude, Codex, Kimi,
MiniMax, Gemini and Antigravity — read straight from the provider pages you are already logged into.*

เว็บไซต์ / website: **https://baepat.com/ai-usage/**

---

## ดาวน์โหลด / Download

➡️ **[ดาวน์โหลดเวอร์ชันล่าสุด (.zip) / Download latest release](https://github.com/BaepatLabs/ai-usage-bar/releases/latest)**

1. แตกไฟล์ ZIP ออกมาก่อน จะได้โฟลเดอร์ `AiUsageBar` วางไว้ที่ที่ไม่ย้ายบ่อย เช่น `C:\Tools\AiUsageBar`
2. เชื่อมบัญชี: ดับเบิลคลิก `Setup.cmd` → หน้าตั้งค่าเปิดขึ้นมา เลือกเจ้าที่ใช้จริง
   (Claude / Codex ตรวจให้อัตโนมัติ · Kimi / MiniMax / Gemini / Antigravity กด **Connect**
   เปิดเบราว์เซอร์ล็อกอินครั้งเดียว แล้วกด **Test**) เสร็จแล้วกด **Save config**
3. ดับเบิลคลิก `Start AI Usage Bar.cmd` → แถบไปโผล่ที่ taskbar
   (หรือกด **Launch bar now** ในหน้าตั้งค่าเลยก็ได้)

ไฟล์อื่นในโฟลเดอร์: `Control Panel.cmd` (แผงควบคุม), `Start Telegram bot.cmd` (บอทแจ้งเตือน),
`connect-all.cmd` (เปิดเบราว์เซอร์ทุกเจ้ารวดเดียว), `INSTALL.txt` + `AI-Usage-Bar-Manual.pdf` (คู่มือ)

ไม่ต้องลง Python — โฟลเดอร์นี้ฝัง Python มาให้ในตัวแล้ว แบบพกพา ไม่ต้องติดตั้ง · Windows 10/11 64-bit

> ครั้งแรกที่เปิด Windows อาจขึ้น SmartScreen *"Windows protected your PC"* เพราะไฟล์ในโฟลเดอร์
> ยังไม่ได้เซ็นใบรับรอง (code signing ราคาหลักหมื่น/ปี ยังไม่ได้ซื้อ) → กด **More info › Run anyway**
> เทียบค่า SHA-256 ของไฟล์ ZIP กับที่แปะไว้ในหน้า release ได้ถ้าอยากมั่นใจ

## มันทำอะไร / What it does

- อ่าน % โควตาจาก 6 เจ้า: Claude, Codex, Kimi, MiniMax, Gemini, Antigravity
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
