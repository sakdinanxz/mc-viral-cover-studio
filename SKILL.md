---
name: mc-viral-cover-16x9
description: >
  Reusable 16:9 (1920x1080) High-CTR Minecraft Viral Thumbnail template using the user's real in-game Minecraft character (HUD-free zoom), LINE Seed Thai typography (LINESeedSansTH_A_Bd.otf), 3D two-tone extruded headline, glowing viral ring, curved white-outlined arrow, die-cut pixel sticker, callout tag, and bottom hook bar. Includes an interactive local Web Cover Studio at C:\Users\nutga\mc-viral-cover-studio\index.html. Use whenever the user asks for a Minecraft 16:9 thumbnail/cover in this saved template style (e.g., "ทำปกด้วยแม่แบบ minecraft", "ทำปกแนวนอน LINE Seed", "ใช้แม่แบบปกมายคราฟ").
---

# mc-viral-cover-16x9 — แม่แบบปก Minecraft แนวนอน 16:9 (LINE Seed High-CTR)

## 1. Visual Spec (Locked Baseline)
- **Canvas:** `1920×1080` (16:9 Landscape YouTube Thumbnail)
- **Subject:** ใช้ภาพจากคลิป/เกมจริงของตัว Minecraft ของผู้ใช้ (**ไม่ใช้ตัวการ์ตูนอื่น**) พร้อมซูมครอป (`scale 1.16–1.22`, เลื่อนขึ้นเล็กน้อย) เพื่อ **ตัด Minecraft HUD/Hotbar ด้านล่างออก 100%**
- **Color Grade:** `contrast(1.14) saturate(1.24–1.26) brightness(1.03)` + ไล่เงามืดฝั่งซ้ายและด้านล่างเพื่อดันตัวหนังสือให้เด้งชัด
- **Typography:** `LINESeedSansTH_A_Bd.otf` (`C:\Users\nutga\.gemini\config\skills\shopee100ai\assets\fonts\LINESeedSansTH_A_Bd.otf` หรือ `C:\Users\nutga\mc-viral-cover-studio\assets\LINESeedSansTH_A_Bd.otf`)
- **Required Viral Elements (ครบทุกชิ้น):**
  1. **พาดหัว 3D สองสีฝั่งซ้ายบน** (เอียง `-2°` ถึง `-2.5°`, ขอบดำหนา + เงา 3D ซ้อนหลายชั้น):
     - โทนคัมแบ็ก: ขาว `#FFFFFF` + เหลือง `#FFE135`
     - โทนตกใจ/บอส: ขาว `#FFFFFF` + แดง `#FF453A`
     - โทน Modrinth/ยุคใหม่: เขียว `#1BD96A` + ขาว `#FFFFFF`
  2. **วงเรืองแสงขอบขาว** (`red-ring` `#FF2222` หรือ `#FFE135`) ล้อมจุดพีค (ตัวละคร / ผ้าคลุม / บอส / ไอเทม)
  3. **ลูกศรโค้งขอบขาวหนา** ชี้จากโซนพาดหัวเข้าสู่วงเรืองแสง
  4. **ป้าย Callout Tag ขอบขาว** วางข้างจุดพีค (เช่น `ผ้าคลุมเพื่อนลงให้?!`, `อึดจัด!! ปวดหัวละ`, `ทิ้งเกม = ทิ้งสมอง`)
  5. **สติกเกอร์พิกเซลขอบขาว (Die-cut Sticker)** มุมขวาบน (ดาบเพชร / หัวใจ Minecraft / บล็อกหญ้า)
  6. **ป้าย Hook ล่าง** (กล่องดำขอบขาวเอียง `-1.5°`, มี Pill สีสดด้านซ้าย + ข้อความขาว + คำเน้นสีเหลือง `#FFE135`)

## 2. Interactive Web Cover Studio (ใช้งานเองในเบราว์เซอร์ได้ทันที)
- **ตำแหน่งเว็บ:** `C:\Users\nutga\mc-viral-cover-studio\index.html`
- **ความสามารถ:**
  - กดสลับ 3 Presets (`รอบ 8 ปี`, `บอสช็อก`, `Modrinth`)
  - อัปโหลดหรือลากรูปเกมใหม่มาวางได้ทันที + สไลเดอร์ซูมตัด HUD
  - ลากย้ายวงเรืองแสงและป้าย Callout บนภาพได้สดๆ
  - กดปุ่ม **ดาวน์โหลดปก 1920×1080 PNG** ได้เลย + Save/Load ค่าแม่แบบเป็น JSON

## 3. Workflow เมื่อผู้ใช้สั่งทำปกในครั้งถัดไป
1. ดึงเฟรมไฮไลต์จากคลิป/CapCut ของผู้ใช้ด้วย `ffmpeg` (เลือกช็อตที่เห็นตัว Minecraft ชัดและมีจุดพีค)
2. สร้างตัวเลือก **3 แบบ** (3 อารมณ์: คัมแบ็ก / ตกใจ-จุดพีค / โทนหลักของตอน) ด้วยโครง HTML/Canvas ของแม่แบบนี้และฟอนต์ `LINE Seed` (ต้องคัดลอก `LINESeedSansTH_A_Bd.otf` ไว้โฟลเดอร์เดียวกับ HTML ก่อนรัน `npx.cmd hyperframes snapshot`)
3. ตรวจภาพจริงด้วย `read_file` เพื่อเช็กว่าวงแดง/ลูกศรชี้ตรงเป้า ไม่มี HUD และไม่มีข้อความทับกัน
4. ส่งครบ **3 ปก + ชื่อคลิป 3 แบบ + แคปชั่น + คอมเมนต์ปักหมุด**
