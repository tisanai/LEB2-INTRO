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

## แหล่งอ้างอิงฉบับเต็ม (18 บทความ)

สไลด์สุดท้ายของ deck แสดงแค่ QR code + สรุปจำนวนบทความต่อหัวข้อ — รายการเต็มพร้อมชื่อบทความอยู่ที่นี่ ทุกลิงก์อ้างอิงจาก [support.leb2.org/hc/th](https://support.leb2.org/hc/th) โดยตรง

### Attendance (4 บทความ)

| เลข Article | ชื่อบทความ |
|---|---|
| [900000935383](https://support.leb2.org/hc/th/articles/900000935383) | Attendance: วิธีการเช็กชื่อนักศึกษา |
| [900000934343](https://support.leb2.org/hc/th/articles/900000934343) | การตั้งค่าวันและเวลาในการเช็กชื่อ |
| [900000921706](https://support.leb2.org/hc/th/articles/900000921706) | สรุปผลการเข้าร่วมชั้นเรียน |
| [4407061453337](https://support.leb2.org/hc/th/articles/4407061453337) | ลากิจ ลาป่วย แจ้งผ่านฟีเจอร์ Attendance ได้เลย! |

### Assessment Activity (8 บทความ)

| เลข Article | ชื่อบทความ |
|---|---|
| [900000917463](https://support.leb2.org/hc/th/articles/900000917463) | ภาพรวมของการสร้างกิจกรรมเพื่อการประเมิน |
| [900000954283](https://support.leb2.org/hc/th/articles/900000954283) | สร้างกิจกรรมเพื่อประเมินงานรายบุคคล |
| [900000939266](https://support.leb2.org/hc/th/articles/900000939266) | สร้างกิจกรรมเพื่อการประเมินรายกลุ่ม |
| [900000942906](https://support.leb2.org/hc/th/articles/900000942906) | เกณฑ์การประเมินกิจกรรม |
| [900000936723](https://support.leb2.org/hc/th/articles/900000936723) | การนำเข้าเกณฑ์การประเมินกิจกรรม |
| [900000930763](https://support.leb2.org/hc/th/articles/900000930763) | รายการกิจกรรมเพื่อการประเมิน |
| [900000942706](https://support.leb2.org/hc/th/articles/900000942706) | การส่งงานคืออะไร |
| [900000938183](https://support.leb2.org/hc/th/articles/900000938183) | การตั้งค่ากิจกรรมเพื่อการประเมินและเกณฑ์การประเมิน |

### วิธีการประเมิน (6 บทความ)

| เลข Article | ชื่อบทความ |
|---|---|
| [16741899006617](https://support.leb2.org/hc/th/articles/16741899006617) | ออกแบบผลการเรียนรู้และเกณฑ์การประเมินที่ดีทำได้อย่างไร |
| [37766210936089](https://support.leb2.org/hc/th/articles/37766210936089) | Assessment Activity ตอบโจทย์ทุกความต้องการในการประเมินงาน |
| [16314623994009](https://support.leb2.org/hc/th/articles/16314623994009) | ยกเลิกผลการประเมินกิจกรรม |
| [4407578817689](https://support.leb2.org/hc/th/articles/4407578817689) | การประกาศคะแนนบนระบบ LEB2 |
| [900000981083](https://support.leb2.org/hc/th/articles/900000981083) | สมุดคะแนน (Score book) |
| [900001152986](https://support.leb2.org/hc/th/articles/900001152986) | สามารถดาวน์โหลดคะแนนทั้งหมดในระบบออกมาเป็นไฟล์ได้หรือไม่ |
