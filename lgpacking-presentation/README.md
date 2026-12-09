# LGPacking Presentation

เว็บสไลด์นำเสนอระบบ LGPacking (เว็บนิ่ง ไม่ต้อง build)

## ไฟล์ในโฟลเดอร์

| ไฟล์ | ใช้ทำอะไร |
|---|---|
| `index.html` | สไลด์นำเสนอ (หน้าแรกของเว็บ) |
| `LG_Packing_Swimlane_Old.html` | แผนภาพระบบงานเดิม (สไลด์ที่ 2) |
| `LG_Packing_Swimlane.html` | แผนภาพระบบงานใหม่ (สไลด์ที่ 3) |
| `LGPacking-3D.html` | แอนิเมชัน 3D ขั้นตอนงาน (สไลด์ที่ 4) |
| `sounds/` | เสียงพูดของระบบที่แอนิเมชัน 3D ใช้ (19 ไฟล์) |
| `vercel.json` | ตั้งค่า Vercel |

ต้องอัปโหลดทุกไฟล์รวมโฟลเดอร์ `sounds/` ด้วย ไม่อย่างนั้นสไลด์ที่ 2–4 หรือเสียงจะไม่ขึ้น

## ขึ้น GitHub

```bash
cd lgpacking-presentation
git init
git add .
git commit -m "LGPacking presentation"
git branch -M main
git remote add origin https://github.com/<ชื่อบัญชี>/lgpacking-presentation.git
git push -u origin main
```

(สร้าง repository เปล่าชื่อ `lgpacking-presentation` บน github.com ก่อน แล้วแทน `<ชื่อบัญชี>`)

## Deploy บน Vercel

1. เข้า vercel.com → **Add New… → Project**
2. เลือก repository `lgpacking-presentation` → **Import**
3. Framework Preset: **Other** · Build Command: เว้นว่าง · Output Directory: เว้นว่าง
4. กด **Deploy** จะได้ลิงก์ เช่น `https://lgpacking-presentation.vercel.app`

ครั้งต่อไปแค่ `git push` Vercel จะ deploy ใหม่ให้เอง

## วิธีใช้สไลด์

- ← / → หรือ Space เปลี่ยนหน้า · F เต็มจอ · ลิงก์ตรงไปหน้าที่ต้องการ: `#s1` ถึง `#s4`
- เสียงในแอนิเมชัน 3D: คลิกที่หน้าเว็บ 1 ครั้งก่อน เบราว์เซอร์จึงเล่นเสียง
- ต้องต่ออินเทอร์เน็ต (ใช้ฟอนต์จาก Google Fonts และ three.js จาก cdnjs)
