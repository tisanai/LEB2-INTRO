# LEB2 Deck — คู่มือการใช้งาน LEB2 สำหรับผู้สอน

สไลด์อบรมการใช้งานระบบ **LEB2** (app.leb2.org) ของ KMUTT สำหรับอาจารย์ผู้สอน ครอบคลุม 3 หัวข้อหลัก:

- **Attendance** — การเช็คชื่อเข้าเรียน
- **Assessment Activity** — งานที่มอบหมายและการส่งงาน
- **วิธีการประเมิน** — เกณฑ์และขั้นตอนการให้คะแนน

สร้างด้วย [Slidev](https://sli.dev)

## ดูสไลด์ออนไลน์

**https://tisanai.github.io/LEB2-INTRO/**

## รันเอง

```bash
pnpm install
pnpm dev
```

จะเปิด dev server พร้อม live preview ที่ browser

### Build

```bash
pnpm build
```

จะได้ static site ออกที่โฟลเดอร์ `dist/`

## โครงสร้างไฟล์

| Path | คืออะไร |
|---|---|
| `slides.md` | เนื้อหาสไลด์ทั้งหมด (Slidev markdown) |
| `images/` | screenshot ประกอบสไลด์ |
| `research/` | โน้ตอ้างอิงเนื้อหา LEB2 ที่ค้นจริงจาก support.leb2.org |
| `style.css` | ธีมฟอนต์ไทย (system font, offline-safe) |

## หมายเหตุสำคัญเรื่องข้อมูลส่วนบุคคล

ภาพ screenshot ทุกภาพใน `images/` **ผ่านการแทนที่ชื่อ-รหัสนักศึกษาด้วยข้อมูลสมมติแล้วทั้งหมด** ไม่มีข้อมูลส่วนบุคคลจริงของนักศึกษาหรือบุคลากรปรากฏอยู่ในสไลด์ชุดนี้
