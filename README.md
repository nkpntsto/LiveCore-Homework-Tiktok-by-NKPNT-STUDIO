<div align="center">

  <img src="1.png" alt="NKPNT-LiveCore Logo" width="150" height="150" />

  <h1>NKPNT-LiveCore</h1>
  <p>
    <strong>โปรแกรมควบคุมไลฟ์สด TikTok Live • แกล้งหน้าจอ • สิริอ่านเม้น AI • OBS Overlay</strong><br/>
    เบา ลื่น ไม่กินสเป็กเครื่อง ไม่ต้องพึ่ง TikFinity เชื่อมต่อ TikTok Live โดยตรง!
  </p>

  <p>
    <a href="https://github.com/nkpntsto/LiveCore-Homework-Tiktok-by-NKPNT-STUDIO/releases/latest">
      <img src="https://img.shields.io/github/v/release/nkpntsto/LiveCore-Homework-Tiktok-by-NKPNT-STUDIO?style=for-the-badge&color=00d2ff&label=Latest%20Release" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20(64--bit)-3b82f6?style=for-the-badge&logo=windows" alt="Windows" />
    <img src="https://img.shields.io/badge/License-MIT-05ffa1?style=for-the-badge" alt="License" />
  </p>

  <p>
    <a href="https://github.com/nkpntsto/LiveCore-Homework-Tiktok-by-NKPNT-STUDIO/releases/latest">
      <strong>⬇️ ดาวน์โหลดตัวติดตั้งเวอร์ชันล่าสุด (Setup.exe)</strong>
    </a>
  </p>

</div>

---

## ✨ ฟีเจอร์เด่นทั้งหมด (อัปเดตล่าสุด v1.3.4)

- **⚡ Instant Gift Trigger (0ms — ส่งปุ๊บมาปั๊บ!)**:
  - เปลี่ยนระบบจับของขวัญ TikTok Live เป็นโหมดยิงทันทีพร้อม **Delta Streak Tracker** ไม่ต้องรอจบคอมโบ 4 วินาที และไม่ยิงซ้ำ
- **🧱 โหมดไลฟ์เกม Minecraft ครบวงจร**:
  - รองรับตัวแปร `{playername}` ดึงจากช่องตั้งชื่อผู้เล่นในโปรแกรม (เช่น `execute at {playername} run summon minecraft:lightning_bolt ~ ~ ~`)
  - Default Preset ใช้คำสั่งปลั๊กอิน **`/survival`** สั้นและแรง (`tntbox`, `creeper`, `lightning`, `zombie`, `tntrain`, `launch`, `jail`, `heal`, `diamond`, `title`)
  - **ประกาศของขวัญทุกชิ้นเข้าแชทเกม** (`{nickname} ส่ง {gift} จำนวน {s}` แก้ไขเองได้ ไม่ซ้ำกับคำสั่งปลั๊กอิน) และ **ส่งแชทไลฟ์สด TikTok เข้าแชทเกม** (`{nickname}: {comment}`)
  - ปุ่ม **เปิด/ปิด Server รวมในปุ่มเดียว** (เขียว = เปิด / แดง = ปิด) + ปุ่ม **Restart Server** + ปุ่ม **💀 End Task (ปิด Java ค้าง)** + แจ้งเตือนก่อนปิดโปรแกรมหาก Server ยังรันอยู่ (สั่ง `stop` เซฟโลกให้อัตโนมัติ)
  - แผงจัดการ **Whitelist & OP** (เปิด/ปิด, เพิ่ม/ลบรายชื่อ) และ **Raw `server.properties` Editor** แก้ไขได้ครบทุกบรรทัด
  - ช่องคำสั่ง Multi-Line ไม่จำกัด + ดีเลย์รายช่อง (`delay`/`wait`) + ติดตั้ง PaperMC / Java 21–25 / Modrinth & CurseForge Plugin & Datapack อัตโนมัติ
- **🎨 Dual Theme (ฟ้า-ขาว / ฟ้า-ดำ) + Ultra-Low CPU / Zero-GPU (0% GPU)**
  - ลื่นแม้บนคอมสเป็กเก่า i3 Gen 3 / 2-Core เหลือการ์ดจอให้เกมและ OBS เต็ม 100%
- **🌐 เว็บ Portal ซิงค์ GitHub Releases (GitHub CDN ความเร็วสูง)**
  - หน้าเว็บและระบบ Auto-Update ในโปรแกรมดึงเวอร์ชันล่าสุดจาก GitHub Releases โดยตรง โหลดเต็มสปีดผ่าน GitHub CDN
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
  - **⛓️ มินิเกมล็อกหน้าจอด้วยโซ่ & จอฟ้า BSOD (Chain Lock Minigame)** *(ใหม่ใน v1.2.0!)*:
    - แยก **2 โหมดคนละอันชัดเจน**: **⚡ โหมดกดรัวๆ (`chain_mash`)** และ **🎯 โหมดกดให้ตรงจังหวะ (`chain_rhythm`)**
    - ตั้งปุ่มคีย์บอร์ด/คลิกเมาส์เองได้ทุกปุ่ม (มีปุ่มจับปุ่มในตัว), ตั้งจำนวนครั้ง, ความเร็วแถบจังหวะ และตั้งเวลานับถอยหลังหากไม่กดอะไรเลยจะตัดเป็น **จอฟ้า BSOD (ไม่ใช่ Windows Update)** ค้างไว้จนกว่าจะกดปุ่มเริ่มเล่นปลดล็อกโซ่
  - **ระบบต่อคิวอัตโนมัติ (FIFO Queue)**: ส่งของขวัญมารัวแค่ไหนก็ไม่ทับซ้อน เล่นเรียงคิวให้ครบทุกชิ้น พร้อมปุ่ม **STOP ALL หยุดฉุกเฉิน**
- **💾 ระบบ Preset บันทึกการตั้งค่าใน SQL แยกตามบัญชี & แยกโหมดอิสระ** *(ใหม่ใน v1.2.0!)*
  - บันทึก TikTok Username, กฎของขวัญ, มินิเกม, สไตล์ OBS, TTS และกฎเกมแยกเก็บในฐานข้อมูล SQL ของบัญชีคุณ (แยก Preset โหมดทำการบ้านกับโหมดเกมแต่ละเกมออกจากกันไม่ปะปนกัน + บันทึกทับชื่อเดิมได้ไม่สร้างซ้ำ)
  - มี **⭐ Default Starter** พื้นฐานครบทุกเอฟเฟกต์ให้ทุกคนกดโหลดไปใช้งานได้ทันที
- **🎮 โหมดไลฟ์เกม Minecraft ครบวงจร (`Port 25565 / 4433`)** *(ใหม่ใน v1.2.0!)*
  - ติดตั้ง Minecraft Server อัตโนมัติ (PaperMC 1.21.x–26.x + Java 21–25), ลง **Bridge Plugin (`NKPNT-LiveCore-Bridge.jar`) สำเร็จรูปใน 1 คลิก** ไม่ต้อง Build เอง
  - ค้นหา/ลง **Plugin (`.jar`)** และ **Datapack (`.zip`)** จาก **Modrinth** & **CurseForge** ได้โดยตรงในโปรแกรม พร้อมตัวแก้ **`server.properties`** และสลับชื่อโลก (`Sur`, `Diamond`, ฯลฯ) ในตัว
- **🔊 ระบบสิริอ่านเม้น (AI Neural Thai TTS)**
  - เลือกได้ทั้ง **สิริหญิง (Female)** และ **สิริชาย (Male - Niwat Neural)** สำเนียงไทยธรรมชาติเหมือนคนอ่านจริง ฟรี ไม่กระตุก
  - ปรับ **ความเร็ว (Rate)**, **โทนเสียงทุ้ม-แหลม (Pitch)**, **ความดัง (Volume)**, คำนำหน้า (Prefix) และรูปแบบคำพูดได้อิสระ
- **🌐 คลังสื่อออนไลน์ในตัว (Online Media Finder)**
  - ค้นหาเสียงมีมฮิต (MyInstants) และรูปภาพ/GIF (Pixabay & Free Media) กดฟังเสียง/ดูภาพตัวอย่าง และดึงลงโปรแกรมได้ในคลิกเดียว
- **🎥 OBS Browser Source แยกอิสระ 3 หน้า + 5 ธีมสำเร็จรูป + Live Preview + ช่องคัดลอก 1 คลิก**
  - แยกการตั้งค่า **`OBS-Chat`**, **`OBS-Gift` (ป้ายเมนู)** และ **`OBS-GiftSend` (แจ้งเตือนเด้ง)** ออกจากกันโดยสมบูรณ์ พร้อมธีมสำเร็จรูป Default + 5 รูปแบบ (`Cyberpunk`, `Minimal`, `Gaming RGB`, `Pastel`, `Crimson Fire`) และ Live Preview สดๆ
  - สั่งงานข้ามเครื่องในวง LAN หรือ Stream Deck ได้ผ่าน HTTP API พอร์ต `8989` พร้อมปุ่มคัดลอกลิงก์ทุกบรรทัด
- **🚀 อัปเดตและติดตั้งอัตโนมัติใน 1 คลิก (Auto-Download & Silent Install)**
  - เมื่อมีเวอร์ชันใหม่บน GitHub Releases โปรแกรมจะแจ้งเตือนและกดปุ่มเดียวเพื่อ **ดาวน์โหลด → ติดตั้งทับเงียบ → เปิดโปรแกรมเวอร์ชันใหม่ให้อัตโนมัติ** โดยไม่ต้องยุ่งอะไรเลย
- **📖 หน้าคู่มือวิธีการใช้งานในโปรแกรม**
  - อธิบายทุกขั้นตอนละเอียดตั้งแต่เริ่มต้นจนขึ้นไลฟ์จริงทั้งโหมดทำการบ้าน, มินิเกมโซ่, โหมด Minecraft และ OBS Studio

---

## 📥 วิธีดาวน์โหลดและติดตั้ง (สำหรับผู้ใช้งานทั่วไป)

1. ไปที่หน้า **[Releases](https://github.com/nkpntsto/LiveCore-Homework-Tiktok-by-NKPNT-STUDIO/releases/latest)** ด้านขวาของหน้านี้
2. ดาวน์โหลดไฟล์ **`NKPNT-LiveCore-Setup-x.x.x.exe`** (หรือ `setup.exe`)
3. ดับเบิลคลิกไฟล์ติดตั้งและกด `Next` จนเสร็จสิ้น
4. เปิดโปรแกรม **NKPNT-LiveCore** จากหน้าจอ Desktop ได้เลย *(ต้องเชื่อมต่ออินเทอร์เน็ตขณะใช้งาน)*

> 💡 **การใช้งานข้ามเครื่องในวง LAN (Stream PC / OBS เครื่องที่ 2):**  
> หากต้องการให้เครื่องอื่นในวง LAN เข้าถึงหน้า `/obs` หรือยิง API พอร์ต `8989` ให้เปิด Windows Firewall TCP Port `8989` (หรือรัน `setup_firewall.bat` แบบ Run as Administrator)

---

## 🎥 วิธีเพิ่มแจ้งเตือนและเมนูเข้า OBS Studio / TikTok LIVE Studio

ระบบรองรับการแยกหน้า Overlay อิสระ พร้อมแผงปรับแต่งสี, ขนาดตัวอักษร, ความทึบ, มุมโค้ง และหัวข้อแบบเรียลไทม์ในแท็บ **ตั้งค่า OBS & LAN API**:

- **OBS-Chat (แชทสดอย่างเดียว):**
  - OBS Studio: `http://<LAN-IP>:8989/obs-chat`
  - TikTok LIVE Studio (แก้ Invalid URL): `http://<LAN-IP>.nip.io:8989/obs-chat` หรือ `http://localhost:8989/obs-chat`
- **OBS-Gift (ป้ายตารางเมนูอย่างเดียว — บอกว่าส่ง/ทำอะไรแล้วได้อะไร):**
  - OBS Studio: `http://<LAN-IP>:8989/obs-gift`
  - TikTok LIVE Studio (แก้ Invalid URL): `http://<LAN-IP>.nip.io:8989/obs-gift` หรือ `http://localhost:8989/obs-gift`
- **OBS-GiftSend (แจ้งเตือนตอนมีคนส่งของขวัญ/ทำเงื่อนไข — แยกตำแหน่งวางได้อิสระ):**
  - OBS Studio: `http://<LAN-IP>:8989/obs-giftsend`
  - TikTok LIVE Studio (แก้ Invalid URL): `http://<LAN-IP>.nip.io:8989/obs-giftsend` หรือ `http://localhost:8989/obs-giftsend`

---

## 📋 ประวัติการอัปเดต (Changelog)

### `v1.3.4` (Latest — 3D WebGL Games Suite, Isolated GPU Game Runner, Hard Pro/15-Event Lock, 3-Channel Slip Auto-Approve & Support Ticket)
- **🎮 เกม 3D แท้ในตัวโปรแกรมด้วย Three.js WebGL (รื้อสร้างใหม่ 6 เกม 3D สไตล์ WaveGameStream + NKPNT)**:
  - `3D Rock Smash Jar` (โถแก้วทุบหิน 3D + ค้อนยักษ์), `3D Chibi Boxing Ring` (สังเวียนมวย 3D), `3D Sky Block Tower` (ต่อตึก 3D ทะลุอวกาศ), `3D Red vs Blue` (ศึกปราสาท 3D), `3D Turbo Live Race` (แข่งซิ่ง 3D) และ `3D Showtime Wheel` (วงล้อ 3D)
  - ปรับแต่งธีมฉาก (`neon-sky`, `cyber-crimson`, `emerald-matrix`, `royal-violet`), ความเร็วเกม, เวลาต่อรอบ, เป้าหมาย, ความดัง SFX, Ranking Top 5, การ์ดขอบคุณคนส่งของขวัญ และ OBS Mirror Sync (`?obs=1`)
- **⚡ แยกโพรเซส 0% GPU หน้า UI หลัก + GPU เฉพาะตอนเปิดเกม 3D (`main.js`)**:
  - หน้าต่างโปรแกรมหลัก (Dashboard/Overlay) ใช้ **GPU 0%** ตลอดเวลาเพื่อเหลือการ์ดจอให้เกมอื่นเต็ม 100% และเปิด Child Process `D3D11 ANGLE GPU` เฉพาะตอนเปิดเล่นเกม 3D (ปิดเกมแล้วคืน GPU ทันที)
- **🔒 ล็อกสิทธิ์ Pro 29฿/เดือน และโควตา Free Plan 15 Events แบบสมบูรณ์**:
  - เมนูเกม (`NKPNT Games Launcher`) ล็อกเป็นไอคอน 🔒 สีเทากดไม่ได้หากยังไม่เป็น Pro + หน้าจอล็อกกลางเกมเมื่อพยายามเปิดไฟล์/URL เกมโดยตรง (`เกมนี้ต้องเป็น Plan รายเดือน 29 บาทก่อนถึงจะสามารถเล่นได้`)
  - ป้องกันการเพิ่ม Event เกิน 15 รายการทั้งฝั่ง UI และ Server; หากโหลด Preset ที่มีมากกว่า 15 รายการ รายการที่ 16+ จะขึ้นป้าย **`🔒 ไม่ได้อยู่ใน Plan`** ปิดสวิตช์/ปุ่มทดสอบ และไม่ถูกประมวลผล
- **💳 ชำระเงิน 3 ช่องทาง + ตรวจสลิปอัจฉริยะไม่สนคำนำหน้า + ระบบติดต่อแอดมิน (`nkpntsto@gmail.com`)**:
  - รองรับ **กสิกรไทย (`2401116462`)**, **PromptPay (`2401116462`)** และ **TrueMoney Wallet (`0653262911`)** ทั้งในโปรแกรมและเว็บ `/billing`
  - ตัดคำนำหน้าไทย (`นาย`, `คุณ`, `นาง`, `นางสาว`, `น.ส.`) ก่อนเทียบชื่อผู้รับ; **สลิปไม่ซ้ำและผ่านการตรวจสอบเปิดใช้ Pro อัตโนมัติทันที**, ส่วน **สลิปซ้ำ / โควตาตรวจสลิปเต็ม / ชื่อไม่ตรง** ส่งให้แอดมินกดอนุมัติผ่าน Discord ทันที
  - เพิ่มแท็บ/ฟอร์ม **ติดต่อแอดมิน** ในโปรแกรม, หน้าแรกเว็บ, และ `/billing` ส่งอีเมลตรงถึง **`nkpntsto@gmail.com`** พร้อม Discord Webhook (ล็อก Email อัตโนมัติเมื่อ Login แล้ว + เลือกประเภท บัค/เพิ่มรายการ/การเงิน/อื่นๆ + แนบรูปหลักฐานได้)
- **🔒 บังคับเวอร์ชันขั้นต่ำ (`MIN_APP_VERSION >= 1.3.4`)**: ป้องกันการใช้งานเวอร์ชันต่ำกว่า `1.3.4`

### `v1.3.3` (Pro Plan 29฿/เดือน, Mobile-to-PC Slip, Discord 1-Click Approve, 15-Event Default Presets & Minimum Version Gate)
- **👑 ระบบสมาชิก NKPNT-LiveCore Pro (29 บาท / 30 วัน) ซื้อได้ทั้งในโปรแกรมและหน้าเว็บ `/billing`**:
  - **Free Plan**: สร้าง Event ได้สูงสุด **15 อัน**, **สิริอ่านเม้น AI TTS ฟรี 20 คอมเม้น/วัน** (รีเซ็ตเที่ยงคืนเวลาไทย)
  - **Pro Plan (29฿/เดือน)**: ปลดล็อก Event **ไม่จำกัด**, สิริอ่านเม้น **ไม่จำกัดต่อวัน**, และเปิดเล่นเกมไลฟ์สด **NKPNT Games Launcher** ครบทุกเกม
  - **PromptPay QR + สแกน QR แนบสลิปจากมือถือส่งเข้าคอม + Redeem Code**: สร้าง PromptPay QR มาตรฐาน (`promptpay-qr`), สแกน QR จากมือถือแนบสลิปส่งเข้าหน้าต่างโปรแกรม/เว็บคอมได้โดยตรงไม่ต้องย้ายไฟล์, กันสลิปซ้ำด้วย SHA-256 + SlipOK, แจ้งเตือนลง **Discord Webhook พร้อมรูปสลิปและปุ่มกดอนุมัติ/ปฏิเสธใน 1 คลิก** + หน้า `/admin` อนุมัติและสร้าง Redeem Code
  - **SuperAdmin Auto-Unlock**: ล็อกอินด้วยอีเมลแอดมิน (`ADMIN_EMAILS` / ตาราง `admins`) ขึ้นป้าย **SuperAdmin** และปลดล็อกทุกฟีเจอร์อัตโนมัติ
- **⭐ อัปเกรด Default Starter Preset จัดเต็มทุกโหมด (12–15 Events)**:
  - โหมดทำการบ้าน **15 Events**, โหมด Minecraft **15 Events** (พร้อมเสียง SFX), และโหมด Games Launcher เกมละ **12 Events** ครบทั้ง 4 เกม (รวม 48 Events + 12 ช่องวงล้อ)
- **🔒 ระบบบังคับเวอร์ชันขั้นต่ำ (`MIN_APP_VERSION >= 1.3.3`)**:
  - ตรวจสอบเวอร์ชันฝั่ง `auth-server` ทุกคำขอและการล็อกอิน (ทั้ง Email/Password และ Google OAuth) **ป้องกันไม่ให้เวอร์ชันเก่ากว่าที่กำหนด (รวมถึงไฟล์เก่าบน GitHub) เข้าใช้งานโปรแกรมได้** และแสดงหน้าจอบังคับอัปเดต 1 คลิก

### `v1.3.2` (UI/UX Pro Max Studio Redesign, Collapsible Sidebar, Dark-Mode Installer & GitHub Auto-Update Fix)
- **🎨 ยกระดับ UX/UI ตามมาตรฐาน UI/UX Pro Max (Zero-GPU Safe)**:
  - ปรับปรุงระบบฟอนต์เพิ่ม **`Chakra Petch`** สำหรับหัวข้อหลัก/KPI (`tabular-nums`), เพิ่ม **WCAG AA Keyboard Focus Ring (`:focus-visible`)** และรองรับ `prefers-reduced-motion` ทั้งธีมมืดและธีมสว่าง
  - จัดระเบียบแถบเมนูด้านข้างเป็น **4 หมวดพับ/กางได้** (`STUDIO`, `LIVE`, `CONNECT`, `SYSTEM`) พร้อมปุ่ม **เปิด-ปิด Sidebar** บน Top Header และคีย์ลัด **`Ctrl + B`** (จำสถานะอัตโนมัติ + รองรับโหมด Slide-over Drawer เมื่อย่อหน้าต่าง)
- **🖱️ แก้ไขปุ่มสลับโหมดการทำงาน (`การบ้าน` / `MC` / `เกม`) ให้กดติด 100% ทุกครั้ง**:
  - เปลี่ยนจาก `<a>` เป็น `<button>` + ปิด `-webkit-user-drag` ป้องกันอาการเมาส์ขยับแล้วลากลิงก์ใน Electron และเพิ่ม `Cache-Control: no-store` พร้อม cache-busting ทุกครั้งที่สลับโหมด
- **🚀 แก้ไขระบบตรวจสอบอัปเดต GitHub Releases ไม่แจ้งเตือนเวอร์ชันใหม่**:
  - เปลี่ยน `/api/check-update` ให้ตรวจสอบทั้ง **GitHub Releases (`/releases?per_page=10`)** และ **Portal** พร้อมกัน (`Promise.allSettled`) แล้วเลือกเวอร์ชันที่ใหม่ที่สุดเสมอ พร้อมระบบ Fallback อ่าน Redirect Header จาก `github.com/<repo>/releases/latest` เพื่อหลบ GitHub API Rate Limit และเชื่อมปุ่มตรวจสอบอัปเดตเข้ากับหน้าต่างติดตั้ง 1 คลิก
- **🖤 ตัวติดตั้ง & ถอนการติดตั้งโหมดมืดโฉมใหม่ (Dark-Mode NSIS Installer & Uninstaller)**:
  - ออกแบบหน้าจอ **Install / Uninstall** ธีมมืด **Obsidian Navy (`#0B1220`) + Sky Cyan (`#38BDF8`)** พร้อมแถบ Title Bar มืดสำหรับ Windows 10/11 (`DwmSetWindowAttribute`), ภาพ Sidebar โลโก้ NKPNT-LiveCore และแถบโหลดแบบ Smooth

### `v1.3.1` (Minecraft Gift SFX, Blackout/FakeUpdate Audio & Dedicated Chain-Lock Sound)
- **🔊 เสียงประกอบของขวัญโหมด Minecraft (SFX)**:
  - เพิ่มช่องเลือกเสียงจากคลังเสียงในฟอร์มตั้งกฎ Minecraft (รองรับ `🔇 ไม่เล่นเสียง`, `🎲 สุ่มเสียงจากคลังเสียง`, หรือเลือกไฟล์เสียงเฉพาะของแต่ละกฎ) พร้อมแถบปรับ **ความดัง (`10%–100%`)** และปุ่ม **▶ ฟัง** ตัวอย่างเสียงทันที
  - เล่นเสียงเรียลไทม์ผ่าน `mc-play-sound` โดย**ไม่ดึงโฟกัสออกจากเกม Minecraft**, รองรับการเล่นเสียงซ้อนกันเมื่อคนดูรัวของขวัญ, และรองรับ **กฎเล่นเสียงอย่างเดียว** (ไม่ต้องใส่คำสั่งในเกมก็บันทึกได้)
- **🖥️ จอดำ (`blackout`) และจอฟ้า (`fakeupdate`) เล่นเสียงได้ครบ**:
  - เพิ่มตัวเลือก `🔇 ไม่เล่นเสียง (ปิดเสียง)` ในช่องเลือกไฟล์เสียงโหมดทำการบ้าน และปรับให้ `blackout` / `fakeupdate` เล่นเสียงได้ทั้งแบบสุ่มอัตโนมัติ (Random) หรือไฟล์เสียงเฉพาะที่เลือก
- **⛓️ เสียงล็อกโซ่เฉพาะตัวสำหรับโหมดล็อกหน้าจอ (`chain_mash` & `chain_rhythm`)**:
  - เพิ่ม Built-in Web Audio SFX สำหรับโหมดล็อกหน้าจอโดยเฉพาะ (เสียงล็อกโซ่/กุญแจเหล็ก, เสียงกระทบโซ่เมื่อกดรัวหรือตรงจังหวะ, เสียงพลาด, เสียงจอฟ้าเมื่อหมดเวลา, และเสียงทำลายโซ่ปลดล็อก) พร้อมล็อกช่องเลือกเสียงไม่ให้ใส่เสียงอื่นทับ

### `v1.3.0` (NKPNT Games Launcher 9:16, Live OBS Mirror Sync & Anti-Alt+F4 Prank Lock)
- **🕹️ เปิดตัว NKPNT Games Launcher (เกมในตัวโปรแกรม — โหมดที่ 3 คู่กับ ทำการบ้าน & Minecraft)**:
  - เพิ่มการ์ดเลือกโหมด **NKPNT Games Launcher** บนหน้า `/mode` และปุ่มสลับ 3 โหมดบน Sidebar (`📚 การบ้าน` | `⛏️ MC` | `🕹️ เกม`)
  - มาพร้อม **4 เกมไลฟ์สดในตัวโปรแกรม** เชื่อม TikTok Live อัตโนมัติ (ไลก์/แชท/ของขวัญ/กดติดตาม) พร้อมเสียงเอฟเฟกต์ในตัว:
    - **⚔️ TikTok Boss Raid (บอสบุกไลฟ์)** — คนดูช่วยกันตีบอสยักษ์, มีเลเวลบอส, ตัวเลขดาเมจ/คริติคอล, คอมโบ และตาราง Top 5 MVP
    - **🏁 TikTok Live Race (แข่งวิ่งไลฟ์สด)** — พิมพ์แชท/ส่งของขวัญพุ่งไนโตร วาร์ป หรือแช่แข็งคู่แข่ง แข่งเข้าเส้นชัย
    - **🧱 Neon Brick Breaker Live (ทุบบล็อกป่วนไลฟ์)** — สตรีมเมอร์คุมไม้ตี ส่วนคนดูส่งของขวัญเสกลูกบอลเพิ่ม ขยาย/หดไม้ตี หรือเพิ่มชีวิต
    - **🎡 Lucky Wheel Gacha Live (วงล้อสุ่มลงโทษ)** — วงล้อฟิสิกส์ลื่นๆ แก้ไขข้อความแต่ละช่องได้เอง หมุนอัตโนมัติเมื่อมีของขวัญหรือสั่งหมุนจากโปรแกรม
- **📱 หน้าต่างเกมแยกขนาดเริ่มต้น 9:16 + ตั้งค่าในหน้าโปรแกรมหลัก + ซิงก์ OBS สด 100%**:
  - กดปุ่ม **▶ เล่น (9:16)** จะเปิดหน้าต่างเกมแยกออกมาเองในขนาด **9:16 (`450×800`)** คลีนๆ พร้อมไลฟ์ (ลากย่อ-ขยายเองได้อิสระ หรือกดปุ่มลัดเปลี่ยนขนาด `360×640`, `450×800`, `540×960`, `960×540`)
  - ปุ่ม **⚙ ตั้งค่า** อยู่ข้างปุ่มเล่นในหน้า Dashboard ใช้ **TikTok Gift Combobox + More... (Gift Explorer)** และตารางเพิ่ม/แก้ไข/เปิด-ปิด/ทดสอบ/ลบ เหมือนโหมดทำการบ้านทุกประการ บันทึกลง `config.json` และอัปเดตเข้าหน้าต่างเกมสดทันที
  - **OBS Real-Time Mirror Sync (`http://localhost:8989/game/<slug>?obs=1`)**: ซิงก์ภาพ ตำแหน่ง เลือดบอส ไม้ตี ลูกบอล วงล้อ และแจ้งเตือนจากหน้าต่างเกมเข้า OBS แบบเรียลไทม์ (~22fps)
- **🔒 ล็อกหน้าต่างแกล้งโหมดทำการบ้านไม่ให้กด `Alt + F4` ปิดหนีได้ (Anti-Escape Kiosk Lock)**:
  - ปิดกั้น `Alt + F4`, `Ctrl + W`, `Alt + Tab`, `Esc`, `F11`, ปุ่ม Windows และคีย์บอร์ดทั้งหมดในโหมด **Fake Update / Blackout / Jumpscare** ด้วย Electron Kiosk Mode + `before-input-event` + Focus Lock (ส่วนมินิเกมโซ่บล็อกเฉพาะปุ่มปิดหนี แต่ยังกดปลดล็อกเล่นเกมได้ปกติ)

### `v1.2.6` (Visible Updater Progress Bar, Clean `tellraw` Chat/Gift Relay & Auto `execute at`)
- **📊 หน้าต่างแถบ Loading กำลังติดตั้งอัปเดต (Visible Auto-Updater Window)**:
  - เพิ่มหน้าต่าง WinForms ธีมสีกรม-ฟ้าพร้อม **แถบ Marquee Loading เคลื่อนไหวชัดเจน** แสดงสถานะตลอดช่วงติดตั้งหลังกด Yes (ไม่หายไปติดตั้งแบบลับๆ แล้ว) พร้อมเปิดโปรแกรมเวอร์ชันใหม่อัตโนมัติเมื่อเสร็จ
- **💬 แสดงแชทไลฟ์ & ของขวัญในเกมด้วย `tellraw @a` + ลบข้อความ `เสก...` ซ้ำในปลั๊กอิน**:
  - คอมไพล์ `NKPNT-LiveCore-Bridge.jar` ใหม่: ลบข้อความ `{nickname} เสก ...` ออกทั้งหมด, แก้ `tntbox`/`tntrain` ให้รองรับ PaperMC 1.21–26.x (`EntityType.TNT`), และแก้ `/survival lightning` ให้มี Fallback `execute at <player> run summon minecraft:lightning_bolt ~ ~ ~`
  - ของขวัญทุกชิ้นแสดงในแชทเกมเป็น **`{nickname} ส่ง {gift} จำนวน {s}x`** (แก้ไขเองได้) และแชทไลฟ์สดแสดงเป็น **`{nickname}: ข้อความแชท`** ด้วย `tellraw @a` แบบไม่มี `[Server]` นำหน้า
- **🧭 Auto `execute at {playername} run` + อัปเดต ⭐ Default Starter Preset (Minecraft)**:
  - เติม `execute at {playername} run` อัตโนมัติให้กับคำสั่งอิงตำแหน่ง (`summon`, `setblock`, `fill`, `particle`) โดยไม่กระทบคำสั่ง `give`, `effect`, `tp`, `survival` พร้อมอัปเดต Default Starter Preset ของโหมด Minecraft ให้ใช้ `/survival` และ `execute at {playername}` ครบชุด

### `v1.2.5` (Safe Server Exit Guard, End Task Button & In-Game Chat/Gift Relay)
- **🛡️ แจ้งเตือนก่อนปิดโปรแกรมเมื่อ Minecraft Server รันอยู่ + สั่ง `stop` เซฟโลกอัตโนมัติ**:
  - แก้ไข API `/api/minecraft/status` ให้ทำงานร่วมกับ Electron Close Guard ได้ 100%: หากกดปิดโปรแกรม (X) ขณะ Server เปิดอยู่ จะเด้งถามยืนยัน กด **ตกลง** จะสั่ง `stop` เซฟโลกและปิด Server ให้ก่อนปิดโปรแกรม กด **ยกเลิก** จะไม่ปิดโปรแกรม
- **💀 ปุ่ม `End Task (ปิดค้าง)` ในหน้าควบคุม Server**:
  - เพิ่มปุ่มกดยืนยัน 2 ครั้งสำหรับบังคับปิดโปรเซส `java.exe` ที่ค้างอยู่ในพื้นหลังทันที (ไม่ต้องเปิด Task Manager เอง)
- **💬 ประกาศของขวัญทุกชิ้นเข้าแชทเกม + ส่งแชทไลฟ์สด TikTok เข้าแชทเกม Minecraft**:
  - ประกาศของขวัญทุกชิ้นเข้าแชทเกมอัตโนมัติ (ค่าเริ่มต้น `{nickname} ส่ง {gift} จำนวน {s}` แก้ไขข้อความเองได้) และไม่ประกาศซ้ำหากกฎนั้นใช้คำสั่งปลั๊กอิน `/survival` หรือ `/livecore` อยู่แล้ว
  - ส่งข้อความคอมเมนต์จากไลฟ์ TikTok เข้าแชทเกมแบบเรียลไทม์ (`{nickname}: {comment}` เปิด/ปิดและแก้ไขรูปแบบได้)

### `v1.2.4` (Instant 0ms Gift Trigger, `{playername}`, Whitelist/OP & GitHub CDN Sync)
- **⚡ Instant Gift Trigger (0ms — ส่งปุ๊บทำงานปั๊บ แก้ดีเลย์ 4 วินาที)**:
  - เปลี่ยนโหมดเริ่มต้นเป็น `immediate` พร้อม **Delta Streak Tracker** ยิงเอฟเฟกต์/คำสั่งทันทีที่ของขวัญเด้ง ไม่ต้องรอจบคอมโบ 4 วินาทีและไม่ยิงซ้ำ
- **🧱 Minecraft `{playername}` + Default Preset แบบ Plugin `/survival` + รวมปุ่ม เปิด/ปิด + Restart Server**:
  - เพิ่มช่องกรอกชื่อผู้เล่นในเกม (`{playername}`) ใช้ได้กับคำสั่งอย่าง `execute at {playername} run summon minecraft:lightning_bolt ~ ~ ~`
  - เปลี่ยน Default Preset ของ Minecraft ให้ใช้คำสั่งปลั๊กอิน `/survival` สั้นและแรง (`tntbox`, `creeper`, `lightning`, `zombie`, `tntrain`, `launch`)
  - รวมปุ่ม เปิด/ปิด Server เป็นปุ่มเดียว (เขียว = เปิด / แดง = ปิด) พร้อมปุ่ม **Restart Server**, เปิด **Raw `server.properties` Editor** เต็มไฟล์, และเพิ่มแผง **Whitelist & OP Manager** (เปิด/ปิด, เพิ่ม/ลบรายชื่อ)
- **🌐 เว็บ Portal ซิงค์ตรงจาก GitHub Releases (GitHub CDN ความเร็วสูง)**:
  - หน้าเว็บและหน้า `/admin` ซิงค์เวอร์ชันล่าสุดจาก GitHub Releases โดยตรง พร้อมปุ่ม **ดูเวอร์ชันเก่าทั้งหมดบน GitHub ↗** และปุ่ม **ซิงค์จาก GitHub ทันที**

### `v1.2.3` (Official Web Portal Auto-Update & Markdown Changelog)
- **🚀 เชื่อมต่อระบบตรวจสอบอัปเดต (Auto-Updater) กับ Official Web Portal**:
  - รองรับการตรวจสอบอัปเดตและดาวน์โหลดติดตั้งอัตโนมัติ (1-Click Silent Install `/S`) พร้อมแสดงผล Changelog แบบ **GitHub-style Markdown** (`#`, `##`, `###`, `---`, `**bold**`, `` `code` ``)

### `v1.2.2` (Dual Theme ฟ้า-ขาว/ฟ้า-ดำ, Unlimited MC Commands, Goal Bar & Ultra-Low CPU)
- **🎨 ระบบสลับ 2 ธีม (ฟ้า-ขาว / ฟ้า-ดำ) + Tailwind CSS แบบ Offline-Safe 100%**:
  - เพิ่มปุ่มสลับธีม **☀️ โหมดสว่าง (ฟ้า-ขาว)** และ **🌙 โหมดมืด (ฟ้า-ดำ)** ใช้งานได้ทั้งหน้า Login, หน้าเลือกโหมด และ Dashboard (จำค่าในเครื่อง ใช้งานออฟไลน์ได้ไม่พึ่ง CDN)
- **⚡ Ultra-Low CPU / Zero-GPU Optimization (ลื่นบน i3 Gen 3 / 2-Core)**:
  - ใช้ GPU 0% เหลือให้เกมเต็ม 100%, แก้บั๊ก software-rasterizer, ย่อหน้าต่าง Overlay เหลือ `1×1 px` ตอน Idle, ตัด CSS Blur/Shadow หนักๆ, ตัด JSON 200KB ซ้ำใน Socket.IO, Lazy-Load โหมดเกม และแก้รูปของขวัญ TikTok CDN กระพริบด้วย `no-referrer` + Hash Map `O(1)`
- **🧱 ระบบ Minecraft Multi-Line Commands ไม่จำกัด + ดีเลย์รายช่อง + คำสั่งปลั๊กอิน `/survival`**:
  - ช่อง Command `<textarea>` ใหญ่เขียนได้หลายบรรทัดต่อกัน เพิ่มช่อง `#1, #2, #3...` ได้ไม่จำกัด พร้อมตั้ง **ดีเลย์ก่อนรัน (ms)** แยกแต่ละช่อง หรือพิมพ์ `delay 1500` / `wait 2s` คั่นกลางบรรทัด, Repetition, Interval และ Gift Multiplier
  - อัปเกรดและคอมไพล์ `NKPNT-LiveCore-Bridge.jar` ใหม่รองรับ `/survival` & `/livecore` 11 คำสั่ง (`tntbox`, `tntrain`, `creeper`, `zombie`, `mob`, `lightning`, `launch`, `jail`, `heal`, `diamond`, `title`)
- **🏆 สถิติรอบไลฟ์ & Top Gifters + 🎯 แถบเป้าหมาย (`/obs-goal`) + ⏸️ ปุ่มพักเอฟเฟกต์ + 🎞️ ป้าย `/obs-gift` เลื่อนขึ้นนุ่มนวล**:
  - แสดงเหรียญรวม, ของขวัญ, ไลก์, ผู้ติดตาม และ Top Gifters สดๆ, เพิ่มหน้า OBS แถบเป้าหมาย `/obs-goal`, ปุ่มพักเอฟเฟกต์ชั่วคราวโดยไม่ตัด Live, และป้าย `/obs-gift` แสดงพอดี 5 รายการพร้อมเลื่อนขึ้นอัตโนมัติไร้รอยต่อไม่กระพริบเมื่อมี 6 รายการขึ้นไป

### `v1.2.1` (Scrollable Sidebar & Dedicated Gift Pages)
- **แก้ไข Sidebar เลื่อนขึ้น-ลงได้ลื่นไหล**: เพิ่ม Scrollbar ให้รายการเมนูใน Sidebar และปักหมุดส่วนหัว + แถบโปรไฟล์/ปุ่ม `STOP ALL` ไว้ด้านล่างเสมอ ไม่ล้นจอเมื่อเมนูยาว
- **แยกหน้าตั้งค่าของขวัญออกมาเป็นหน้าของมันเองทั้ง 2 โหมด**:
  - โหมดไลฟ์ทำการบ้าน: แยก **`🎁 ตั้งค่าของขวัญ (Gift Rules)`** กับ **`⛓️ มินิเกมโซ่ & ทดสอบแกล้ง`** เป็นคนละแท็บ
  - โหมดไลฟ์เกม Minecraft: แยก **`🧱 Minecraft Server & ปลั๊กอิน`** กับ **`🎁 ตั้งค่าของขวัญ (Minecraft)`** เป็นคนละแท็บ

### `v1.2.0` (Mode Switcher, Minecraft All-in-One, Chain Lock Minigame & SQL Presets)
- **หน้าเลือกโหมดหลัง Login (`/mode`) & ปุ่มสลับโหมดบน Sidebar**:
  - เลือกระหว่าง **📚 โหมดไลฟ์ทำการบ้าน/แกล้งหน้าจอ** และ **🎮 โหมดไลฟ์เกม (Minecraft)** สลับโหมดได้ทันทีโดยไม่ต้องรีสตาร์ทโปรแกรม
- **⛓️ มินิเกมล็อกหน้าจอด้วยโซ่ + จอฟ้า BSOD (Chain Lock Minigame)**:
  - แยก 2 โหมดคนละอัน: **⚡ โหมดกดรัวๆ (`chain_mash`)** และ **🎯 โหมดกดตรงจังหวะ (`chain_rhythm`)** ตั้งปุ่มคีย์บอร์ด/คลิกเมาส์เองได้ทุกปุ่ม + จำนวนครั้ง + ความเร็วแถบ + ความกว้างโซนสีเขียว
  - ตั้งเวลานับถอยหลังหากไม่กดอะไรเลยจะตัดเข้า **จอฟ้า Custom BSOD (ไม่ใช่ Windows Update)** ค้างไว้จนกว่าจะกดปุ่มเริ่มเล่นเพื่อกลับมาปลดล็อกโซ่
- **💾 ระบบบันทึก Preset ใน SQL แยกตามบัญชี & แยกโหมด/เกมอิสระ**:
  - ตาราง `user_presets` บน `auth-server` แยก Preset โหมดทำการบ้านกับเกมแต่ละเกมออกจากกัน (ไม่เขียนทับกัน), บันทึกทับชื่อเดิมได้ไม่ซ้ำ, ปุ่มลบแบบกดยืนยัน 2 ครั้งในตัว, เด้งให้เลือก Preset ทันทีตอนเข้าแอป, และมี **⭐ Default Starter** พื้นฐานครบทุกเอฟเฟกต์พร้อมใช้ทันที
- **🎮 โหมดไลฟ์เกม Minecraft ครบวงจร (`Port 25565 / 4433`)**:
  - ตัวติดตั้ง Server อัตโนมัติ (PaperMC 1.21.x–26.x + Java 21–25 Portable), **ปุ่มลง Bridge Plugin (`NKPNT-LiveCore-Bridge.jar`) สำเร็จรูป 1 คลิก** ไม่ต้อง Build เอง
  - ค้นหาและลง **Plugin (`.jar`)** และ **Datapack (`.zip`)** จาก **Modrinth** และ **CurseForge** ได้โดยตรงในโปรแกรม + ตัวจัดการ Datapack แยกตามโลก
  - ตัวแก้ไข **`server.properties`** (โหมดฟอร์ม + Raw Editor) และตัวสลับชื่อ World ด่วน (`Sur`, `Diamond`, `Hardcore`, `Minigame`, `world`)
  - เชื่อม TikTok Live เข้าคำสั่งในเกมครบ 5 Trigger (`gift`, `chat`, `follow`, `like_user`, `like_global`) พร้อม Gift Combobox/Explorer
- **🎨 แยกตั้งค่า `OBS-Gift` & `OBS-GiftSend` + ธีม Default & 5 รูปแบบ + Live Preview + ปุ่มคัดลอก 1 คลิก**:
  - แยกการปรับแต่งป้ายเมนู (`/obs-gift`) กับแจ้งเตือนเด้ง (`/obs-giftsend`) อิสระจากกัน มีธีมสำเร็จรูป 6 แบบพร้อม Live Preview สด และปุ่มคัดลอกลิงก์ OBS/LAN API ทุกบรรทัด
- **🚀 ระบบอัปเดตอัตโนมัติใน 1 คลิก + 📖 หน้าคู่มือวิธีการใช้งานละเอียด**:
  - กดอัปเดตครั้งเดียวโปรแกรมจะดาวน์โหลด `.exe`, ติดตั้งเงียบ (`/S`) และเปิดตัวเองใหม่ให้อัตโนมัติ พร้อมเพิ่มแท็บ **วิธีการใช้งาน (คู่มือละเอียด)** ครบทุกขั้นตอนในโปรแกรม

### `v1.1.0` (Major Security & Account Update)
- **ระบบบัญชีผู้ใช้เต็มรูปแบบ (Auth Server + Google OAuth 2.0 + MySQL/MariaDB)**:
  - รองรับการสมัครสมาชิก/เข้าสู่ระบบทั้งแบบกรอกเอง และ **Google Login** (Google Login เข้าใช้งานได้ทันทีโดยไม่ต้องกรอกรหัสยืนยันอีเมล)
- **ระบบรหัสยืนยันตัวตนทางอีเมล (Alphanumeric 8 หลัก — อักษรอังกฤษผสมตัวเลข เช่น `A8K4-M9P2`)**:
  - บังคับยืนยันรหัสอักษรอังกฤษ+ตัวเลขทางอีเมลเมื่อสมัครสมาชิกเอง, เข้าสู่ระบบเองทุกครั้ง (2FA), เปลี่ยนอีเมล และเปลี่ยนรหัสผ่าน
- **หน้าจัดการโปรไฟล์บัญชีผู้ใช้ (คลิกที่โปรไฟล์ใน Sidebar)**:
  - เปลี่ยนชื่อ-นามสกุล, แก้ไข Username, เปลี่ยนรหัสผ่าน (ต้องกรอกรหัสปัจจุบัน + Confirm + รหัสยืนยันทางอีเมล)
  - **เปลี่ยนรูปโปรไฟล์ / ลบรูป / ลบบัญชีถาวร**: ย่อขนาดและบีบอัดเป็น 256×256px WebP อัตโนมัติ เก็บบน `auth-server` และ **ลบไฟล์รูปเก่าออกจากเซิร์ฟเวอร์ทันที** เมื่อเปลี่ยนรูป, ลบรูป หรือลบบัญชีเพื่อประหยัดพื้นที่
  - บัญชีที่เชื่อม Google อยู่จะล็อกช่อง Email ไว้ ต้องกด **Unlink Google** ก่อนจึงจะเปลี่ยน Email หรือกด **Link Google ใหม่** ได้
- **ระบบแจ้งเตือนสถานะ Auth Server แบบเรียลไทม์ (Auto-Detect & Auto-Recover)**:
  - หาก Auth Server ล่มหรือขาดการเชื่อมต่อ จะขึ้นแถบแจ้งเตือนทันทีทั้งหน้า Login และหน้า Dashboard และกลับมาเป็นปกติอัตโนมัติเมื่อเซิร์ฟเวอร์ออนไลน์

### `v1.0.1`
- **แยก OBS Overlay ชัดเจน 3 หน้า**: `OBS-Chat` (`/obs-chat` แชทสด), `OBS-Gift` (`/obs-gift` ป้ายเมนูรายการ) และ `OBS-GiftSend` (`/obs-giftsend` แจ้งเตือนตอนมีคนส่งของขวัญ/ทำเงื่อนไข แยกวางตำแหน่งได้อิสระ) พร้อมแผงปรับแต่งรูปแบบ (สีพื้นหลัง, ความโปร่งใส, สีหลัก, ขนาดฟอนต์, มุมโค้ง, หัวข้อเมนู) อัปเดตเข้า OBS แบบเรียลไทม์ + ลิงก์ `.nip.io` สำหรับ TikTok LIVE Studio
- **ปรับปรุงจอดำ (Blackout) & จอฟ้าอัปเดต (Fake Update)**: ใส่ไฟล์เสียงประกอบได้ และเมื่อส่งซ้ำระหว่างทำงานจะเป็นการ **บวกเวลา (+วินาที) ต่อเนื่องทันทีโดยไม่กระพริบ**
- **เพิ่มคำสั่งระบบและฟีเจอร์ใหม่**:
  - สั่ง **Restart เครื่อง** และ **Shutdown เครื่อง** (สามารถกดปุ่มหยุดฉุกเฉินเพื่อยกเลิกได้ทันที)
  - สั่ง **เปิดโปรแกรมหรือเว็บไซต์อะไรก็ได้** ตามที่ตั้งค่าไว้
  - ระบบ **ให้สิทธิ์พิมพ์แชทค้นหา Google / เปิดเว็บอัตโนมัติ** (เมื่อส่งของขวัญหรือทำตามเงื่อนไขที่กำหนด ข้อความแชทถัดไปของผู้ชมคนนั้นจะถูกเปิดค้นหาใน Google / เปิดเว็บให้ทันที)
- **รองรับเงื่อนไข (Trigger) ครบ 5 แบบ**: ส่งของขวัญ (Gift), พิมพ์แชท/คีย์เวิร์ด (Chat), กดติดตามช่อง (Follow), กดไลก์ส่วนตัว (Individual Likes) และกดไลก์รวมทั้งไลฟ์ (Global Likes)
- **อัปเกรดการเชื่อมต่อ TikTok Live เป็น `v2.5.0` (Protobuf v3)**: แก้ปัญหาเชื่อมต่อไลฟ์ไม่ได้ อ่านข้อความคอมเมนต์, `@username`, ของขวัญ, ไลก์, ติดตาม และยอดผู้ชมได้ครบถ้วน
- **เพิ่มหน้า `About Me` ในโปรแกรม**: แสดงข้อมูลผู้พัฒนา, เวอร์ชัน, ปุ่มตรวจสอบอัปเดต, Changelog และข้อกฎหมายลิขสิทธิ์
- **ปรับปรุงตัวติดตั้ง & แบรนด์**: ฝังโลโก้ `NKPNT STUDIO OFFICIAL` และชื่อผู้พัฒนาลงใน `.exe` (Windows Firewall แสดงชื่อ `NKPNT-LiveCore by NKPNT STUDIO OFFICIAL`), แก้ฟอนต์ภาษาไทยหน้า License เป็น RTF และแก้บั๊ก NSIS Memory Crash บน Windows 11 หายขาด

### `v1.0.0`
- เปิดตัว **NKPNT-LiveCore** เชื่อมต่อ TikTok Live โดยตรงไม่ต้องพึ่ง TikFinity
- คลังของขวัญ TikTok ของแท้ 768+ รายการ พร้อมหน้าต่าง Gift Explorer ค้นหาด้วยชื่อ, ราคาเหรียญ และรูปภาพ
- ระบบ Dormant Overlay ประหยัดสเป็กเครื่อง (Blackout, Image, Sound, Jumpscare, Fake Update) + คิว FIFO
- ระบบสิริอ่านเม้น AI ภาษาไทย (หญิง/ชาย ปรับ Pitch & Rate ได้) และคลังค้นหาสื่อออนไลน์ (MyInstants / Pixabay)
- ระบบตรวจสอบอัปเดตอัตโนมัติจาก GitHub Releases

---

## ⚖️ ลิขสิทธิ์และนโยบายการดำเนินการทางกฎหมาย (Copyright & Legal Notice)

ซอฟต์แวร์ **NKPNT-LiveCore**, ซอร์สโค้ด, การออกแบบ UI/UX, โลโก้ และองค์ประกอบทั้งหมดเป็นลิขสิทธิ์ของ **NKPNT STUDIO OFFICIAL** (`Copyright © 2026 NKPNT STUDIO OFFICIAL`) เผยแพร่ภายใต้สัญญาอนุญาต **[MIT License](LICENSE)** โดยผู้ใช้งานหรือผู้ที่นำไปต่อยอด **ต้องคงข้อความแสดงลิขสิทธิ์และเครดิตผู้พัฒนาเดิมไว้ในทุกสำเนา**

**หากตรวจพบการละเมิดลิขสิทธิ์** เช่น การดัดแปลง/Decompile แล้วลบเครดิตผู้สร้าง, แอบอ้างผลงานเป็นของตนเอง หรือนำไปจำหน่ายต่อโดยฝ่าฝืนเงื่อนไขสัญญาอนุญาต ทาง **NKPNT STUDIO OFFICIAL** ขอสงวนสิทธิ์ดำเนินการตามขั้นตอนทางกฎหมายดังนี้:
1. **รวบรวมพยานหลักฐานดิจิทัล** (ไฟล์ที่ถูกละเมิด, ลิงก์เผยแพร่, ภาพหน้าจอ และประวัติ Git Commit / Hash ต้นฉบับ)
2. **ส่งหนังสือแจ้งเตือน (Cease & Desist) และยื่นคำร้อง DMCA Takedown** ต่อแพลตฟอร์มที่เกี่ยวข้อง (GitHub, TikTok, YouTube, Facebook, โฮสติ้ง) เพื่อลบเนื้อหาและระงับบัญชีทันที
3. **ดำเนินคดีตาม พ.ร.บ. ลิขสิทธิ์ พ.ศ. 2537 และที่แก้ไขเพิ่มเติม** รวมถึง **พ.ร.บ. คอมพิวเตอร์** ทั้งทางแพ่ง (เรียกร้องค่าเสียหาย) และทางอาญาจนถึงที่สุด

---

## 🌐 คำสั่ง HTTP API (สำหรับ Stream Deck / บอทภายนอก)

| เอฟเฟกต์ | ตัวอย่าง URL |
| :--- | :--- |
| ปิดจอดำ 3 วินาที | `GET http://<LAN-IP>:8989/api/trigger?type=blackout&sec=3` |
| สุ่มรูปขึ้นจอ 4 วินาที | `GET http://<LAN-IP>:8989/api/trigger?type=image&sec=4` |
| สุ่มเสียงแกล้ง | `GET http://<LAN-IP>:8989/api/trigger?type=sound` |
| จัมป์สแกร์ 3 วินาที | `GET http://<LAN-IP>:8989/api/trigger?type=jumpscare&sec=3` |
| จอฟ้าอัปเดต Windows 5 วินาที | `GET http://<LAN-IP>:8989/api/trigger?type=fakeupdate&sec=5` |
| ล็อกหน้าจอด้วยโซ่: กดรัวๆ (Chain Mash) | `GET http://<LAN-IP>:8989/api/trigger?type=chain_mash` |
| ล็อกหน้าจอด้วยโซ่: ตรงจังหวะ (Chain Rhythm) | `GET http://<LAN-IP>:8989/api/trigger?type=chain_rhythm` |
| หยุดฉุกเฉินและล้างคิวทั้งหมด | `GET http://<LAN-IP>:8989/api/trigger?type=stop` |

---

## 💻 ความต้องการของระบบ

- **OS**: Windows 10 / Windows 11 (64-bit)
- **CPU / RAM**: ออกแบบมาสำหรับเครื่องสเป็กประหยัด (รองรับแม้แต่ Core i5 Gen 6 / RAM 8GB, ปิด GPU Acceleration เพื่อไม่แย่งการ์ดจอเกม)
- **Network**: จำเป็นต้องเชื่อมต่ออินเทอร์เน็ตขณะใช้งาน

---

<div align="center">
  Made with 💙 by <strong>NKPNT Studio Official</strong>
</div>
