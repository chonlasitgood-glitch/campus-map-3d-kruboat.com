---
name: campus-map-3d
description: >-
  Complete architectural blueprint and step-by-step guide for building a lightweight,
  interactive 3D Campus / Organization Map using Three.js (Procedural 3D), Vanilla JS
  ES Modules, and real-world photography (.webp). Use this skill when the user wants
  to create a 3D interactive map for a school, university, office, or campus with
  satellite-referenced coordinates, building details, photo galleries, and 1:1
  top-down map export without relying on heavy external .glb/.gltf 3D files.
---

# Interactive 3D Campus Map Builder (`campus-map-3d`)

คู่มือและต้นแบบสถาปัตยกรรมสำหรับสร้าง **แผนผังสถานที่ 3 มิติแบบโต้ตอบได้ (Interactive 3D Campus Map)** บนเว็บ โดยใช้ **Three.js + Procedural 3D Modeling** (เขียนโค้ดสร้างโมเดลอาคารด้วยรูปทรงเรขาคณิตแทนการโหลดไฟล์ `.glb`/`.gltf` ขนาดใหญ่) ผสานกับ **ข้อมูลจริงและภาพถ่ายสถานที่จริง (.webp)**

---

## 1. ปรัชญาและจุดเด่นของสถาปัตยกรรม

1. **Zero External 3D Assets (เบาและโหลดเร็ว):** อาคาร หลังคา ถนน สนามกีฬา และต้นไม้ ถูกสร้างด้วยโค้ด Three.js (`BoxGeometry`, `BufferGeometry`, `ExtrudeGeometry` ฯลฯ) ไม่ต้องโหลดไฟล์โมเดล 3 มิติขนาดหลายสิบ MB
2. **Real-World Scale (1 หน่วย = 1 เมตร):** อ้างอิงตำแหน่ง `(x, z)` และขนาด `(w, d, h)` จากภาพถ่ายดาวเทียม (Google Maps) ทำให้สัดส่วนอาคาร ระยะห่างถนน และทิศเหนือจริงแม่นยำ
3. **Dual-Mode Visualization:** สลับแสดงผลระหว่าง **โหมดอาคารสมจริง (Detailed 3D)** กับ **โหมดกล่องโครงร่าง (Block Mode)** ได้ทันที
4. **Data-Driven POIs:** แยกข้อมูลจุดสำคัญ (POIs) ออกจากโค้ดแสดงผล 3 มิติ ทำให้ง่ายต่อการเพิ่ม/แก้ไขอาคาร สี หลังคา สเปก และรูปภาพ
5. **Built-in Top-Down Export:** ใช้ `OrthographicCamera` เรนเดอร์ภาพแผนผังมุมมองจากด้านบน (1:1 ความละเอียด `2048×2048` px) ออกเป็นไฟล์ `.png` หรือ `.jpg` ได้จากหน้าเว็บโดยตรง

---

## 2. สิ่งที่ต้องเตรียมก่อนเริ่มลงมือ (Prerequisites)

ก่อนให้ AI หรือทีมพัฒนาลงมือเขียนโค้ด ควรเตรียมข้อมูลต่อไปนี้:

1. **ข้อมูลอ้างอิงพิกัดและทิศทาง:**
   * พิกัด Latitude / Longitude จาก Google Maps
   * ค่ามุม **ทิศเหนือจริง (True North Angle)** เทียบกับแกนแผนที่ (หน่วยองศา)
   * ภาพแคปหน้าจอมุมมองดาวเทียม (Top View) เพื่อใช้วัดระยะกว้าง × ยาว ของแต่ละอาคารและถนน (เทียบสเกล `1 หน่วย = 1 เมตร`)
2. **รายการจุดสำคัญ (Points of Interest - POIs):**
   * แบ่งหมวดหมู่ให้ชัดเจน เช่น `academic` (อาคารเรียน), `hall` (หอประชุม/ส่วนกลาง), `sport` (สนามกีฬา), `facility` (จุดบริการ/ที่จอดรถ), `residence` (บ้านพัก), `area` (ถนน/แหล่งน้ำ/สวน)
   * ข้อมูลแต่ละจุด: ชื่อ, จำนวนชั้น, โทนสีผนังและหลังคา, รูปแบบหลังคา (จั่ว/ปั้นหยา/เพิงหมาแหงน/โดม), รายละเอียดสเปก และคำอธิบาย
3. **ภาพถ่ายสถานที่จริง:**
   * เตรียมภาพถ่ายของแต่ละอาคาร/จุดสำคัญ แนะนำให้ย่อขนาดและแปลงเป็นไฟล์ `.webp` เพื่อความเร็วในการโหลด

---

## 3. โครงสร้างไฟล์มาตรฐาน (File Architecture)

สามารถนำไปใช้ได้ทั้งในเว็บ Static HTML ทั่วไป หรือระบบ Framework อย่าง Laravel / Next.js / WordPress:

```text
project/
├── index.html (หรือ view template เช่น school-map.blade.php)
├── css/
│   └── campus-map-3d.css       # จัด Layout Split-View, Toolbar, Sidebar, Lightbox
├── js/
│   ├── campus-map-data.js      # ข้อมูล Meta, หมวดหมู่ และ POIs ทั้งหมด
│   └── campus-map-3d.js        # เอนจิน Three.js, โมเดล, กล้อง, Raycasting, Export
└── images/
    └── campus-map/             # ภาพถ่ายสถานที่จริง (.webp)
```

---

## 4. โครงสร้างข้อมูล (`campus-map-data.js`)

ออกแบบไฟล์ข้อมูลเป็น ES Module เพื่อความสะอาดและแก้ไขง่าย:

```javascript
export const CAMPUS_MAP_META = {
    name: 'ชื่อโรงเรียน / องค์กร',
    subtitle: 'คำอธิบายย่อ · แผนผัง 3 มิติ',
    coordinates: { lat: 16.0934986, lng: 104.4192298 },
    trueNorthAngleDeg: 42, // มุมชดเชยทิศเหนือจริงสำหรับเข็มทิศ
};

export const MAP_CATEGORIES = [
    { id: 'all', label: 'ทั้งหมด' },
    { id: 'academic', label: 'อาคารเรียน/ปฏิบัติการ' },
    { id: 'hall', label: 'หอประชุม/ส่วนกลาง' },
    { id: 'sport', label: 'สนามกีฬา' },
    { id: 'facility', label: 'จุดสำคัญ/ที่จอดรถ' },
    { id: 'area', label: 'พื้นที่/ถนน/แหล่งน้ำ' },
];

export const CAMPUS_MAP_POIS = [
    {
        id: 'bldg-1',
        name: 'อาคาร 1',
        category: 'academic',
        categoryLabel: 'อาคารเรียนหลัก',
        kind: 'building',       // ประเภทตัวสร้างโมเดล
        roofType: 'gable',      // 'gable' (จั่ว) | 'hip' (ปั้นหยา) | 'shedW' | 'flat'
        x: 0, z: 10,            // พิกัดกึ่งกลางในฉาก 3 มิติ (เมตร)
        w: 50, d: 11, h: 8.5,   // กว้าง, ลึก, สูง (เมตร)
        floors: '2 ชั้น',
        wallColor: '#9EC9A1',
        roofColor: '#2F528F',
        blockColor: '#2F528F',  // สีเมื่อสลับเป็นโหมดโครงร่าง
        labelY: 13.0,           // ความสูงของป้ายชื่อลอย
        camDist: 52,            // ระยะห่างกล้องเมื่อคลิกโฟกัส
        camDir: [-0.28, 0.52, -0.78], // เวกเตอร์ทิศทางกล้อง
        specs: [
            ['ประเภท', 'อาคารเรียนคอนกรีตเสริมเหล็ก 2 ชั้น'],
            ['หน่วยงาน', 'กลุ่มสาระฯ / ห้องเรียน'],
        ],
        description: 'คำอธิบายรายละเอียดของอาคาร...',
        images: [
            '/images/campus-map/bldg-1-1.webp',
            '/images/campus-map/bldg-1-2.webp',
        ],
    },
];
```

---

## 5. ข้อกำหนดทางเทคนิคของ Three.js Engine (`campus-map-3d.js`)

### 5.1 การโหลด Three.js ผ่าน Import Map
ไม่ต้องใช้ Bundler ซับซ้อน สามารถโหลดผ่าน CDN ด้วย `<script type="importmap">` ได้ทันที:
```html
<script type="importmap">
{
    "imports": {
        "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
        "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
    }
}
</script>
```

### 5.2 การตั้งค่า Renderer, Camera และ Controls
* **`WebGLRenderer`:** เปิด `antialias: true`, `logarithmicDepthBuffer: true`, `outputColorSpace = THREE.SRGBColorSpace`, `shadowMap.enabled = true`, `shadowMap.type = THREE.PCFSoftShadowMap`
* **`PerspectiveCamera`:** FOV `44`, near `2`, far `2200`
* **`OrbitControls`:** เปิด `enableDamping = true`, `dampingFactor = 0.08`, จำกัด `maxPolarAngle = Math.PI / 2.06` เพื่อป้องกันกล้องมุดลงใต้พื้นดิน, `screenSpacePanning = false`

### 5.3 Procedural Roofs & Pickable Meshes
* สร้างฟังก์ชันช่วยสร้างหลังคาจั่ว (`createGableRoofGeometry`) และหลังคาปั้นหยา (`createHipRoofGeometry`) จาก `THREE.BufferGeometry` โดยกำหนดชายคายื่น (`overhang`) เพื่อความสมจริง
* ทุก Mesh ที่ต้องการให้คลิกได้ ต้องผูก `userData.poiId = poi.id` ผ่านฟังก์ชัน `registerPickable(mesh, poiId, highlightList)` เพื่อให้ `THREE.Raycaster` ตรวจจับ Hover และ Click ได้แม่นยำ

### 5.4 Smooth Camera Flight (`flyCameraTo`)
* เมื่อผู้ใช้คลิกอาคารในฉาก 3 มิติ หรือคลิกชื่อสถานที่ในรายการด้านข้าง ให้คำนวณตำแหน่งเป้าหมายและตำแหน่งกล้องจาก `poi.camDist` และ `poi.camDir` แล้วทำ Smooth Interpolation (Cubic Ease-out ประมาณ `700ms`) ใน `requestAnimationFrame`

### 5.5 เข็มทิศทิศเหนือจริง (True North Compass)
* คำนวณมุมหมุนของเข็มทิศใน `animate()` จาก `Math.atan2(camera.position.x - controls.target.x, camera.position.z - controls.target.z)` บวกชดเชยด้วย `trueNorthAngleDeg` แล้วหมุน DOM `#compass-needle` ด้วย CSS `transform: rotate(...)`

### 5.6 ระบบส่งออกภาพแผนผัง Top-View (`downloadTopDownMap`)
* สร้าง `THREE.OrthographicCamera(-halfSpan, halfSpan, halfSpan, -halfSpan, 1, 800)` ชี้ตรงลงมาจากด้านบน (`up.set(0, 0, -1)`)
* ปรับขนาด Renderer ชั่วคราวเป็น `2048 × 2048` (`pixelRatio = 1`), สั่ง `renderer.render(scene, orthoCam)`, ดึงภาพด้วย `canvas.toDataURL('image/png' | 'image/jpeg', 0.94)` แล้วคืนค่าขนาด Renderer กลับสู่ปกติทันที

---

## 6. การออกแบบ UI / UX (`campus-map-3d.css` & HTML)

1. **Split-View Layout:**
   * **ฝั่งซ้าย (Stage):** `<canvas id="map-canvas">` พร้อม Overlay ปุ่มควบคุม (เข็มทิศมุมซ้ายบน, ปุ่มขยายเต็มจอมุมขวาบน, ปุ่มซูม +/- มุมขวาล่าง, และชั้น `#map-labels` สำหรับป้ายชื่อลอยที่ซิงค์พิกัด 3D → 2D)
   * **ฝั่งขวา (Sidebar):** สลับแสดงผลระหว่าง **มุมมองรายการสถานที่** (พร้อมตัวนับจำนวนจุด) กับ **มุมมองการ์ดรายละเอียดอาคาร** (ปุ่มย้อนกลับ, ป้ายหมวดหมู่, สไลด์รูปภาพ, ตารางสเปก, คำอธิบาย)
2. **Top Toolbar:**
   * ปุ่มมุมเริ่มต้น (`Reset`), มุมมองด้านบน (`Top View`), สลับโหมดอาคารสมจริง/โครงร่าง, เปิด-ปิดป้ายชื่อ และเมนู Dropdown ดาวน์โหลดแผนผัง (PNG / JPG 1:1)
3. **Photo Lightbox:**
   * เมื่อคลิกที่รูปภาพในการ์ดรายละเอียด ให้เปิด Modal Lightbox แสดงภาพขนาดเต็ม และกด `Esc` หรือคลิกพื้นหลังเพื่อปิดได้
4. **Embed Mode (`?embed=1`):**
   * ซ่อน Header/Sidebar ของหน้าหลัก แสดงเฉพาะ Viewport 3 มิติแบบเต็มพื้นที่พร้อมปุ่ม "เปิดเต็มหน้าจอ" สำหรับนำไปฝังใน `<iframe>` หน้าอื่น

---

## 7. ขั้นตอนการทำงานของ AI เมื่อใช้ Skill นี้

เมื่อผู้ใช้เรียกใช้ Skill นี้เพื่อสร้างแผนผัง 3 มิติ ให้ดำเนินการตามลำดับ:

1. **สำรวจและเก็บข้อมูล (Gather Specs):** ถามข้อมูลพื้นฐานจากผู้ใช้ ได้แก่ ชื่อสถานที่, พิกัดหรือสัดส่วนพื้นที่, รายการอาคาร/จุดสำคัญที่ต้องการ, และดูว่ามีภาพถ่าย `.webp` หรือยัง (หากยังไม่มี ให้สร้างโครงสร้างรองรับไว้ก่อน)
2. **วางโครงสร้างข้อมูล (Data Scaffolding):** สร้างไฟล์ `campus-map-data.js` กำหนด `CAMPUS_MAP_META`, `MAP_CATEGORIES` และ `CAMPUS_MAP_POIS` ให้ครบทุกจุด
3. **สร้างหน้าเว็บและสไตล์ (Markup & CSS):** สร้างไฟล์ HTML/View และ `campus-map-3d.css` ให้รองรับทั้ง Desktop, Mobile และโหมด `?embed=1`
4. **พัฒนาเอนจิน 3 มิติ (3D Engine):** เขียน `campus-map-3d.js` ครอบคลุมแสงเงา, พื้นและถนน, โมเดลอาคารแบบ Procedural, Raycasting, `flyCameraTo`, เข็มทิศ, ป้ายชื่อลอย, Lightbox และฟังก์ชัน Export PNG/JPG 1:1
5. **ตรวจสอบการทำงาน (Verify):** ตรวจสอบ Console errors, การโหลด Three.js importmap, การคลิกเลือก POI ทั้งจากฉาก 3 มิติและรายการด้านข้าง, และการ Export ภาพแผนผัง
