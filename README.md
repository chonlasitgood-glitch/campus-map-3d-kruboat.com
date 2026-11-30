# Campus Map 3D Skill (`campus-map-3d`)

Agent Skill สำหรับสร้าง **แผนผังโรงเรียน/สถานที่ 3 มิติแบบโต้ตอบได้ (Interactive 3D Campus Map)** ด้วย Three.js (Procedural 3D) + Vanilla JS ES Modules + ภาพถ่ายสถานที่จริง (`.webp`) โดยไม่ต้องพึ่งไฟล์โมเดล `.glb`/`.gltf` ขนาดใหญ่จากภายนอก

ต้นแบบจากระบบแผนผังโรงเรียน 3 มิติ โรงเรียนคำเตยวิทยา พัฒนาโดยครูชลสิทธิ์ วิเชียรพันธ์

---

## ✨ ความสามารถของระบบที่ได้จาก Skill นี้

- **Procedural 3D Modeling:** สร้างอาคาร หลังคาจั่ว/ปั้นหยา ถนน สนามกีฬา และสภาพแวดล้อมด้วยโค้ด Three.js ล้วนๆ โหลดเร็วและปรับแก้ขนาด/สีได้ง่าย
- **Real-World Scale (1 หน่วย ≈ 1 เมตร):** อ้างอิงตำแหน่งจากพิกัดดาวเทียม Google Maps พร้อมเข็มทิศทิศเหนือจริง
- **Dual-Mode Visualization:** สลับโหมดระหว่าง **อาคารสมจริง** และ **กล่องโครงร่าง** พร้อมป้ายชื่อลอย (Floating Labels)
- **Interactive Camera & Raycasting:** คลิกที่ตัวอาคารในฉาก 3 มิติหรือรายการด้านข้างเพื่อให้กล้องบินเข้าไปโฟกัสและเปิดการ์ดข้อมูลอัตโนมัติ
- **Photo Gallery & Lightbox:** แสดงภาพถ่ายสถานที่จริง (`.webp`) พร้อมสไลด์และ Lightbox ขยายเต็มจอ
- **Export Top-Down Map (1:1):** ส่งออกภาพแผนผังมุมมองจากด้านบนความละเอียด `2048×2048` px เป็นไฟล์ PNG หรือ JPG ได้จากหน้าเว็บ
- **Embed Mode (`?embed=1`):** รองรับการฝังใน `<iframe>` หน้าเว็บอื่นๆ

---

## 📦 วิธีนำไปใช้งาน (Installation)

โคลน Repository นี้ไปไว้ในโฟลเดอร์ `.agents/skills/campus-map-3d` ของโปรเจกต์คุณ:

```bash
git clone https://github.com/chonlasitgood-glitch/campus-map-3d-kruboat.com.git .agents/skills/campus-map-3d
```

หรือดาวน์โหลดไฟล์ [SKILL.md](./SKILL.md) ไปวางใน:
- ระดับโปรเจกต์: `<your-project>/.agents/skills/campus-map-3d/SKILL.md`
- ระดับ Global (ใช้ได้ทุกโปรเจกต์): `~/.gemini/antigravity/skills/campus-map-3d/SKILL.md`

จากนั้นสั่ง AI Coding Assistant (เช่น Antigravity, Cursor, Claude Code) ด้วยข้อความประมาณว่า:
> "ใช้ skill `campus-map-3d` ช่วยสร้างแผนผัง 3 มิติให้ [ชื่อโรงเรียน/สถานที่ของคุณ]"
