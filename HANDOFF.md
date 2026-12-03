# HANDOFF · FloodFight69 2.1 (อัปเดต 2026-10-11)

## 2.2 Manifest: ถอด BMA relay (วางแผนไว้ ยังไม่ลงมือ · 2026-10-11)
ถอด relay ที่ส่ง `data/bma.json` จากเครื่องในบ้าน/ออฟฟิศขึ้น `main` (ข้อ 4 ด้านล่าง) ออกทั้งระบบ **ยังไม่มีการแก้โค้ด** รายการนี้คือขอบเขตงานที่จะทำ

**ผลที่ตามมา:** Cloudflare ของ weather.bangkok.go.th ยังบล็อก GitHub Actions เมื่อไม่มี relay บอตจะดึงเซนเซอร์เองไม่ได้ (`bma_err` = 403) ส่วน "ระดับน้ำบนถนน เซนเซอร์ กทม." จะแสดงข้อความ "ดึงข้อมูลไม่ได้" + ลิงก์หน้าสดของสำนักการระบายน้ำตลอดเวลา ต้องตัดสินใจข้อ D ก่อนลงมือ

**ลบไฟล์**
- `bma_push.py`, `Dockerfile.bma`, `compose.yml`, `.dockerignore`
- `data/bma.json` (commit "data: BMA sensors …" ทุกชั่วโมงจะหยุดไปเอง)
- `.env.example`: ตัด `GH_TOKEN` ออก (เหลือแค่ `GOOGLE_WEATHER_API_KEY` ถ้ายังอยากเก็บไว้เป็นตัวอย่าง)

**แก้ไฟล์**
- `fetch_feed.py`: ลบ `BMA_FILE`, `BMA_FILE_MAX_H`, `bma_from_file()`, บรรทัด `doc["bma"] = bma_from_file()` (~835), ป้าย `(relay)` ใน log (~927), docstring บรรทัด 9 · `bma_sensors()` เป็นตัวที่ `bma_push.py` import ไปใช้ ถ้าเลือก D1 ให้เก็บไว้
- `.github/workflows/refresh.yml`: ลบ env `BMA_FILE: data/bma.json`
- `README.md`: ลบหัวข้อ "เซนเซอร์น้ำบนถนน กทม." (บรรทัด ~35–47) และบรรทัด 32–33 ในหัวข้อ "ไฟล์" · เปลี่ยนเลขเวอร์ชันหัวเรื่องเป็น 2.2
- `HANDOFF.md`: ข้อ 4 ด้านล่างเป็นประวัติแล้ว

**D) ต้องตัดสินใจ: ส่วนเซนเซอร์บนหน้าเว็บ**
- D1 เก็บไว้: ยังเรียก `bma_sensors()` ตรงทุกรอบ ถ้าวันหนึ่ง Cloudflare ปล่อยให้ผ่านก็จะกลับมาแสดงเอง แต่ระหว่างนี้แสดงข้อความล้มเหลวตลอด
- D2 ถอดทั้งฟีเจอร์ (แนะนำ ถ้าไม่มีแผนหาทางดึงแบบอื่น): ลบใน `fetch_feed.py` ส่วน `BMA_SENSORS` … `_bma_parse` (~529–620), `"bma"`/`bma_err` ใน doc และ carry-over key `"bma"` (~848) · ใน `template.html` ลบ section `#bma` (~571–584), ลิงก์ nav `#bma` (468), `renderBma`/`focusBma`/`BMAP`/`SELB` (~1233–1272), การเรียก `renderBma(d)` (891), `bmaLive` และช่องสรุปที่ใช้ (~1459, 1496–1500), `roads:["bma"]` ใน groups (1593) · `basemap.webp` ใช้กับแผนที่อื่นด้วยหรือไม่ ต้องเช็กก่อนลบ
- ห้ามสับสนกับ `fetch_risk.py` / `data/risk.json` (จุดเสี่ยงจาก `bmagis.bangkok.go.th`) ซึ่ง **ไม่เกี่ยว** และคงไว้

**งานนอก repo (เจ้าของเครื่อง relay ทำเอง)**
- หยุดและลบ container: `docker compose down` ในโฟลเดอร์ที่รัน (`docker-bma-relay-1`) ก่อน merge ไม่งั้นจะยังอัปโหลด `data/bma.json` กลับมา
- เพิกถอน fine-grained token (`GH_TOKEN` ใน `.env`) ที่ github.com/settings/personal-access-tokens แล้วลบ `.env` ในเครื่องนั้น

**ตรวจหลัง merge**
- รอบ refresh แรก Actions ไม่ล้ม, log ไม่มี `(relay)`, ไม่มี commit "data: BMA sensors" ใหม่
- เปิดเว็บจริงแท็บ กทม. ไม่มี JS error และแสดงผลถึง footer (D1: ข้อความล้มเหลว + ลิงก์ · D2: ไม่มี section ถนนเซนเซอร์และช่องสรุปไม่อ้างถึง)

---
# รอบ 2.1 (2026-10-02)

## 0) รอบ 2.1 (ล่าสุด ยังไม่ commit ตอนเขียน)
- **3 แท็บโครงเดียวกัน:** กรุงเทพฯ · ระยอง · เชียงใหม่ (ใหม่) ลำดับดูใน README · markup ของระยอง/เชียงใหม่มาจากแม่แบบเดียว (id = คำนำหน้า `ry`/`cm` + ชื่อ, section = `ry-…`/`cm-…`) JS ใช้ `PV`, `renderProv(d,pk)`, `renderProvRoads(d,pk)`, `tilesFor(d,k)` ร่วมกัน
- **ดีไซน์ Metro:** CSS ชั้น "Metro layer" ท้าย `<style>` สีประจำพื้นที่ `--tile` (กทม. #0050EF · ระยอง #00797F · เชียงใหม่ #2D7A32) ภาพจังหวัดเป็น SVG ใน `ART` (วัดอรุณ/ตึก/เจ้าพระยา · ทะเล/เกาะ/เรือ · ดอยสุเทพ/เจดีย์/ประตูเมือง)
- **Google Weather:** พยากรณ์รายวัน 10 วัน (`days=10`, หน้าเดียว ไม่เพิ่มจำนวนเรียก) + โอกาสพายุฝนฟ้าคะนองรายวัน (`ts`) · `upstream()` ฝนเหนือเขื่อน 10 วัน 4 จุด (Google เมื่อมี key, ไม่งั้น Open-Meteo)
- **เขื่อนที่ส่งผลต่อกรุงเทพฯ:** `bkk_dams()` = ภูมิพล สิริกิติ์ แควน้อยบำรุงแดน ทับเสลา กระเสียว ป่าสักชลสิทธิ์ (จาก `thailand_main` ของ ThaiWater ดาวน์โหลดครั้งเดียวต่อรอบผ่าน `_cached`)
- **ฝุ่น/มลภาวะ:** `air_quality()` → `feed.aq.{bkk,rayong,chiangmai}` = สถานี Air4Thai (วัดจริง, สี AQI ของ คพ. 1–5) + พยากรณ์ PM2.5 72 ชม. จาก Open-Meteo (CAMS, แบบจำลอง) แต่ละครึ่งล้มแยกกันได้
- **ใบรับรอง Air4Thai:** เซิร์ฟเวอร์ส่ง intermediate ผิด (Sectigo แทน Let's Encrypt YR1) Python/GitHub Actions จึงตรวจไม่ผ่าน แก้ด้วย `certs/letsencrypt-yr.pem` (YR1 + Root YR ที่ ISRG Root X1 cross-sign, ตรวจด้วย openssl แล้ว) ใช้เฉพาะตอนดึง Air4Thai **ห้ามแก้ด้วยการปิดการตรวจ SSL** ถ้า Air4Thai เปลี่ยนใบรับรองแล้วล้มอีก ให้ดู chain ใหม่
- **เชียงใหม่:** จุดพยากรณ์ 5 อำเภอ, เรดาร์สถานีลำพูน `lmp/lmploop.gif` (กรมอุตุฯ ไม่มีสถานีเรดาร์เชียงใหม่; cmp = ชุมพร, cri = เชียงราย) → `data/radar_cm/`, สถานี ThaiWater 46 แห่ง (ปักหมุด P.1 สะพานนวรัฐ), ฝน 60 สถานีที่ฝนมากสุด, อ่างฯ แม่งัด/แม่กวง, GloFAS แม่น้ำปิง 2 จุด, ข่าว, เหตุการณ์ Longdo, ภาคเหนือจากกรมอุตุฯ
- **แคช Google Weather (ธ.ค. 2569):** Google เริ่มคิดเงินแล้ว คำตอบของแต่ละจุดเก็บใน `data/google_cache.json` และใช้ซ้ำ 1 ชั่วโมง (`GW_TTL_MIN`, ค่าเริ่ม 60, เผื่อ 5 นาที) แต่ละจุดจึงถูกเรียกไม่เกินชั่วโมงละครั้งแม้ workflow จะรันซ้อนตอนต่อรอบ จำนวนคำขอจริงของแต่ละรอบอยู่ใน `feed.json` ที่ `google_calls` (0 = ใช้แคชทั้งหมด)
- **ค่าใช้จ่าย Google Weather (ต้องดู):** ประมาณ 27 → 41 คำขอต่อรอบ (+เชียงใหม่ 9, ฝนเหนือเขื่อน 4, alerts 1) ≈ 19,400 → 29,500 คำขอ/เดือน ที่รอบละชั่วโมง ตรวจโควตา/บิลใน Google Cloud ก่อน merge ถ้าเกิน ให้ตัดพยากรณ์รายอำเภอของ Google (`google_days` ต่อจุด) ก่อน
- **เบอร์เชียงใหม่:** ใช้ชุดเดียวกับระยอง (ระดับประเทศที่ยืนยันแล้ว) ยังไม่มีเบอร์ ปภ./ศูนย์ไฟป่าของจังหวัด ห้ามใส่จนกว่าจะยืนยัน
- **ทดสอบแล้ว:** ทั้ง 3 แท็บไม่มี JS error (Chrome headless), ทุกบล็อกมีข้อมูลจริง, ธีมสว่าง/มืด, กว้าง 500px · ยังไม่ได้ทดสอบโหมด Google ของเชียงใหม่และ `upstream` (เครื่องนี้ไม่มี key) — รอบแรกบน Actions ให้ดู `google_err` ใน `feed.json`

---
# รอบก่อนหน้า (2026-10-01)

เอกสารส่งต่องานรอบนี้: จัด UI ใหม่ให้ Google Weather เป็นจุดเด่น, ทำให้แท็บ กทม. กับระยอง UX เท่ากัน, เพิ่มข้อมูลเหตุการณ์น้ำท่วม/จุดเสี่ยง และตรวจสอบ BMA relay

## 1) สถานะ
- งานอยู่ใน branch `redesign-google-first-ui` **ยังไม่ push และยังไม่ merge เข้า `main`** (บอตรีเฟรชข้อมูลบน `main` ทุกชั่วโมง ถ้า merge ต้อง pull/rebase ก่อน)
- ไฟล์ที่เปลี่ยน: `template.html`, `fetch_feed.py`, `fetch_risk.py` (ใหม่), `data/risk.json` (ใหม่), `.github/workflows/refresh.yml`, `README.md`, `HANDOFF.md`
- `index.html` และ `data/feed.json` **ไม่ได้ commit** เป็นไฟล์ที่บอตสร้างเอง หลัง merge รอบ refresh ถัดไปจะ build หน้าเว็บใหม่ให้
- **อย่า commit `data/feed.json` ที่รันในเครื่อง** เครื่องนี้ไม่มี `GOOGLE_WEATHER_API_KEY` (key อยู่ใน GitHub secret) feed ที่สร้างจะไม่มีข้อมูล Google ถ้ารันทดสอบแล้วไฟล์เปลี่ยน ให้ `git checkout -- data/feed.json index.html data/radar data/radar_ry`

## 2) โครงหน้าเว็บ (ทั้ง 2 แท็บเหมือนกัน)
สรุป 5 ช่อง → พยากรณ์ Google Weather → เรดาร์ → ระดับน้ำในคลองและเขื่อน → ข่าวถนนน้ำท่วม → ฟีดข่าว → ป้ายทะเบียน → สายด่วนตามท้องถิ่น

| ส่วน | กรุงเทพฯ (`id`) | ระยอง (`id`) |
|---|---|---|
| สรุป 5 ช่อง | `sumBkk` | `ryHead` |
| พยากรณ์ | `fc` | `ry-fc` |
| เรดาร์ | `radar` | `ry-radar` |
| น้ำ/เขื่อน | `water` (การ์ดเขื่อนเจ้าพระยา C.13 + สถานีคลอง + GloFAS) | `ry-water` (อ่างเก็บน้ำ + สถานี + GloFAS) |
| ถนน | `roads`, `bma`, `evt` | `ry-roads` (เหตุการณ์ Longdo + ข่าวถนน) |
| ข่าว | `newssec` (+ `cbsec` ศูนย์พักพิง เฉพาะ กทม.) | `ry-news` |

- ใน `template.html`: `tilesFor(d,k)` สร้างสรุป 5 ช่องของทั้งสองแท็บ, `render48(w,cid,sid)` วาดกราฟฝน 48 ชม. (รับ weather ของแต่ละพื้นที่), `gbadge(w)` ป้ายแหล่งพยากรณ์ (`w.src==="google"` = Google, ไม่งั้นแสดง "Open-Meteo · สำรอง"), `NEWSCFG/newsCats` วิดเจ็ตข่าวเดียวใช้ทั้งสองแท็บ, `CONTACTS` เบอร์ฉุกเฉินตามแท็บ
- id ของ section ระยอง **ต้องขึ้นต้นด้วย `ry-`** (หรือเป็น `rayong`) เพราะ `fromHash()` ใช้ regex นี้สลับ view ตามลิงก์
- ตอนเลือกแท็บ กราฟที่วาดตอนซ่อนจะวาดใหม่ใน `setView` (`draw48`, `renderRayong`)

## 3) ข้อมูลและแหล่งที่มา
**เพิ่มรอบนี้**
- `flood_events(bbox)` ใน `fetch_feed.py` ดึง `https://event.longdo.com/feed/json` (ไม่ต้อง key) กรอง type 6 = น้ำท่วม และตัดที่หมดอายุ → `feed.events` (กรอบ กทม.-ปริมณฑล) และ `feed.rayong.events` (กรอบระยอง) ดาวน์โหลดครั้งเดียวใช้ทั้งสองพื้นที่ ใบอนุญาต CC BY 4.0 ต้องแสดงเครดิต iTIC Foundation / Longdo (มีในหน้าเว็บแล้ว) *ใบอนุญาตนี้อ้างตามที่ flood.pop.in.th ระบุ ยังไม่ได้ยืนยันกับหน้าเงื่อนไขของ Longdo เอง*
- `fetch_risk.py` ดึงจุดเสี่ยงน้ำท่วม 737 จุดจาก ArcGIS FeatureServer ของ `bmagis.bangkok.go.th` (อ่านอย่างเดียว) → `data/risk.json` (~283 KB) รีเฟรชไม่เกินสัปดาห์ละครั้ง (ข้ามเองถ้าไฟล์ใหม่กว่า 7 วัน) เรียกใน loop ของ `refresh.yml`; หน้าเว็บโหลดเมื่อกดปุ่ม "แสดงจุดเสี่ยงน้ำท่วม กทม." เท่านั้น (ข้อมูลต้นทางแก้ไขล่าสุด พ.ย. 2024 และ **ไม่มีเงื่อนไขการใช้ซ้ำที่ประกาศไว้** ควรให้เครดิต/ขอยืนยันกับ กทม. ก่อนใช้จริงจัง)
- `feed.rayong.events` ถูกคงค่าข้ามรอบ (carry-over) เมื่อดึงล้มเหลว

**flood.pop.in.th (สำรวจแล้ว ยังไม่ได้นำมาใช้)**
- เป็น endpoint ภายในของเขา (`api_roads.php`, `api_overview.php`, `api_river.php`, `api_dam.php`, `api_series.php`, `data/events.json` ฯลฯ) ไม่มี docs/terms เปิดสาธารณะ ไม่ใช่ API ที่เปิดให้ใช้อย่างเป็นทางการ
- แนวทางที่เลือก: ไปดึงจากต้นทางเอง (Longdo, bmagis, ThaiWater) แทนการพึ่ง endpoint ของเขา ถ้าจะใช้ endpoint ของเขา ควรขออนุญาตเจ้าของก่อน และห้ามเรียก POST (`api_report.php`, `api_cctv.php`, `api_track.php`) เพราะเขียนข้อมูลบนเซิร์ฟเวอร์เขา
- ยังไม่ได้ทำ: สถานีระดับน้ำในคลอง 200 สถานี (`api_overview`), เส้นเวลาเขื่อน 14 วัน (`api_dam`), กล้อง CCTV ~877 ตัว (ลิขสิทธิ์ภาพ แนะนำแค่ลิงก์)

## 4) BMA relay (`bma_push.py` + Docker)
- Cloudflare บล็อก GitHub Actions จึงใช้เครื่องที่เว็บ กทม. ยอมรับ รัน `bma_push.py` ใน Docker (`compose.yml`, `Dockerfile.bma`, `GH_TOKEN` ใน `.env` ที่ถูก gitignore ห้าม commit) ทุกชั่วโมง ส่ง `data/bma.json` ขึ้น `main` ผ่าน GitHub API
- ตรวจแล้ว (12:56 น. วันนี้): dry-run ได้ 251 จุด/36 จุดมีน้ำ, container `docker-bma-relay-1` Up, upload สำเร็จ 3 ครั้ง, และบอตรวม `bma.json` เข้า feed ได้ (`bma_sites=251`)
- เคยโดน 403 ครั้งเดียวตอนทดสอบสด (Cloudflare ชั่วคราว) container จะ log แล้วลองใหม่รอบถัดไป
- เกณฑ์อายุ: feed ใช้ `bma.json` ที่อายุ ≤ 6 ชม. แต่หน้าเว็บแสดงเซนเซอร์เมื่อข้อมูล ≤ 3 ชม. ถ้า relay หยุดเกิน 3 ชม. หน้าเว็บจะกลับไปแสดงข้อความ "ดึงข้อมูลไม่ได้"
- ยังไม่ได้ยืนยันบนหน้าเว็บจริงที่เผยแพร่ว่าส่วนเซนเซอร์แสดงผลแล้ว (เครื่องมือตรวจขัดข้องตอนนั้น) ให้เปิด `https://lazarussp1.github.io/FloodFight69/` ส่วน "ระดับน้ำบนถนน" หลังรอบ refresh ถัดไป

## 5) เบอร์ฉุกเฉิน (ต้องตัดสินใจ)
- ใส่เฉพาะเบอร์ที่ยืนยันจากอย่างน้อย 2 แหล่ง
  - กทม.: 1555, 1784, 1669, 199, 1130, 1125, 191, 1182
  - ระยอง: 1784, 1669, 199, 191, 1193, 1586, 1129, 1182
- **ยังไม่มีเบอร์สำนักงาน ปภ.จ.ระยอง:** แหล่งข่าวให้ตัวเลขไม่ตรงกัน (097-154-1592 vs 038-694129 / 038-694134) และเว็บทางการเปิดไม่ได้ ห้ามใส่จนกว่าจะยืนยัน เพิ่มได้ที่ `CONTACTS.ry.items` ใน `template.html`
- 1182 (กรมอุตุฯ) เป็นเบอร์เดิมของเว็บ ไม่ได้ตรวจซ้ำ · ประปาส่วนภูมิภาคไม่ได้ใส่ (แหล่งให้ 1128 กับ 1662 ไม่ตรงกัน)

## 6) วิธีรันและทดสอบ
```
pip install pillow
python3 fetch_risk.py data/risk.json --force      # จุดเสี่ยง (ข้ามเองถ้าไฟล์ใหม่)
PREV_FEED=data/feed.json GEO_CACHE=data/geocache.json RADAR_DIR=data/radar BMA_FILE=data/bma.json python3 fetch_feed.py data/feed.json
python3 build_site.py
```
- ทดสอบหน้าเว็บ: เสิร์ฟโฟลเดอร์ด้วย `python3 -m http.server` แล้วใช้ Chrome headless (`--headless=new --dump-dom` / `--screenshot`) Chrome headless กว้างขั้นต่ำ 500px จึงทดสอบมือถือแคบกว่านั้นไม่ได้
- ถ้าจะทดสอบกับข้อมูล Google ให้ใช้สำเนา `feed.json` จาก `origin/main` (ไม่ใช่ไฟล์ที่รันในเครื่อง) แล้วเติมเอง: `d["events"]=fetch_feed.flood_events(); d["rayong"]["events"]=fetch_feed.flood_events(fetch_feed.EVENTS_BBOX_RY)` ลงในสำเนา (ทำใน scratch ไม่ใช่ใน `data/`)

## 7) ที่ยังค้าง / ความเสี่ยง
1. เบอร์ ปภ.จ.ระยอง (ข้อ 5)
2. ยังไม่ได้ทดสอบมือถือกว้างน้อยกว่า 500px บนเครื่องจริง และธีมสว่างตรวจแค่บางส่วน
3. ศูนย์พักพิง (`cbsec`) มีเฉพาะ กทม. ระยอง ใช้หมวดข่าว "ศูนย์พักพิง/ช่วยเหลือ" แทน
4. หมวดข่าวของระยองแยกด้วย regex จากหัวข่าว (`RYCATS`) อาจจัดผิดหมวดบ้าง
5. ป้าย "iTIC" ในเหตุการณ์อาจเป็นรายงานกรมทางหลวงที่ผู้ใช้ iTIC โพสต์ซ้ำ (ใช้ชื่อผู้ส่งแยก doh/itic/user)
6. ใบอนุญาต Longdo (CC BY 4.0) และเงื่อนไข bmagis ยังไม่ได้ยืนยันกับเจ้าของข้อมูล
7. ขอ/ยืนยันสิทธิ์กับ flood.pop.in.th ก่อน ถ้าจะใช้ endpoint ของเขา
8. หลัง merge: ดูรอบ refresh แรกว่า `feed.events`, `feed.rayong.events` มีข้อมูล และ Actions ไม่ล้ม (`fetch_risk.py` ล้มได้โดยไม่ทำให้ workflow พัง)

## 8) ลำดับขั้นถัดไปที่แนะนำ
1. merge/push branch → รอ refresh → เปิดหน้าเว็บจริงทั้ง 2 แท็บ ตรวจ Google badge, เหตุการณ์ระยอง, เซนเซอร์ BMA
2. ยืนยันเบอร์ ปภ.ระยอง แล้วเพิ่มใน `CONTACTS`
3. (เฟสถัดไป) สถานีคลอง/เขื่อน 14 วันของ กทม. จากต้นทาง สสน./กทม. แทนการพึ่ง flood.pop.in.th
