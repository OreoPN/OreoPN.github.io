# Steganography

> Int'l Computer Security Day — Phanuphong Srisuyong 6630250362

## 1. Keyword

- **Steganography** (สเต-กา-นอก-กรา-ฟี)
- มาจากภาษากรีก *steganos* (ปกปิด) + *graphein* (เขียน) แปลตรงตัวว่า "การเขียนแบบปกปิด"

## 2. นิยามตาม CISSP Glossary

> "Hiding something within something else, or data hidden within other data."

- คำที่เกี่ยวข้องใน Glossary เดียวกัน: **Null cipher** — "Hiding plaintext within other plaintext. A form of steganography."
- ที่มา: [ISC2 CISSP Student Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary)

## 3. นิยามจากแหล่งอื่น

- **NIST (CNSSI 4009-2015):** "The art, science, and practice of communicating in a way that hides the existence of the communication."
- **NIST SP 800-86:** "Embedding data within other data to conceal it."
- ที่มา: [NIST CSRC Glossary — steganography](https://csrc.nist.gov/glossary/term/steganography)

## 4. คำแปลด้วย GenAI

แปลนิยามจาก CISSP Glossary: "Hiding something within something else, or data hidden within other data."

- **Claude (Anthropic):** การซ่อนสิ่งหนึ่งไว้ภายในอีกสิ่งหนึ่ง หรือข้อมูลที่ถูกซ่อนไว้ภายในข้อมูลอื่น
- **ChatGPT (OpenAI):** การซ่อนสิ่งหนึ่งไว้ภายในอีกสิ่งหนึ่ง หรือการซ่อนข้อมูลไว้ภายในข้อมูลอื่น

**ข้อสังเกต:** ทั้งสองเครื่องมือแปลท่อนแรกเหมือนกันทุกคำ แต่ท่อนหลังต่างกัน Claude แปลเป็นสิ่งที่ถูกซ่อน ("ข้อมูลที่ถูกซ่อน") ตรงกับต้นฉบับ "data hidden" ส่วน ChatGPT แปลเป็นการกระทำ ("การซ่อนข้อมูล") ทำให้อ่านลื่นและเข้ากับท่อนแรกกว่า แต่ห่างจากรูปประโยคต้นฉบับเล็กน้อย

## 5. Steganography ต่างจาก Encryption อย่างไร

- **Encryption:** คนอื่นเห็นว่ามีข้อความลับ แต่อ่านไม่ออก
- **Steganography:** คนอื่นไม่รู้ด้วยซ้ำว่ามีข้อความลับซ่อนอยู่
- ใช้ร่วมกันได้ คือเข้ารหัสข้อความก่อน แล้วค่อยซ่อนลงในไฟล์ จะปลอดภัยกว่าใช้อย่างใดอย่างหนึ่ง

## 6. ตัวอย่างในโลกความเป็นจริง

### ในชีวิตประจำวัน

- **ลายน้ำดิจิทัลที่มองไม่เห็น (Invisible Watermark):** บริษัทภาพยนตร์และบริการสตรีมมิงฝังรหัสที่มองไม่เห็นลงในวิดีโอ ถ้าไฟล์หลุดออกไป ก็สืบกลับได้ว่าหลุดจากบัญชีหรือเครื่องไหน
- **จุดเหลืองจากเครื่องพิมพ์ (Printer Tracking Dots):** เครื่องพิมพ์เลเซอร์สีหลายรุ่นพิมพ์จุดสีเหลืองเล็กมากลงบนกระดาษ ซึ่งเข้ารหัสหมายเลขเครื่องและวันเวลาที่พิมพ์ไว้

### ในชีวิตการทำงาน

- **มัลแวร์ซ่อนในรูปภาพ:** ผู้โจมตีซ่อนโค้ดอันตรายไว้ในไฟล์รูปที่ดูปกติ เพื่อหลบโปรแกรมสแกนไวรัส (MITRE ATT&CK เทคนิค T1027.003)
- **การลักลอบส่งข้อมูลออกจากองค์กร (Data Exfiltration):** พนักงานหรือผู้บุกรุกอาจซ่อนข้อมูลลับไว้ในรูปแล้วส่งออกทางอีเมล ทีม Security ต้องรู้จัก Steganalysis (การตรวจหาข้อมูลที่ซ่อนอยู่) เพื่อรับมือ

## แหล่งอ้างอิง

- [ISC2 CISSP Student Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary)
- [NIST CSRC Glossary — steganography](https://csrc.nist.gov/glossary/term/steganography)
- [MITRE ATT&CK T1027.003 — Steganography](https://attack.mitre.org/techniques/T1027/003/)

---

[← กลับหน้าหลัก](https://oreopn.github.io/)
