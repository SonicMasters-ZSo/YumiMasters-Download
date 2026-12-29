# YumiMasters

ผู้ช่วยบน Windows ที่คุยภาษาไทยได้ พูดหรือพิมพ์ก็ได้
A personal assistant for Windows that you talk or type to, in Thai, English, Hindi or Hinglish.

**[ดาวน์โหลด / Download: YumiMasters-Setup-1.3.5.exe](https://github.com/SonicMasters-ZSo/YumiMasters-Download/releases/download/v1.3.5/YumiMasters-Setup-1.3.5.exe)** (90 MB)

[ภาษาไทย](#ภาษาไทย) · [English](#english)

**ดูคลิปวิธีติดตั้งและใช้งาน (1:50 นาที) / Watch how to install and use it (Thai, 1:50)**

[![ดูคลิปบน YouTube / Watch on YouTube](docs/demo.jpg)](https://youtu.be/7kF45VKq0kc)

![หน้าจอหลัก / The cockpit](docs/cockpit.jpg)

## ภาษาไทย

- **พูดหรือพิมพ์คุย** ตอบเป็นเสียงและข้อความ
- **จัดตารางวันนี้** และเตือนงาน
- **ค้นข้อมูล** พร้อมบอกแหล่งที่มา
- **สั่งงานบนคอม** เปิดโปรแกรม หาไฟล์ คุมเพลง เรื่องที่ย้อนกลับไม่ได้จะถามก่อน
- **เปลี่ยนสีได้ 8 แบบ** และมีโหมดโฟกัสลึก

### ข้อควรระวังก่อนใช้

- **ทำงานผิดพลาดได้** ยูมิใช้ AI จึงอาจฟังผิด ตอบผิด หรือทำงานไม่ตรงที่สั่ง รวมถึงบอกว่าทำแล้วทั้งที่ยังไม่ได้ทำ เรื่องสำคัญให้ตรวจเองทุกครั้ง
- **อ่านก่อนกดอนุมัติ** โดยเฉพาะการลบ การส่งข้อความ หรือการซื้อของ
- **สำรองไฟล์สำคัญไว้เสมอ** เก็บสำเนาไว้ที่อื่นก่อนให้ยูมิทำงานกับไฟล์นั้น
- **อย่าพึ่งยูมิอย่างเดียว** ใช้แทนแพทย์ ทนาย หรือที่ปรึกษาการเงินไม่ได้ และอย่าใช้เป็นตัวเตือนเพียงอย่างเดียวในเรื่องที่พลาดไม่ได้ เช่น กินยา
- **ไม่มีการรับประกัน** โปรแกรมนี้ให้ใช้ฟรีตามสภาพ ไม่มีการรับประกัน ผู้พัฒนาไม่รับผิดชอบต่อความเสียหายจากการใช้งาน เท่าที่กฎหมายอนุญาต

### ติดตั้ง

1. ดาวน์โหลดไฟล์ด้านบนแล้วเปิด
2. ถ้า Windows ขึ้น "Windows protected your PC" ให้กด **More info** แล้วกด **Run anyway** ข้อความนี้ขึ้นเพราะโปรแกรมยังไม่มีลายเซ็นดิจิทัล ให้ทำเฉพาะไฟล์ที่โหลดจากหน้านี้
3. กด **Install** ไม่ต้องใช้สิทธิ์ผู้ดูแลเครื่อง
4. หน้าแรกให้เลือก **ไทย** ที่มุมขวาบน กด **รับคีย์ฟรี** แล้ววางคีย์ Gemini ลงในช่อง

ถ้ามี **SonicMasters** (ชื่อเดิม) อยู่แล้ว เปิดไฟล์นี้ได้เลย การตั้งค่า ความจำ และคีย์จะย้ายมาให้ แล้วตัวเดิมจะถูกถอดออก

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

เริ่มต้นเรียกว่า **ยูมิ** เช่น "สวัสดียูมิ" "เฮ้ยูมิ" หรือ "ยูมิครับ" และเรียก "ยูมิมาสเตอร์" ได้เสมอ

- **ปลุกด้วยเสียง** เปิดที่ หน้าตั้งค่า > เสียงพูด > **คำปลุก** ไมค์จะเปิดรอฟังบนเครื่องของคุณตลอดเวลาที่เปิดไว้
- **เปลี่ยนชื่อ** ไปที่ หน้าตั้งค่า > เสียงพูด > **ชื่อเรียก** เลือกได้จาก ยูมิ โซนิค โนวา ลูน่า หรือ **Yumi Masters อย่างเดียว** เปลี่ยนได้ทุกเมื่อ แต่พิมพ์ชื่ออื่นเองยังไม่ได้
- **ตอนปลุกด้วยเสียง** ให้มีคำนำหรือคำลงท้ายด้วย เช่น "สวัสดีลูน่า" หรือ "โนวาครับ" พูดชื่อสั้นๆ คำเดียวจะไม่ตื่น เพื่อกันโปรแกรมตื่นเอง
- **เปลี่ยนชื่อเหนือนาฬิกา** ไปที่ หน้าตั้งค่า > เกี่ยวกับคุณ > **ชื่อเหนือนาฬิกา** พิมพ์ชื่อที่อยากให้แสดง (ไม่เกิน 24 ตัวอักษร) แล้วกด Enter ถ้าลบจนว่างจะกลับเป็น YUMIMASTERS ชื่อนี้มีผลเฉพาะที่แสดงบนจอ ไม่เปลี่ยนคำที่ใช้เรียก
- เปิดหน้าตั้งค่าได้โดยพิมพ์ว่า `settings`

### เปลี่ยนเสียงพูด

เริ่มต้นเป็น Charon ซึ่งเป็นเสียงผู้ชาย เปลี่ยนได้ที่ หน้าตั้งค่า > เสียงพูด > **เสียงของ Gemini** เสียงใหม่ใช้ตั้งแต่ครั้งถัดไปที่คุย ต้องใส่คีย์ Gemini ก่อน

| เสียงผู้หญิง (ลงท้ายว่า ค่ะ) | เสียงผู้ชาย (ลงท้ายว่า ครับ) |
|---|---|
| Kore, Aoede, Leda | Charon, Puck |

ถ้าอยากได้เสียงอื่นของ Google พิมพ์ชื่อเสียงภาษาอังกฤษในช่อง **เสียงอื่นของ Gemini** ที่อยู่ถัดลงมา

### ลูกบอลเล็กมุมจอ

ตอนไม่ได้ใช้งาน YumiMasters จะย่อเป็นลูกบอลเล็กที่มุมขวาล่างของจอหลัก

- **คลิกหรือลากไม่ได้** คลิกแล้วจะทะลุไปโดนสิ่งที่อยู่ข้างหลัง ให้เรียกด้วยเสียง หรือกด `Ctrl+Alt+V` เพื่อพูด และ `Ctrl+Alt+H` เพื่อเปิดหน้าจอหลัก
- **โปรแกรมที่ใช้อยู่จะอยู่หน้าลูกบอล** ถ้าขยายโปรแกรมเต็มหน้าจอจะมองไม่เห็นลูกบอล แต่ YumiMasters ยังทำงานอยู่
- **หยุดหมุนเองเพื่อประหยัดเครื่อง** เมื่อมีหน้าต่างบังมิด มีโปรแกรมเต็มจอ ล็อกเครื่อง หรือเปิดโหมดประหยัดแบตเตอรี่ อาจใช้เวลา 1-2 วินาทีกว่าจะหยุดหรือหมุนต่อ

### ข้อควรรู้

- ใช้กับ Windows 11 แบบ 64 บิต ส่วน Windows 10 รุ่น 2004 ขึ้นไปน่าจะใช้ได้ แต่ยังไม่ได้ทดสอบ
- ตัวโปรแกรมฟรี แต่ต้องใช้คีย์ AI ของคุณเอง Gemini มีแบบฟรีที่จำกัดปริมาณ บริการอื่นอาจเสียเงิน
- สิ่งที่ถามจะส่งไปยังบริการ AI ที่คุณเลือก ถ้าใช้ Gemini แบบฟรี Google อาจนำไปปรับปรุงผลิตภัณฑ์
- ความจำ งาน และคีย์เก็บอยู่ในเครื่องของคุณ คีย์ถูกเข้ารหัส อย่าให้คนอื่นเห็นคีย์
- ใช้แบบไม่ต่ออินเทอร์เน็ตได้ แต่ต้องมีการ์ดจอ NVIDIA และดาวน์โหลดไฟล์ขนาดใหญ่เพิ่ม
- มีรุ่นใหม่จะแจ้งข้างลูกบอลเล็ก กด **อัปเดต** แล้วโปรแกรมติดตั้งให้เอง (ตั้งแต่ 1.3.2) โปรแกรมถาม GitHub วันละครั้งโดยไม่ส่งข้อมูลของคุณ ปิดได้ที่ หน้าตั้งค่า > เกี่ยวกับ
- ถอนการติดตั้งได้ที่ Settings > Apps

![ตารางวันนี้ ข้อมูลตัวอย่าง](docs/today.jpg)
![ค้นข้อมูล ข้อมูลตัวอย่าง](docs/research.jpg)

## English

- **Talk or type.** It answers by voice and in text.
- **Plans your day** and reminds you of tasks.
- **Researches** and shows its sources.
- **Works on your PC:** opens apps, finds files and controls music. It asks before anything that can't be undone.
- **Eight colour themes** and a deep focus mode.

### Before you use it

- **It can make mistakes.** It uses AI, so it may mishear you, answer wrongly or do something other than what you asked. It may even say something is done when it isn't. Check anything important yourself.
- **Read before you approve.** Above all when it is about deleting, sending or buying something.
- **Keep copies of important files.** Have a copy somewhere else before you let it work on them.
- **Don't rely on it alone.** It doesn't replace a doctor, a lawyer or a financial adviser. Don't let it be your only reminder for something you can't miss, such as medicine.
- **No warranty.** It is free and provided as it is, without any warranty. As far as the law allows, its maker isn't liable for damage that comes from using it.

### Install

1. Download the file at the top of this page and open it.
2. If Windows says "Windows protected your PC", choose **More info**, then **Run anyway**. This appears because the installer has no digital signature yet, so do it only for a file from this page.
3. Press **Install**. No administrator rights are needed.
4. On the first page, choose **English** at the top right, get a free Gemini key and paste it in. Other AI services work too, with your own key.

If you have **SonicMasters**, its former name, just open this file: your settings, memory and keys come along, and the old program is removed.

### Shortcuts

| Press | To |
|---|---|
| `Ctrl+Alt+V` | Talk; press again to stop |
| `Ctrl+Alt+Space` | Type (`Ctrl+Alt+I` if another program uses these keys) |
| `Ctrl+Alt+H` | Open or close the main screen |
| `Ctrl+Alt+X` | Close every window and stop speaking |
| `Ctrl+Alt+End` | Emergency stop, until you type `resume` |

### Its name, and calling it by voice

It answers to **Yumi** at first, as in "Sawatdee Yumi", "Hey Yumi" or "Yumi khrap", and always to "Yumi Masters".

- **Call it by voice:** turn on **Settings, Voice, Wake word**. While it is on, the microphone listens for the name all the time, on your own PC.
- **Change the name:** under **Settings, Voice, My name**, pick Yumi, Sonic, Nova, Luna or **Only Yumi Masters**. You can change it at any time, but you can't type a name of your own.
- **Say a greeting or an ending with it,** such as "Hey Luna" or "Nova khrap". The short name alone doesn't wake it, so that it doesn't wake by mistake.
- **Change the name above the clock:** type your own under **Settings, You, Name above the clock** (up to 24 letters) and press Enter. Leave it empty to bring back YUMIMASTERS. This changes only what is shown, not the name it answers to.
- To open Settings, type `settings`.

### Change the speaking voice

The voice is Charon, a man, at first. Choose another under **Settings, Voice, Gemini voice**. The new voice is used from your next conversation, and needs a Gemini key.

| Women (Thai ending ค่ะ) | Men (Thai ending ครับ) |
|---|---|
| Kore, Aoede, Leda | Charon, Puck |

For any other Google voice, type its name in the **Another Gemini voice** box just below.

### The small sphere in the corner

While nothing is happening, only a small sphere is left in the bottom right corner of the main screen.

- It can't be clicked or moved; a click goes through to what is behind it. Call it by voice, or press `Ctrl+Alt+V` to talk and `Ctrl+Alt+H` for the main screen.
- The window you are using stands in front of it, so a maximised window hides it. It is still running.
- It stops turning when something covers it or fills the screen, the PC is locked, or Windows is saving the battery. It may take a second or two to stop or start again.

### Good to know

- Made and tested on Windows 11, 64-bit. Windows 10 version 2004 or newer should work but is untested.
- The program is free, but you need your own AI key. Gemini has a free tier with limits; other services may cost money.
- What you ask goes to the AI service you chose. With the free Gemini tier, Google may use it to improve its products.
- Your memory, tasks and keys stay on your PC, and the keys are encrypted. Don't let anyone see your key.
- It can work without the internet, but that needs an NVIDIA graphics card and more large downloads.
- From 1.3.2 it tells you beside the small sphere when there is a new version; press **Update** and it installs itself. It asks GitHub once a day and sends nothing about you. Turn it off under Settings, About.
- To uninstall, go to Windows Settings, Apps.

![Deep focus](docs/deep-focus.jpg)

## Licence / สิทธิ์การใช้งาน

พัฒนาต่อจากโปรเจกต์โอเพนซอร์ส [ITACHI](https://github.com/techgptoffical/ITACHI) ซึ่งใช้สัญญาอนุญาต MIT ผู้พัฒนาเดิมไม่ได้ทำหรือรับรองรุ่นนี้
Based on the open source project ITACHI, under the MIT licence. Its authors did not make or approve this version.

See [LICENSE](LICENSE), [NOTICE.md](NOTICE.md) and [licenses](licenses/THIRD_PARTY_LICENSES.md). Provided as is, without warranty.

SHA-256: `7ec8d69362911eb84dd5f4f6b35b838722cdc978e9a6edd475a7be1b8abf0355`
