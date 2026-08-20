# leb2-deck

Slidev deck สอนเรื่อง "การใช้งาน LEB2" (app.leb2.org) — 3 หัวข้อหลัก: Attendance, Assessment Activity, วิธีการประเมิน

## โครงสร้าง

- `slides.md` — เนื้อหาสไลด์ทั้งหมด (Slidev markdown, แบ่งสไลด์ด้วย `---`)
- `style.css` — ธีมฟอนต์ไทย (system-first, ไม่พึ่ง CDN, offline-safe) โหลดอัตโนมัติโดย Slidev
- `images/` — screenshot / รูปประกอบที่ capture มาใช้ในสไลด์ (อ้างอิงด้วย path สัมพัทธ์ `./images/xxx.png`)
- `research/` — notes ดิบเกี่ยวกับ LEB2 ที่ใช้อ้างอิงตอนเขียนเนื้อหาจริง (เช่น `leb2-docs-notes.md`) — **ห้ามแก้ไฟล์ในนี้จาก session นี้**

## วิธีแก้ไข deck

1. **แก้เนื้อหา:** แก้ `slides.md` ตรงๆ — แต่ละสไลด์คั่นด้วยบรรทัด `---`
2. **Prefer MCP slide tools** — โปรเจกต์นี้ config `.mcp.json` ไว้ให้ต่อ Slidev MCP server (`npx slidev mcp slides.md`) แล้ว ให้ใช้ MCP tools (read/edit slide, screenshot) แทนการแก้ raw markdown มือเปล่าเมื่อทำได้ เพราะ MCP จะ sync กับ dev server ที่รันอยู่และ validate syntax ให้
3. **รูปภาพ:** capture หรือ export รูปมาเก็บที่ `images/` แล้วอ้างอิงใน `slides.md` ด้วย `![](./images/xxx.png)`
4. **ดูผลจริง:** `pnpm dev` (หรือ `npm run dev`) แล้วเปิด browser ดู live preview
5. **Build เพื่อ publish:** `pnpm build` → ได้ static SPA ที่ `dist/`

## เนื้อหา

เนื้อหาจริงของ LEB2 (attendance, assessment, การประเมิน) ให้ดึงมาจาก `research/leb2-docs-notes.md` — อย่าแต่งเนื้อหาขึ้นเองโดยไม่มีที่มา

## ฟอนต์ไทย

`style.css` ใช้ system font stack: `"Sukhumvit Set", "IBM Plex Sans Thai", "Sarabun", "Thonburi", sans-serif` — ตั้งใจไม่พึ่ง Google Fonts/CDN ให้ deck รัน offline ได้เต็มรูปแบบ (เช่น สอนในห้องที่ไม่มีเน็ต) line-height ปรับสูงกว่า latin ทั่วไป (~1.7) เพื่อกันสระบน/ล่างและวรรณยุกต์ถูกตัดหาง
