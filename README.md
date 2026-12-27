# SonicMasters

ผู้ช่วยบน Windows ที่คุยภาษาไทยได้ พูดหรือพิมพ์ก็ได้
A personal assistant for Windows that you talk or type to, in Thai, English, Hindi or Hinglish.

**[ดาวน์โหลด / Download: SonicMasters-Setup-1.2.9.exe](https://github.com/SonicMasters-ZSo/SonicMasters-Download/releases/download/v1.2.9/SonicMasters-Setup-1.2.9.exe)** (90 MB)

[ภาษาไทย](#ภาษาไทย) · [English](#english)

**ดูคลิปวิธีติดตั้งและใช้งาน (1:50 นาที) / Watch how to install and use it (Thai, 1:50)**

[![ดูคลิปบน YouTube / Watch on YouTube](docs/demo.jpg)](https://youtu.be/g3wVAyKoIaI)

![หน้าจอหลัก / The cockpit](docs/cockpit.jpg)

## ภาษาไทย

- **พูดหรือพิมพ์คุย** ตอบเป็นเสียงและข้อความ
- **จัดตารางวันนี้** และเตือนงาน
- **ค้นข้อมูล** พร้อมบอกแหล่งที่มา
- **สั่งงานบนคอม** เปิดโปรแกรม หาไฟล์ คุมเพลง เรื่องที่ย้อนกลับไม่ได้จะถามก่อน
- **เปลี่ยนสีได้ 8 แบบ** และมีโหมดโฟกัสลึก

### ติดตั้ง

1. ดาวน์โหลดไฟล์ด้านบนแล้วเปิด
2. ถ้า Windows ขึ้น "Windows protected your PC" ให้กด **More info** แล้วกด **Run anyway** ข้อความนี้ขึ้นเพราะโปรแกรมยังไม่มีลายเซ็นดิจิทัล ให้ทำเฉพาะไฟล์ที่โหลดจากหน้านี้
3. กด **Install** ไม่ต้องใช้สิทธิ์ผู้ดูแลเครื่อง
4. หน้าแรกให้เลือก **ไทย** ที่มุมขวาบน กด **รับคีย์ฟรี** แล้ววางคีย์ Gemini ลงในช่อง

![ติดตั้ง](docs/install.jpg)
![ตั้งค่าครั้งแรก](docs/first-start.jpg)

### ปุ่มลัด

| กด | เพื่อ |
|---|---|
| `Ctrl+Alt+V` | พูด กดอีกครั้งเพื่อหยุด |
| `Ctrl+Alt+Space` | พิมพ์ (เป็น `Ctrl+Alt+I` ถ้าโปรแกรมอื่นใช้ปุ่มนี้อยู่) |
| `Ctrl+Alt+H` | เปิดหรือปิดหน้าจอหลัก |
| `Ctrl+Alt+X` | ปิดทุกหน้าต่างและหยุดพูด |
| `Ctrl+Alt+End` | หยุดฉุกเฉิน จนกว่าจะพิมพ์ `resume` |

### ชื่อเรียกและการปลุกด้วยเสียง

เรียกได้ทั้ง **ยูมิ** และ **SonicMasters** เช่น "สวัสดียูมิ" "ยูมิครับ" หรือ "โซนิคมาสเตอร์"

- **ปลุกด้วยเสียง** เปิดที่ หน้าตั้งค่า > เสียงพูด > **คำปลุก** ไมค์จะเปิดรอฟังบนเครื่องของคุณตลอดเวลาที่เปิดไว้
- **เปลี่ยนชื่อ** ถ้าไม่อยากใช้ชื่อยูมิ ไปที่ หน้าตั้งค่า > เสียงพูด > **ชื่อเรียก** แล้วเลือก **Sonic Masters อย่างเดียว** เปลี่ยนกลับได้ทุกเมื่อ
- **เปลี่ยนชื่อเหนือนาฬิกา** ไปที่ หน้าตั้งค่า > เกี่ยวกับคุณ > **ชื่อเหนือนาฬิกา** พิมพ์ชื่อที่อยากให้แสดง (ไม่เกิน 24 ตัวอักษร) แล้วกด Enter ถ้าลบจนว่างจะกลับเป็น SONICMASTERS ชื่อนี้มีผลเฉพาะที่แสดงบนจอ ไม่เปลี่ยนคำที่ใช้เรียก
- เปิดหน้าตั้งค่าได้โดยพิมพ์ว่า `settings`

### ข้อควรรู้

- ใช้กับ Windows 11 แบบ 64 บิต ส่วน Windows 10 รุ่น 2004 ขึ้นไปน่าจะใช้ได้ แต่ยังไม่ได้ทดสอบ
- ตัวโปรแกรมฟรี แต่ต้องใช้คีย์ AI ของคุณเอง Gemini มีแบบฟรีที่จำกัดปริมาณ บริการอื่นอาจเสียเงิน
- สิ่งที่ถามจะส่งไปยังบริการ AI ที่คุณเลือก ถ้าใช้ Gemini แบบฟรี Google อาจนำไปปรับปรุงผลิตภัณฑ์
- ความจำ งาน และคีย์เก็บอยู่ในเครื่องของคุณ คีย์ถูกเข้ารหัส อย่าให้คนอื่นเห็นคีย์
- ใช้แบบไม่ต่ออินเทอร์เน็ตได้ แต่ต้องมีการ์ดจอ NVIDIA และดาวน์โหลดไฟล์ขนาดใหญ่เพิ่ม
- ถอนการติดตั้งได้ที่ Settings > Apps

![ตารางวันนี้ ข้อมูลตัวอย่าง](docs/today.jpg)
![ค้นข้อมูล ข้อมูลตัวอย่าง](docs/research.jpg)

## English

Plans your day, researches with sources, opens apps and files, and asks before anything that can't be undone.

1. Download the file above and open it.
2. If Windows says "Windows protected your PC", choose **More info**, **Run anyway**. The installer has no digital signature yet, so do this only for a file from this page.
3. Press **Install**. No administrator rights are needed.
4. On the first page, get a free Gemini key and paste it in. Other AI services work too, with your own key.

It answers to **Yumi** and **Sonic Masters** ("Sawatdee Yumi", "Hey Yumi", "Sonic Masters"). Turn on **Settings, Voice, Wake word** to call it without a key, and choose **Only Sonic Masters** under **My name** there to drop Yumi. The name above the clock is separate: type your own under **Settings, You, Name above the clock** (up to 24 letters) and press Enter; leave it empty to bring back SONICMASTERS.

Made and tested on Windows 11, 64-bit. Windows 10 version 2004 or newer should work but is untested. What you ask goes to the AI service you chose; your memory, tasks and keys stay on your PC.

![Deep focus](docs/deep-focus.jpg)

## Licence / สิทธิ์การใช้งาน

พัฒนาต่อจากโปรเจกต์โอเพนซอร์ส [ITACHI](https://github.com/techgptoffical/ITACHI) ซึ่งใช้สัญญาอนุญาต MIT ผู้พัฒนาเดิมไม่ได้ทำหรือรับรองรุ่นนี้
Based on the open source project ITACHI, under the MIT licence. Its authors did not make or approve this version.

See [LICENSE](LICENSE), [NOTICE.md](NOTICE.md) and [licenses](licenses/THIRD_PARTY_LICENSES.md). Provided as is, without warranty.

SHA-256: `61937af281bf92fb66704fcae4409b0b3227f027196c5b4a22dbda1405e2187f`
