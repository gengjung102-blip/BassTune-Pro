# BassTune Pro — ไฟล์สำหรับห่อแอพ Android APK บน GitHub

ชุดไฟล์นี้เตรียมพร้อมสำหรับสร้างไฟล์ `.apk` อัตโนมัติด้วย **Capacitor + GitHub Actions** (รองรับ Android 8–15 / Xiaomi HyperOS พร้อมสิทธิ์ไมโครโฟนและ USB Audio Interface)

## ไฟล์ในชุดนี้
- `index.html` — ตัวแอพ BassTune Pro เวอร์ชันล่าสุด (ทำงานออฟไลน์ 100%)
- `icon.png` — ไอคอนแอพขนาด 1024×1024 PNG
- `package.json` — ตั้งค่าแพ็กเกจ Capacitor
- `capacitor.config.json` — ตั้งค่าชื่อแอพ (`BassTune Pro`) และ package ID (`com.basstune.pro`)
- `MainActivity.java` — เปิดสิทธิ์รับเสียงไมโครโฟน/USB Audio ใน WebView, กันหน้าจอดับ และซ่อนแถบสกอร์ลบาร์
- `.github/workflows/build-apk.yml` — สคริปต์สร้างไฟล์ `.apk` อัตโนมัติ + สร้าง Adaptive Icons ครบทุกขนาด

## วิธีอัปโหลดและสร้าง APK
1. สร้าง Repository ใหม่บน GitHub (เช่น `BassTune-Pro`)
2. อัปโหลดไฟล์ทั้งหมดที่อยู่ระดับราก (`index.html`, `icon.png`, `package.json`, `capacitor.config.json`, `MainActivity.java`, `README.md`)
3. หากอัปโหลดจากมือถือ โฟลเดอร์ `.github` มักจะถูกซ่อน ให้กด **Add file → Create new file** บนเว็บ GitHub แล้วตั้งชื่อไฟล์ว่า `.github/workflows/build-apk.yml` จากนั้นคัดลอกเนื้อหาจากไฟล์ `build-apk.yml` มาวางแล้วกด Commit
4. ไปที่แท็บ **Actions** → รอจนเวิร์กโฟลว์ `Build BassTune Pro APK` ขึ้นสีเขียว (ประมาณ 3–5 นาที)
5. กดเข้าไปดาวน์โหลดไฟล์ **`BassTune-Pro-debug-apk`** แตกซิปแล้วติดตั้งลงมือถือได้เลยครับ
