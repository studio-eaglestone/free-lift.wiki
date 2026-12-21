# การแก้ไขปัญหา

**ภาษา:** [English](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting) · [한국어](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ko) · [Tiếng Việt](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-vi) · [日本語](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ja) · [हिन्दी](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-hi) · [தமிழ்](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ta) · ไทย

## "App not installed as package conflicts with an existing package"

ข้อผิดพลาดนี้หมายถึงแอป FreeLift ที่ติดตั้งอยู่และ APK ที่ดาวน์โหลดใช้คีย์ลงนามต่างกัน มักเกิดเมื่อมี debug build รุ่นเก่าติดตั้งอยู่ในโทรศัพท์ APK รุ่นเผยแพร่ใช้คีย์ลงนามรุ่นเผยแพร่เดียวกันทุกเวอร์ชัน การอัปเดตระหว่างรุ่นเผยแพร่จึงติดตั้งได้ตามปกติ

1. เปิดแอป FreeLift ที่ติดตั้งอยู่แล้วส่งออกข้อมูลสำรอง JSON (**ตั้งค่า > สำรองข้อมูล > ส่งออก JSON**)
2. ถอนการติดตั้งแอป FreeLift เดิม การถอนการติดตั้งจะลบข้อมูลในเครื่อง จึงต้องส่งออกข้อมูลสำรองก่อน
3. ดาวน์โหลด `FreeLift-v<version>.apk` ล่าสุดจาก [GitHub Releases](https://github.com/studio-eaglestone/free-lift/releases/latest) แล้วติดตั้ง
4. เปิด FreeLift บนหน้ายินดีต้อนรับ แตะ **ข้ามและเริ่มเลย** เปิด **ตั้งค่า > สำรองข้อมูล > นำเข้าประวัติ** แล้วเลือกไฟล์สำรอง ประวัติเวิร์กเอาต์ โปรแกรมกำหนดเอง ภาษา หน่วยน้ำหนัก เวลาพักเริ่มต้น การแสดงวอร์มอัพ สวิตช์เสียงและเอฟเฟกต์การฝึก กฎรอบพักและความล้มเหลว การเพิ่มน้ำหนักต่อเวิร์กเอาต์ การเพิ่มน้ำหนักต่อท่า และการตั้งค่าการเตือนเวิร์กเอาต์จะถูกกู้คืน ชุดภาษาที่ดาวน์โหลดไม่อยู่ในข้อมูลสำรอง หากชุดภาษาที่บันทึกไว้ไม่ได้ติดตั้ง แอปจะตามภาษาของระบบ ข้อมูลสำรองจากรุ่นเก่าไม่มีการตั้งค่า การนำเข้าจึงคงการตั้งค่าปัจจุบันไว้

Debug build ใช้ application ID `com.studioeaglestone.freelift.debug` ชื่อแอป `FreeLift Debug` และต่อท้าย version name ด้วย `-debug` จึงติดตั้งเป็นแอปแยกและไม่ขัดกับการอัปเดตรุ่นเผยแพร่

## ปัญหาการติดตั้งอื่น ๆ

หาก Android บล็อกการติดตั้งหรือมีปัญหาการติดตั้งอื่น ดู[ติดตั้ง](https://github.com/studio-eaglestone/free-lift/wiki/Install-th)หรือ[คำถามที่พบบ่อย](https://github.com/studio-eaglestone/free-lift/wiki/FAQ-th)

---

[กลับไปหน้าแรก](https://github.com/studio-eaglestone/free-lift/wiki/Home-th)
