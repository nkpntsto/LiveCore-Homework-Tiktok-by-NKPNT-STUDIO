<div align="center">

  <img src="logo.png" alt="NKPNT-LiveCore Logo" width="150" height="150" />

  <h1>NKPNT-LiveCore</h1>
  <p>
    <strong>โปรแกรมควบคุมไลฟ์สด TikTok Live • แกล้งหน้าจอ • สิริอ่านเม้น AI • OBS Overlay</strong><br/>
    เบา ลื่น ไม่กินสเป็กเครื่อง ไม่ต้องพึ่ง TikFinity เชื่อมต่อ TikTok Live โดยตรง!
  </p>

  <p>
    <a href="https://github.com/NKPNT/NKPNT-LiveCore/releases/latest">
      <img src="https://img.shields.io/github/v/release/NKPNT/NKPNT-LiveCore?style=for-the-badge&color=00d2ff&label=Latest%20Release" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20(64--bit)-3b82f6?style=for-the-badge&logo=windows" alt="Windows" />
    <img src="https://img.shields.io/badge/License-MIT-05ffa1?style=for-the-badge" alt="License" />
  </p>

  <p>
    <a href="https://github.com/NKPNT/NKPNT-LiveCore/releases/latest">
      <strong>⬇️ ดาวน์โหลดตัวติดตั้งเวอร์ชันล่าสุด (Setup.exe)</strong>
    </a>
  </p>

</div>

---

## ✨ ฟีเจอร์เด่นทั้งหมด

- **🔗 เชื่อมต่อ TikTok Live โดยตรง (Direct Connection)**
  - ไม่ต้องเปิดเว็บหรือติดตั้งโปรแกรมเสริมอย่าง TikFinity ใส่แค่ `@username` กดเชื่อมต่อได้ทันที
- **🎁 คลังของขวัญ TikTok ของแท้ครบทุกชิ้น (768+ รายการ)**
  - ช่องเลือกของขวัญแบบ Combobox แสดงรูปของขวัญจริงจาก TikTok และเรียงราคาเหรียญจากน้อยไปมาก
  - มีหน้าต่าง **More... (Gift Explorer)** สำหรับดูของขวัญทั้งหมด, กรองตามช่วงเหรียญ และ **ค้นหาของขวัญด้วยรูปภาพ (Search by Image / Ctrl+V)**
- **⚡ เอฟเฟกต์แกล้งหน้าจอแบบ Dormant Overlay (ไม่กินสเป็กเกม)**
  - **Blackout**: ปิดจอดำสนิท ซ่อนเมาส์ และบล็อกการคลิกตามเวลาที่กำหนด
  - **Image / GIF**: เด้งรูปหรือภาพ GIF ขึ้นหน้าจอพร้อมเสียงประกอบ
  - **Sound**: เล่นเสียงมีม/เสียงแกล้ง
  - **Jumpscare**: ภาพสั่นเต็มหน้าจอพร้อมเสียงเอฟเฟกต์ตกใจ
  - **Windows Fake Update**: จอฟ้าอัปเดต Windows ปลอม — **หากส่งซ้ำจะบวกเวลาเพิ่มเข้าไปทันที!**
  - **ระบบต่อคิวอัตโนมัติ (FIFO Queue)**: ส่งของขวัญมารัวแค่ไหนก็ไม่ทับซ้อน เล่นเรียงคิวให้ครบทุกชิ้น พร้อมปุ่ม **STOP ALL หยุดฉุกเฉิน**
- **🔊 ระบบสิริอ่านเม้น (AI Neural Thai TTS)**
  - เลือกได้ทั้ง **สิริหญิง (Female)** และ **สิริชาย (Male - Niwat Neural)** สำเนียงไทยธรรมชาติเหมือนคนอ่านจริง ฟรี ไม่กระตุก
  - ปรับ **ความเร็ว (Rate)**, **โทนเสียงทุ้ม-แหลม (Pitch)**, **ความดัง (Volume)**, คำนำหน้า (Prefix) และรูปแบบคำพูดได้อิสระ
- **🌐 คลังสื่อออนไลน์ในตัว (Online Media Finder)**
  - ค้นหาเสียงมีมฮิต (MyInstants) และรูปภาพ/GIF (Pixabay & Free Media) กดฟังเสียง/ดูภาพตัวอย่าง และดึงลงโปรแกรมได้ในคลิกเดียว
- **🎥 OBS Browser Source & LAN Control**
  - พื้นหลังโปร่งใส แสดงชื่อผู้ส่ง + รูปของขวัญ + ป้ายบอกว่าของขวัญนั้นสั่งแกล้งทำอะไร และแชทสดลอยบนหน้าจอ
  - สั่งงานข้ามเครื่องในวง LAN หรือ Stream Deck ได้ผ่าน HTTP API พอร์ต `8989`
- **🚀 แจ้งเตือนอัปเดตอัตโนมัติ (GitHub Releases Auto-Check)**
  - เมื่อมีเวอร์ชันใหม่ปล่อยบน GitHub Releases โปรแกรมจะขึ้นแจ้งเตือน **"มีอัปเดตเวอร์ชันใหม่ (vX.X.X)"** พร้อมปุ่มกดดาวน์โหลด `setup.exe` ทันที

---

## 📥 วิธีดาวน์โหลดและติดตั้ง (สำหรับผู้ใช้งานทั่วไป)

1. ไปที่หน้า **[Releases](https://github.com/NKPNT/NKPNT-LiveCore/releases/latest)** ด้านขวาของหน้านี้
2. ดาวน์โหลดไฟล์ **`NKPNT-LiveCore-Setup-x.x.x.exe`** (หรือ `setup.exe`)
3. ดับเบิลคลิกไฟล์ติดตั้งและกด `Next` จนเสร็จสิ้น
4. เปิดโปรแกรม **NKPNT-LiveCore** จากหน้าจอ Desktop ได้เลย *(ต้องเชื่อมต่ออินเทอร์เน็ตขณะใช้งาน)*

> 💡 **การใช้งานข้ามเครื่องในวง LAN (Stream PC / OBS เครื่องที่ 2):**  
> หากต้องการให้เครื่องอื่นในวง LAN เข้าถึงหน้า `/obs` หรือยิง API พอร์ต `8989` ให้เปิด Windows Firewall TCP Port `8989` (หรือรัน `setup_firewall.bat` แบบ Run as Administrator)

---

## 🎥 วิธีเพิ่มแจ้งเตือนเข้า OBS Studio / TikTok Live Studio

1. เปิดโปรแกรม **NKPNT-LiveCore** แล้วกดปุ่ม **"คัดลอกลิงก์"** ตรงแถบ `OBS Overlay: http://192.168.x.x:8989/obs` ด้านบน
2. ใน OBS Studio กด **`+` > `Browser`**
3. วางลิงก์ที่คัดลอกลงในช่อง URL ตั้งขนาด `1920 x 1080` แล้วกด OK (พื้นหลังจะโปร่งใสอัตโนมัติ)

---

## 🌐 คำสั่ง HTTP API (สำหรับ Stream Deck / บอทภายนอก)

| เอฟเฟกต์ | ตัวอย่าง URL |
| :--- | :--- |
| ปิดจอดำ 3 วินาที | `GET http://<LAN-IP>:8989/api/trigger?type=blackout&sec=3` |
| สุ่มรูปขึ้นจอ 4 วินาที | `GET http://<LAN-IP>:8989/api/trigger?type=image&sec=4` |
| สุ่มเสียงแกล้ง | `GET http://<LAN-IP>:8989/api/trigger?type=sound` |
| จัมป์สแกร์ 3 วินาที | `GET http://<LAN-IP>:8989/api/trigger?type=jumpscare&sec=3` |
| จอฟ้าอัปเดต Windows 5 วินาที | `GET http://<LAN-IP>:8989/api/trigger?type=fakeupdate&sec=5` |
| หยุดฉุกเฉินและล้างคิวทั้งหมด | `GET http://<LAN-IP>:8989/api/trigger?type=stop` |

---

## 🛠️ สำหรับผู้พัฒนา: วิธี Build ไฟล์ `setup.exe` และปล่อย Release ใหม่

> สำหรับเจ้าของโปรเจกต์ที่ต้องการอัปโหลดเฉพาะไฟล์ `setup.exe` ขึ้นหน้า GitHub Releases เพื่อให้โปรแกรมของผู้ใช้ทุกคนเด้งแจ้งเตือนอัปเดตอัตโนมัติ:

1. **ตั้งชื่อ GitHub Repository ของคุณ** ในไฟล์ `package.json` ที่บรรทัด `"githubRepo"` (เช่น `"githubRepo": "YourUsername/YourRepoName"`)
2. **เพิ่มเลขเวอร์ชัน** ใน `package.json` เช่น เปลี่ยนจาก `"version": "1.0.0"` เป็น `"version": "1.0.1"`
3. **รันคำสั่ง Build เพื่อสร้างไฟล์ตัวติดตั้ง `setup.exe`:**
   ```powershell
   npm.cmd run build
   ```
   ไฟล์ตัวติดตั้งจะถูกสร้างไว้ในโฟลเดอร์ `dist/NKPNT-LiveCore-Setup-1.0.1.exe`
4. **สร้าง Release ใหม่บน GitHub:**
   - เข้าไปที่แท็บ **Releases** บน GitHub > กด **Draft a new release**
   - ตั้ง **Tag version** ให้ตรงกับเวอร์ชันใหม่ เช่น `v1.0.1`
   - ลากไฟล์ `NKPNT-LiveCore-Setup-1.0.1.exe` (หรือเปลี่ยนชื่อเป็น `setup.exe`) ใส่ในช่อง Assets แล้วกด **Publish release**
5. **เสร็จสมบูรณ์!** เมื่อผู้ใช้งานเปิดโปรแกรม (หรือใช้งานอยู่) โปรแกรมจะตรวจสอบ GitHub API และเด้งหน้าต่างแจ้งเตือน **"มีอัปเดตเวอร์ชันใหม่ (v1.0.1)"** ให้กดดาวน์โหลดได้ทันที

---

## 💻 ความต้องการของระบบ

- **OS**: Windows 10 / Windows 11 (64-bit)
- **CPU / RAM**: ออกแบบมาสำหรับเครื่องสเป็กประหยัด (รองรับแม้แต่ Core i5 Gen 6 / RAM 8GB, ปิด GPU Acceleration เพื่อไม่แย่งการ์ดจอเกม)
- **Network**: จำเป็นต้องเชื่อมต่ออินเทอร์เน็ตขณะใช้งาน

---

<div align="center">
  Made with 💙 by <strong>NKPNT Studio Official</strong>
</div>
