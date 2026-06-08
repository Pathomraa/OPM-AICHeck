# 🚀 คู่มือ Deploy บน GitHub Pages

## วิธีที่ 1: อัปโหลดผ่านเว็บ GitHub (ง่ายที่สุด ไม่ต้องติดตั้งอะไร)

### ขั้นตอนที่ 1 — สมัคร/เข้าสู่ระบบ GitHub
1. ไปที่ **https://github.com**
2. กด **Sign up** (ถ้ายังไม่มีบัญชี) หรือ **Sign in**

---

### ขั้นตอนที่ 2 — สร้าง Repository ใหม่
1. กดปุ่ม **"+"** มุมบนขวา → เลือก **"New repository"**
2. กรอกข้อมูล:
   - **Repository name:** `opm-expense-checker` (หรือชื่ออื่นตามต้องการ)
   - **Description:** ระบบตรวจสอบเอกสารเบิกจ่ายเดินทางไปราชการ สปน.
   - เลือก **Public** ✅ (จำเป็นสำหรับ GitHub Pages ฟรี)
   - ✅ เลือก **"Add a README file"**
3. กด **"Create repository"**

---

### ขั้นตอนที่ 3 — อัปโหลดไฟล์
1. ในหน้า repository ที่สร้างใหม่ กด **"Add file"** → **"Upload files"**
2. ลากไฟล์ต่อไปนี้มาวาง (หรือกด "choose your files"):
   - `index.html`
   - `README.md`
   - `DEPLOY.md`
3. เลื่อนลงมา กรอก Commit message: `เพิ่มระบบตรวจสอบเอกสาร`
4. กด **"Commit changes"**

---

### ขั้นตอนที่ 4 — เปิดใช้งาน GitHub Pages
1. ไปที่ **Settings** (แถบเมนูบน repository)
2. เลื่อนลงหา **"Pages"** ในเมนูซ้าย
3. ใต้ **"Source"** เลือก:
   - Branch: **`main`**
   - Folder: **`/ (root)`**
4. กด **"Save"**
5. รอสักครู่ (1–3 นาที) GitHub จะแสดง URL สีเขียว:
   ```
   ✅ Your site is live at https://<username>.github.io/opm-expense-checker/
   ```

---

### ขั้นตอนที่ 5 — ทดสอบและแชร์
1. คลิก URL ที่ได้เพื่อทดสอบ
2. คัดลอก URL แชร์ให้เพื่อนร่วมงาน ทางไลน์ อีเมล หรือ QR Code

---

## วิธีที่ 2: ใช้ Git Command Line (สำหรับผู้ที่ติดตั้ง Git แล้ว)

```bash
# Clone repository ที่สร้างไว้
git clone https://github.com/<username>/opm-expense-checker.git
cd opm-expense-checker

# วางไฟล์ index.html, README.md, DEPLOY.md ลงในโฟลเดอร์นี้

# อัปโหลดขึ้น GitHub
git add .
git commit -m "เพิ่มระบบตรวจสอบเอกสาร"
git push origin main
```

จากนั้นทำขั้นตอนที่ 4 (เปิด GitHub Pages) เหมือนวิธีที่ 1

---

## 🔄 วิธีอัปเดตระบบ (เมื่อมีการแก้ไข)

1. ไปที่ repository บน GitHub
2. คลิกที่ไฟล์ `index.html`
3. กดปุ่มดินสอ ✏️ (Edit)
4. ลบเนื้อหาเดิมทั้งหมด วางเนื้อหาใหม่
5. กด **"Commit changes"**
6. ระบบจะ deploy อัตโนมัติภายใน 1–2 นาที

---

## ❓ คำถามที่พบบ่อย

**Q: GitHub Pages ฟรีจริงไหม?**
A: ฟรีสำหรับ Public repository ไม่จำกัดผู้เข้าชม

**Q: URL จะเป็นอะไร?**
A: `https://<ชื่อผู้ใช้>.github.io/<ชื่อ-repository>/`  
ตัวอย่าง: `https://opm-admin.github.io/opm-expense-checker/`

**Q: ผู้ใช้ต้องติดตั้งอะไรไหม?**
A: ไม่ต้องติดตั้งอะไรเลย เปิดผ่าน browser ได้ทันที ทั้ง PC, มือถือ, แท็บเล็ต

**Q: ข้อมูลที่อัปโหลดเอกสารจะถูกเก็บไหม?**
A: ไม่มีการเก็บข้อมูลบน server ทุกอย่างทำงานบนเครื่องผู้ใช้ (client-side) ประวัติการตรวจสอบเก็บใน localStorage ของ browser ผู้ใช้เท่านั้น

**Q: แก้ไขไฟล์แล้วทำไม URL ยังไม่อัปเดต?**
A: รอ 1–3 นาที แล้วกด Ctrl+Shift+R (hard refresh) หรือเปิด Incognito Mode

---

## 🛡️ ความปลอดภัย

- ไม่มีการส่งเอกสารต้นฉบับไปเก็บบน server ใดๆ
- Claude API ใช้เฉพาะข้อมูล metadata (ประเภทเอกสาร ยอดเงิน วันที่) ไม่ใช่ภาพเอกสาร
- แนะนำให้ใช้กับเอกสารที่ **ไม่มีข้อมูลลับ/ความมั่นคง**

---

*สอบถามเพิ่มเติม: ผู้ดูแลระบบ สำนักงานปลัดสำนักนายกรัฐมนตรี*
