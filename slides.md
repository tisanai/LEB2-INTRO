---
theme: default
title: การใช้งาน LEB2
info: |
  ## การใช้งาน LEB2
  Deck สอนเรื่องการใช้งานระบบ LEB2 (app.leb2.org)
class: text-center
transition: slide-left
mdc: true
favicon: /favicon.svg
fonts:
  sans: "Prompt, Sukhumvit Set, Sarabun, Thonburi"
  mono: "Fira Code"
  provider: none
---

<div class="cvC-wrap">

# การใช้งาน LEB2

<p class="cvC-subtitle">คู่มือการใช้งานระบบ LEB2 สำหรับผู้สอน</p>

<div class="cvC-chips">
<span class="cvC-chip">Attendance</span>
<span class="cvC-chip">Assessment Activity</span>
<span class="cvC-chip">วิธีการประเมิน</span>
</div>

<div class="cvC-brand">
<img src="/sit-mark-light.svg" alt="SIT KMUTT" class="cvC-mark" />
<span class="cvC-brand-text">School of Information Technology</span>
</div>

</div>

---

# Agenda

- **Part 1 — Attendance** การเช็คชื่อเข้าเรียน
- **Part 2 — Assessment Activity** งานที่มอบหมายและการส่งงาน
- **Part 3 — วิธีการประเมิน** เกณฑ์และขั้นตอนการให้คะแนน
- สรุป + จุดที่คนมักพลาด

<!--
เกริ่นว่า deck นี้เนื้อหาทุกอย่างดึงจาก support.leb2.org จริง มี URL อ้างอิงท้ายสไลด์สุดท้าย
สามารถ pause ถามคำถามได้ตลอดระหว่างทาง ไม่ต้องรอจบหัวข้อ
-->

---
layout: section
---

# Part 1
## Attendance — การเช็คชื่อเข้าเรียน

---

# ภาพรวม Attendance

ฟีเจอร์ **Attendance** ออกแบบมาให้เช็กชื่อนักศึกษาจำนวนมากได้เร็วขึ้น เช็กชื่อได้ 2 วิธี:

1. เช็กชื่อ**ทีละคน**ด้วยตนเอง
2. สร้าง**รหัสตัวอักษร / QR Code** ให้นักศึกษาเช็กชื่อเอง

<div class="pt-6 text-sm opacity-70">
ใครทำได้: เจ้าของห้องเรียน และอาจารย์ผู้สอน
</div>

<!--
ก่อนเข้าเรื่อง ให้ทวนว่าต้องสร้าง "คาบเรียน" (attendance session) ก่อนเสมอ ถึงจะเช็กชื่อได้
-->

---
layout: two-cols
layoutClass: grid-cols-[2fr_3fr] gap-4
---

# Step 1 — สร้างคาบเรียน

เริ่มจากปุ่ม **New** สีเขียวมุมขวาบนของหน้า Attendance เปิดได้ 2 ทาง:

- กดปุ่ม **New** ตรงๆ → สร้างคาบเรียนใหม่ด้วยตนเอง (manual)
- กดลูกศร ▼ ข้างปุ่ม → เลือก **New Attendance from Class Schedule** → สร้างจากตารางสอน

หน้า **All** จะโชว์รายการคาบเรียนทั้งหมด พร้อมสรุปจำนวน On Time / Late / Absent / Leave ของแต่ละคาบ

::right::

![รายการคาบเรียน Attendance พร้อมปุ่ม New](./images/crop/01-attendance-list-nosidebar.png){.two-col-img}

---

<div class="full-img-wrap">

# (ก) สร้างคาบเรียนใหม่ (Manual)

กดปุ่ม **New** ตรงๆ ระบบเปิดกล่อง **New attendance**:

1. เลือก **Date & Time** ที่ต้องการใช้งาน
2. กด **Save**

ใช้กรณีต้องการสร้างคาบเรียนแบบไม่อิงตารางสอนที่ตั้งไว้ล่วงหน้า

<div class="full-img-box">

![กล่อง New attendance เลือก Date & Time แล้ว Save](./images/crop/03-new-modal-zoom.png){.full-img}

</div>
</div>

---

<div class="full-img-wrap">

# (ข) สร้างจากตารางสอน (Class Schedule)

กดลูกศร ▼ ข้างปุ่ม **New** → เลือก **New Attendance from Class Schedule**:

1. เลือก **วันที่เริ่มต้น** — สร้างได้เฉพาะวันที่กำหนดไว้ในตารางสอนเท่านั้น
2. กำหนด**จำนวนครั้ง**ของห้องเรียนที่ต้องการสร้าง
3. กด **Save**

เหมาะกับการสร้างคาบเรียนล่วงหน้าทั้งเทอมทีเดียว

<div class="full-img-box">

![เมนู New Attendance from Class Schedule](./images/crop/02-new-menu-zoom.png){.full-img}

</div>
</div>

<!--
ย้ำว่า 2 วิธีนี้ทำแทนกันได้ ไม่ต้องทำทั้งคู่ — เลือกวิธีเดียวตามที่ถนัด
-->

---
layout: two-cols
layoutClass: grid-cols-[2fr_3fr] gap-4
---

# แบบที่ 1 — เช็กชื่อทีละคน

เลือกวัน-เวลาที่ต้องการเช็กชื่อ แล้วเลือกสถานะของนักศึกษาแต่ละแถวในตารางได้เลย (คลิกทับสถานะเดิมเพื่อแก้ไขได้)

**สถานะ 4 แบบ:** On Time (เขียว) · Late (ส้ม) · Leave (น้ำเงิน) · Absent (แดง)

- เครื่องหมาย**ทึบ** = อาจารย์เป็นคนเช็กให้ (Marked by Teacher)
- เครื่องหมาย**โปร่ง** = นักศึกษาเช็กชื่อเอง (Checked-In by Student)

<div class="text-xs opacity-60 pt-4">ข้อมูลนักศึกษาในภาพเป็นข้อมูลสมมติ</div>

::right::

![ตารางเช็กชื่อรายคน พร้อม legend 4 สถานะ](./images/crop/04-attendance-check-table-nosidebar.png){.two-col-img}

---

<div class="full-img-wrap">

# แบบที่ 2 — สร้างรหัส / QR Code

กดปุ่ม **Create Attendance Code** แล้วตั้งค่าในกล่อง **Create Attendance code**:

1. **Mark as** — กำหนดสถานะและเวลาของแต่ละสถานะ (เช่น On Time ถึงกี่โมง, Late ถึงกี่โมง)
2. **Code will expire in** — กำหนดอายุการใช้งานของรหัส
3. **Type** — เลือก Letters / QR Code / Letters and QR Code
4. กด **Save**

<div class="full-img-box">

![ฟอร์มสร้างรหัสเข้าชั้นเรียน](./images/crop/06-code-form-zoom.png){.full-img}

</div>
</div>

<!--
⚠️ จุดพลาดสำคัญ: ถ้าลืมตั้งเวลาของแต่ละสถานะ นักศึกษาจะเช็กชื่อเป็น On Time ได้ตลอดไม่ว่าจะมาสายแค่ไหน — เน้นย้ำจุดนี้ตอนพูด
-->

---

<div class="full-img-wrap">

# หน้าจอรหัสสำเร็จ

ระบบแสดงรหัสตัวอักษรและ **QR Code** พร้อม countdown **Code will expire in**

- ถ่ายภาพหน้าจอนี้ไปแสดงให้นักศึกษาเช็กชื่อ
- กด **Expire** ได้ทันทีถ้าต้องการปิดรหัสก่อนเวลาหมดอายุ

<div class="text-sm opacity-70 pt-2">
รหัส/QR Code ที่สร้างไว้ ใช้ได้เฉพาะห้องเรียน/section นั้นๆ เท่านั้น — สอนหลาย section ต้องสร้างแยกทุก section
</div>

<div class="full-img-box">

![หน้าจอรหัสและ QR Code พร้อม countdown](./images/crop/07-code-qr-zoom.png){.full-img}

</div>
</div>

---

# การแจ้งลากิจ / ลาป่วย (Apply Leave)

นักศึกษาแจ้งลาเองได้ผ่านปุ่ม **Apply leave** ในฟีเจอร์ Attendance

- กรอกวันเริ่ม-สิ้นสุด เวลา รายละเอียด และแนบไฟล์ได้
- ข้อความจะไปโผล่ในช่อง **Note** ของอาจารย์อัตโนมัติ แม้อาจารย์ยังไม่ได้สร้างคาบเรียนไว้ล่วงหน้าก็ตาม
- ⚠️ **ใช้ได้เฉพาะ Desktop version เท่านั้น** — มือถือยังทำไม่ได้

---
layout: two-cols
layoutClass: grid-cols-[2fr_3fr] gap-4
---

# ดึงรายงาน (Export)

ไปที่แท็บ **Summarized** → กด **Export to Excel**

- ตัวเลขจำนวนครั้งของแต่ละสถานะแสดงเป็นวงเล็บกำกับที่หัวตาราง
- กรองดูเฉพาะสถานะได้ผ่าน **Display All Students** → เลือกสถานะที่ต้องการ

<div class="text-xs opacity-60 pt-4">ข้อมูลนักศึกษาในภาพเป็นข้อมูลสมมติ</div>

::right::

![แท็บ Summarized พร้อมปุ่ม Export to Excel](./images/crop/05-attendance-summarized-nosidebar.png){.two-col-img}

<!--
คะแนน Attendance เชื่อมกับ Score Book ได้ด้วย — เดี๋ยวจะพูดต่อใน Part 3
-->

---
layout: section
---

# Part 2
## Assessment Activity — งานที่มอบหมาย

---

# ภาพรวม Assessment Activity

**"กิจกรรมเพื่อการประเมิน (Assessment Activity)"** คือกิจกรรมที่ให้นักศึกษาส่งงานเข้ามาเพื่อให้อาจารย์ประเมิน/ให้คะแนน ส่งไฟล์ได้ทุกประเภท

**ใครสร้างได้:** เจ้าของห้องเรียน และอาจารย์ผู้สอน

**สร้างได้ 2 ทาง — ต่างกันที่การผูก Learning Outcome:**

| | ผ่าน **Plan** | ผ่าน **Assessment Activity** โดยตรง |
|---|---|---|
| เกณฑ์การประเมิน | ผูกกับ Learning Outcome อัตโนมัติ | ไม่ผูก LO — กำหนดเกณฑ์เองได้อิสระ |
| เหมาะกับ | ติดตามผล LO อย่างเป็นระบบ | ต้องการความยืดหยุ่น |

<div class="text-xs opacity-60 pt-2">กิจกรรมที่สร้างแยกไว้ที่ Assessment Activity ก่อน นำเข้ามาผูกกับ Learning Outcome ภายหลังได้ผ่านหน้า Plan</div>

---
layout: two-cols
layoutClass: grid-cols-[2fr_3fr] gap-4
---

# รายการกิจกรรม (Activity List)

หน้ารวมกิจกรรมทั้งหมดในห้อง มีปุ่ม **New Quiz** และ **New Activity**

คอลัมน์สำคัญ: Title, Publish Date, Due Date, Group/Individual, **Not Submitted**, **Review Pending**, ปุ่ม **Assess**

- ปุ่ม **Assess** พาไปหน้าตรวจงานของนักศึกษาคนแรกในห้องเสมอ
- ไอคอนดาว ★ = กิจกรรมสำคัญ (Important)

<div class="text-sm opacity-70 pt-2">
การส่งงาน (Submission) ดูได้ที่ท้ายหน้ากิจกรรม — กรองตามสถานะ ค้นหารายคน และกด <b>ดาวน์โหลดเอกสารทั้งหมด</b> โหลดไฟล์การบ้านของทุกคนทีเดียวได้
</div>

::right::

![Assessment Activity List พร้อมปุ่ม New Quiz / New Activity](./images/crop/08-activity-list-nosidebar.png){.two-col-img}

---
layout: two-cols
layoutClass: grid-cols-[2fr_3fr] gap-4
---

# สร้างกิจกรรม — ฟอร์มเต็ม

ฟอร์ม **New Assessment Activity**:

1. กรอก **Title** และ **Description**
2. แนบไฟล์ที่ **Attachments** (ถ้ามี)
3. กำหนด **Schedule a Publish Date** และ **Due Date**
4. เลือก **Individual / Group**
5. ตัวเลือกใน **Advanced Settings**: Important, Average score from assigned reviewers, Self-assessment required

<div class="text-xs opacity-60 pt-2">⚠️ ระบบ default Publish Date เป็นวันปัจจุบัน — ถ้าไม่กำหนดจะสร้างกิจกรรมไม่ได้เลย</div>

::right::

![ฟอร์ม New Assessment Activity เต็มหน้า](./images/crop/09-new-form-zoom.png){.two-col-img}

---
layout: two-cols
layoutClass: grid-cols-[2fr_3fr] gap-4
---

# งานเดี่ยว vs งานกลุ่ม

เลือก **Individual / Group** ตอนสร้างกิจกรรม — ขั้นตอนเหมือนกันทุกอย่าง ต่างแค่ตัวเลือกนี้

**งานกลุ่ม:** ทุกคนในกลุ่มได้คะแนนเท่ากัน แยกให้รายบุคคลไม่ได้ ต้องตั้งค่ากลุ่มเพิ่มที่แท็บ **Groups** → **Manage Group**:

- เลือกวิธีสร้างกลุ่ม (สร้างใหม่ / ใช้ซ้ำ / สุ่ม)
- เลือกว่าใครแก้ไขกลุ่มได้ (ทีมผู้สอน หรือสมาชิกทุกคน)
- นักศึกษาที่ยังไม่มีกลุ่มจะอยู่ใน **Not in Group**

<div class="text-xs opacity-60 pt-2">ข้อมูลนักศึกษาในภาพเป็นข้อมูลสมมติ</div>

::right::

![แท็บ Groups พร้อม Manage Group และ Not in Group](./images/crop/10-activity-groups-nosidebar.png){.two-col-img}

---
layout: two-cols
layoutClass: grid-cols-[2fr_3fr] gap-4
---

# เกณฑ์การประเมิน (Criteria)

ที่หน้า Activity detail มีตาราง Criteria พร้อม **Expected Level** และ **Total Score**

- **สร้างเกณฑ์:** กด **New** เหนือตาราง → กำหนดคะแนนและคำอธิบายแต่ละระดับ → ติ๊ก **"คิดคะแนน"** ถ้าต้องการให้เกณฑ์นี้คำนวณเป็นคะแนน
- **นำเข้าเกณฑ์จากกิจกรรมอื่น:** กด **Import** → เลือกกิจกรรมต้นทาง → เลือกเกณฑ์ → บันทึก
- **Download Rubric** — โหลดเกณฑ์ทั้งหมดออกมาเป็นไฟล์

<div class="text-xs opacity-60 pt-2">เกณฑ์ที่มาจาก Course Learning Outcome ของหลักสูตร จะแก้คำอธิบายเกณฑ์ไม่ได้ แก้ได้แค่คำอธิบายระดับความคาดหวัง</div>

::right::

![หน้า Activity detail ตาราง Criteria พร้อมระดับคะแนน 20-100](./images/crop/11-activity-detail-criteria-nosidebar.png){.two-col-img}

<!--
⚠️ จุดพลาดสำคัญ: ถ้านักศึกษาส่งงานแล้ว จะแก้ไข/ลบกิจกรรม หรือแก้ไข/ลบเกณฑ์ไม่ได้อีก — ต้องเช็คเกณฑ์ให้ครบก่อนเปิดให้ส่งงานจริง
-->

---
layout: section
---

# Part 3
## วิธีการประเมิน / การให้คะแนน

---

# แนวคิด Rubric

Learning Outcome ที่ดีต้องบอกได้ว่าผู้เรียนต้องทำอะไรได้ วัดผลอย่างไร และทำได้ระดับไหน — เครื่องมือวัดผลที่ใช้คู่กันคือ **Rubrics** (เกณฑ์ที่แบ่งเป็นระดับ พร้อมคำอธิบายกำกับแต่ละระดับ)

LEB2 รองรับ 2 แบบหลัก:

- **Holistic rubrics** — สร้างในฟีเจอร์ **Plan** ผูกกับ Learning Outcome โดยตรง ระบบ default ที่ระดับ (Level) 3 เป็นระดับที่คาดหวังขั้นต่ำ
- **Analytic rubrics** — เรียกว่า "เกณฑ์การประเมิน" ในหน้า **Assessment Activity** อาจารย์และนักศึกษาเห็นเกณฑ์เดียวกัน ยิ่งคำอธิบายชัดเท่าไหร่ นักศึกษายิ่งรู้จุดที่ต้องพัฒนาโดยไม่ต้องรอถามอาจารย์

---
layout: two-cols
layoutClass: grid-cols-[2fr_3fr] gap-4
---

# หน้าประเมินงาน

กดปุ่ม **Assess** เพื่อเข้าหน้าประเมินงาน — รวมทุกอย่างไว้หน้าเดียว: ดูไฟล์งาน + ให้คะแนน + คอมเมนต์

- ซ้าย: ไฟล์งานที่นักศึกษาส่ง พร้อมปุ่ม **Download**
- ขวา: สถานะการส่ง (On time/Late), **Criteria**, ช่อง **Comments/Feedback to student**

ใช้ **History** ดูงานที่นักศึกษาส่งซ้ำหลายครั้งได้

::right::

![หน้าประเมินงาน Assessment Activity เต็มหน้า](./images/crop/12-assess-page-panel.png){.two-col-img}

---

<div class="full-img-wrap">

# Show Full Rubric + การให้คะแนน

เปิดสวิตช์ **Show Full Rubric** เพื่อดู criteria แต่ละ level ทั้งหมดก่อนให้คะแนน (ช่วยลดความผิดพลาด)

ให้คะแนนได้ 2 ทาง:

- คลิกเลือก**ระดับ (Level)** ที่นักศึกษาทำได้โดยตรง แล้วกด **Score**
- หรือใส่ตัวเลขคะแนน ระบบจะ auto-เลือก Level ที่ตรงกับคะแนนนั้นให้เอง

เขียน **Comments/Feedback to student** ได้ในหน้าเดียวกัน — ข้อความล่าสุดขึ้นบนสุด แก้ไขแล้วจะมีคำว่า "(edit)" กำกับ

<div class="full-img-box">

![เปิด Show Full Rubric เห็นคำอธิบายทุกระดับ](./images/crop/13-full-rubric-wide.png){.full-img}

</div>
</div>

<!--
ใช้ filter ตามสถานะการส่งงานไล่ตรวจทีละคนตามคิวได้ — พูดถึงตอนนี้ก็ได้ถ้ามีเวลา
-->

---

# ยกเลิก / ล้างผลการประเมิน

ให้คะแนนผิด แก้ไขได้:

1. เข้าหน้าประเมินงานของนักศึกษาคนนั้น
2. คลิกปุ่มสีเขียว → ระบบเปิดส่วนเกณฑ์การประเมิน
3. คลิก **"ล้างข้อมูล"** ท้ายเกณฑ์ที่ต้องการยกเลิก → ยืนยัน **"ใช่"**
4. ผลการประเมินจะกลับไปเป็น "รอการประเมิน" ให้ตรวจใหม่ได้

<div class="text-sm opacity-70 pt-4 border-t pt-2">
⚠️ ห้องเรียน OBEM / OBEM Buffer Class ผลประเมินจะถูกส่งเข้าระบบ Avatar ทันที ถ้าล้างข้อมูลหลังส่งเข้า Avatar ไปแล้ว <b>ข้อมูลใน Avatar จะไม่อัปเดตตาม</b> ต้องแก้ในระบบ Avatar เองหรือติดต่อทีมงาน
</div>

---

# ประกาศคะแนน / ซ่อนคะแนน

ที่หน้ากิจกรรม (Assessment Activity):

- กด **"Announce score"** เมื่อประเมินเสร็จแล้ว ต้องการให้นักศึกษาเห็นคะแนน
- กด **"Hide score"** เพื่อซ่อนคะแนนจากนักศึกษาแม้ตรวจแล้ว
- สำหรับ **Quiz**: ไปที่ Settings → Advance Settings → เปิดการประกาศคะแนน → เลือกจังหวะ: หลังตรวจเสร็จทั้งหมด หรือหลังตรวจเสร็จ + พ้นวันสิ้นสุดแบบทดสอบ

---
layout: two-cols
layoutClass: grid-cols-[2fr_3fr] gap-4
---

# Score Book — Summarized by Student

ภาพรวมคะแนนทั้งห้องจากมุมนักศึกษา: รายชื่อ, สถานะการส่งงานรายคน (On time / Late / Not Submitted), คะแนนแต่ละกิจกรรม

กด **"..."** เพื่อตั้งค่าเพิ่มเติม หรือกด **Export** เพื่อดึงคะแนน

<div class="text-xs opacity-60 pt-2">ข้อมูลนักศึกษาในภาพเป็นข้อมูลสมมติ</div>

::right::

![Score Book แท็บ Summarized by Student](./images/crop/14-scorebook-by-student-nosidebar.png){.two-col-img}

---
layout: two-cols
layoutClass: grid-cols-[2fr_3fr] gap-4
---

# Score Book — Summarized by Activity

ภาพรวมคะแนนทั้งห้องจากมุมกิจกรรม: ชื่อกิจกรรม, Due date, คะแนน **Max / Min / Mean** ของห้อง, วันที่คำนวณล่าสุด

สังเกตแถว **Attendance** — นี่คือจุดเชื่อม Attendance ↔ คะแนนจริงเข้าด้วยกัน

::right::

![Score Book แท็บ Summarized by Activity พร้อมแถว Attendance](./images/crop/15-scorebook-by-activity-nosidebar.png){.two-col-img}

---

<div class="full-img-wrap">

# ตั้งค่าเพิ่มเติมจากเมนู "..."

กดปุ่ม **"..."** บนหน้า Score Book จะเห็นเมนู:

- **Add to diary**
- **Assessment Weighting** — กำหนดน้ำหนักคะแนนแต่ละกิจกรรม
- **Attendance** — กำหนดคะแนนสำหรับแต่ละสถานะการเช็กชื่อ
- **Import Score** — นำเข้าไฟล์คะแนนที่ตรวจนอกระบบ

<div class="text-xs opacity-60 pt-1">ข้อมูลนักศึกษาในภาพเป็นข้อมูลสมมติ</div>

<div class="full-img-box">

![เมนู ... บน Score Book: Assessment Weighting, Attendance, Import Score](./images/crop/16-more-menu-zoom.png){.full-img}

</div>
</div>

---

<div class="full-img-wrap">

# Import Score

กด **"..."** → **Import Score** เปิดกล่อง **Import Score**:

1. กด **Download Score Template** เพื่อได้ไฟล์เทมเพลตที่มีรายชื่อ-รหัสนักศึกษาครบ
2. กรอกคะแนนในไฟล์ (.xls / .xlsx)
3. กด **Choose file** เพื่ออัปโหลดกลับเข้าระบบ

<div class="text-sm opacity-70 pt-1">
เหมาะกับกรณีตรวจงานนอกระบบแต่จะมาประกาศคะแนนใน LEB2 — แนะนำให้สร้างเกณฑ์การประเมินครบทุกตัวก่อน แล้วค่อย Export ไปตรวจนอกระบบ เพื่อให้ระบบคำนวณคะแนนตามเกณฑ์ถูกต้องตอนนำกลับเข้ามา
</div>

<div class="text-xs opacity-60">ข้อมูลนักศึกษาในภาพเป็นข้อมูลสมมติ</div>

<div class="full-img-box">

![กล่อง Import Score พร้อม Download Score Template](./images/crop/17-import-score-zoom.png){.full-img}

</div>
</div>

---

# Export คะแนนรวมทั้งระบบ

- **Export คะแนนกิจกรรมเดียว** — ทำได้ทั้งจากหน้า Assessment Activity และหน้า Score Book
- **Export คะแนนทั้งหมดในระบบทีเดียว (แนะนำ)** — ไปที่ **Score Book** → กด **Export** → ได้ไฟล์ Excel รวมทุกกิจกรรม ครบทั้งสถานะการส่งงานและคะแนนแต่ละกิจกรรม

<div class="text-sm opacity-70 pt-6 border-t pt-2">
⚠️ อยาก export คะแนนรวมทุกกิจกรรมทีเดียว ต้องไปที่ <b>Score Book</b> ไม่ใช่หน้า Assessment Activity รายตัว (export จากรายกิจกรรมจะได้แค่กิจกรรมเดียว)
</div>

---
layout: two-cols
layoutClass: grid-cols-[2fr_3fr] gap-4
---

# เชื่อมกับ CLO / PLO

หน้า **Plan** แสดง Learning Outcomes ↔ Assessment Activity ↔ Learning Activity ในตารางเดียว

- สร้างผ่าน Plan → เกณฑ์ผูก LO อัตโนมัติ (เชื่อมกับ Course Learning Outcome ของหลักสูตร / NewACIS)
- สร้างผ่าน Assessment Activity ตรงๆ → ไม่ผูก LO อัตโนมัติ แต่นำเข้าไปผูกทีหลังได้
- ส่วน **"Not Aligned with Learning Outcome"** ท้ายตาราง = กิจกรรมที่ยังไม่ได้ผูกกับ LO ใดเลย

::right::

![หน้า Plan แสดง Learning Outcomes กับ Not Aligned with Learning Outcome](./images/crop/18-plan-lo-alignment-nosidebar.png){.two-col-img}

---
layout: center
class: text-center
---

# สรุปเนื้อหาวันนี้

<div class="mt-4">

**Attendance** — สร้างคาบเรียน → เช็กชื่อทีละคนหรือด้วยรหัส/QR → ดึงรายงาน

**Assessment Activity** — สร้างกิจกรรม (เดี่ยว/กลุ่ม) → ตั้งเกณฑ์ → รับงาน

**การประเมิน** — ให้คะแนนตาม rubric → ประกาศคะแนน → ดูภาพรวมที่ Score Book

</div>

---

# จุดที่คนมักพลาด (รวม)

<div class="grid grid-cols-3 gap-4 text-sm">

<div>

**Attendance**
- ลืมตั้งเวลาแต่ละสถานะตอนสร้างรหัส → เช็กชื่อเป็น On Time ได้ตลอด
- รหัส/QR ใช้ได้เฉพาะ section นั้น — สอนหลาย section ต้องสร้างแยก
- Apply Leave ใช้ได้เฉพาะ Desktop เท่านั้น

</div>

<div>

**Assessment Activity**
- ไม่กำหนด Publish Date จะสร้างกิจกรรมไม่ได้เลย
- นักศึกษาส่งงานหลัง Due date ได้ แต่ถูกตีตรา Late submission
- ส่งงานแล้วแก้ไข/ลบเกณฑ์ไม่ได้อีก — เช็คเกณฑ์ให้ครบก่อนเปิดรับงาน

</div>

<div>

**การประเมิน/คะแนน**
- ไม่ติ๊ก "คิดคะแนน" → เกณฑ์นั้นไม่ถูกรวมเป็นคะแนน
- ล้างผลหลัง sync เข้า Avatar (OBEM) แล้ว ไม่ sync ย้อนกลับอัตโนมัติ
- Export คะแนนรวมทุกกิจกรรม ต้องไปที่ Score Book เท่านั้น

</div>

</div>

<!--
ปิดท้าย recap 9 ข้อนี้แบบเร็วๆ ก่อนเปิดถาม-ตอบ — ถ้าเวลาเหลือน้อยให้เน้น Publish Date default และ ล้างผลหลัง sync Avatar เพราะเจอบ่อยสุด
-->

---
layout: center
class: text-center
---

# แหล่งอ้างอิงเพิ่มเติม

<div class="flex items-center justify-center gap-16 pt-8">

<div class="bg-white p-4 rounded-xl shadow-lg shrink-0">

![QR code ไปยัง support.leb2.org/hc/th](./images/qr-support-leb2.svg){style="width:13rem;height:13rem;display:block;"}

</div>

<div class="text-left">

<div class="font-mono text-lg opacity-80">support.leb2.org/hc/th</div>
<div class="text-sm opacity-60 pt-1">ศูนย์ช่วยเหลือทางการของ LEB2</div>

<div class="text-lg pt-8 space-y-3">
<div class="flex justify-between gap-10"><span>Attendance</span><span class="opacity-60 font-mono">4 บทความ</span></div>
<div class="flex justify-between gap-10"><span>Assessment Activity</span><span class="opacity-60 font-mono">8 บทความ</span></div>
<div class="flex justify-between gap-10"><span>วิธีการประเมิน</span><span class="opacity-60 font-mono">6 บทความ</span></div>
</div>

</div>

</div>

<!--
ให้ผู้ฟังสแกน QR เก็บไว้อ่านบทความอ้างอิงทั้ง 18 บทความต่อทีหลัง (รายชื่อเต็มพร้อมลิงก์อยู่ใน README ของ repo)
-->
