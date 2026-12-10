# Lab L3 · answers.md (TH)

ชื่อ-สกุล: กฤษกร คงคาหลวง
รหัสนักศึกษา: 67129536
ลิงก์ repo: https://github.com/Maponeedcode/lab03_register.git

## คำอธิบาย (Q1–Q3)

### 1. Requirement → โค้ด
ผมเลือก AC3 ที่กำหนดว่ารหัสนักศึกษาต้องเป็นตัวเลขล้วนและยาว 7–10 หลัก โค้ดส่วนที่ทำให้ผ่านเงื่อนไขนี้จะอยู่ในฟังก์ชัน validateStudentId ในไฟล์ lib/validators.dart  โดยผมใช้ _digits.hasMatch(text) ในบรรทัดที่ 14 เช็กก่อนว่าเป็นตัวเลขหมดไหม ถ้ามีตัวอักษรปนมาก็จะรีเทิร์น Digits only ออกไป แล้วค่อยมาเช็กความยาวต่อในบรรทัดที่ 15 ด้วย if (text.length < 7 || text.length > 10) ถ้าสั้นหรือยาวเกินก็จะคืนค่า Must be 7–10 digits แทน ส่วนตัวเทสที่คอยเช็กเคสนี้จะอยู่ใน test/validators_test.dart กลุ่ม Step 1 ตรงเคส AC3: 6 and 11 digits are rejected, 7 and 10 are OK กับใน test/register_page_test.dart ตรงเคส AC3: student ID errors 

### 2. Event flow (จากกด Register จนเห็น SnackBar)
พอกดปุ่ม Register ปุ๊บ onPressed จะไปเรียกฟังก์ชัน _register() ใน _RegisterPageState แล้วมันจะไล่ทำงานตามลำดับแบบนี้
1. เริ่มจากเช็ก _formKey.currentState!.validate() ก่อน เพื่อสั่งให้ validator ของทั้ง 4 ช่องทำงานพร้อมกัน ถ้ามีสักช่องที่ไม่ผ่านมันจะ return หยุดทำงานเลย ไม่ไปทำอย่างอื่นต่อ
2. ถ้าผ่านทุกช่องแล้ว ก็จะไปดึงค่าจาก _name.text.trim() กับ _id.text.trim() มาเก็บใส่ตัวแปรไว้ก่อน เพื่อตัดเว้นวรรคหัว-ท้ายออก
3. ต่อด้วยเรียก setState(() => _count++) เพื่อบวกตัวนับเพิ่ม 1 แล้วสั่งให้ Flutter รัน build() วาดหน้าจอใหม่ให้เลข Registered: $_count เปลี่ยนตาม
4. จากนั้นค่อยเรียก ScaffoldMessenger.of(context).showSnackBar(...) เพื่อเด้งแถบข้อความ Registered: $name ($id) ขึ้นมาด้านล่างหน้าจอ
5. สุดท้ายก็วนลูปสั่ง c.clear() ล้างข้อความใน controller ทั้ง 4 ช่องให้กลับไปว่าง รอรับข้อมูลรอบต่อไป

### 3. ลำดับการตรวจสอบและค่าขอบ
เหตุผลที่ต้องไล่เช็กจาก ว่าง  รูปแบบ  ความยาว เพราะอยากให้ error ที่เด้งขึ้นมาตรงกับสิ่งที่คนกรอกพลาดจริงๆ อย่างถ้าเขายังไม่ได้พิมพ์อะไรเลย ก็ควรขึ้น Required ก่อน ไม่ใช่ไปขึ้น Digits only หรือถ้าพิมพ์ตัวอักษรปนมาในช่องรหัสนักศึกษา ก็ควรบอก Digits only ให้แก้เป็นตัวเลขก่อน แล้วค่อยไปเช็กว่ากรอกครบ 7–10 หลักไหม

ส่วนค่าขอบที่ผมเอามาทดสอบ ในฟังก์ชัน validateYear  ที่รับเฉพาะปี 1–8 ผมจะลองเช็กทั้งสองฝั่งของขอบเขตเลย ขอบล่างลองใส่ 0 เทียบกับ 1 ส่วนขอบบนก็ลองใส่ 8  เทียบกับ 9  เพื่อเช็กให้ชัวร์ว่าเงื่อนไข year < 1 || year > 8 


## ตารางทดสอบ
| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
| :--- | :--- | :--- | :--- |
| AC1 | ทุกช่องว่าง กด Register | “Required” 4 ช่อง ไม่มี SnackBar | แสดงข้อความ Required สีแดงครบทั้ง 4 ช่อง ไม่มี SnackBar และตัวนับยังคงเป็น Registered: 0 |
| AC2 | Name   Nok   ช่องอื่นถูก (และทดสอบ Name  Poom  ID 67129536) | SnackBar "Registered: Nok (6612345)" | แสดง SnackBar Registered: Nok (6612345) และ Registered: Poom (67129536) โดยตัดช่องว่างหน้า-หลังออกให้เรียบร้อย |
| AC3 | Student ID "66a2345" | "Digits only" | แสดงข้อความ error Digits only ใต้ช่อง Student ID |
| AC3 | Student ID "661234" / "342342" (6 หลัก) | Must be 7–10 digits | แสดงข้อความ error Must be 7–10 digits ใต้ช่อง Student ID |
| AC4 | Email "nok@mail" / "sdasda@mail" | "Invalid email" | แสดงข้อความ error Invalid email ใต้ช่อง Email |
| AC5 | Year 0 แล้ว 9 | “Must be 1–8” ทั้งสองค่า | แสดงข้อความ error Must be 1–8 ทั้งตอนกรอก 0 และ 9 |
| AC5 | Year 1 แล้ว 8 | ผ่าน ไม่มี error | ผ่านทั้งค่า 1 และ 8 ไม่มีข้อความ error แสดงขึ้นมา |
| AC6 | กรอกถูกทุกช่อง กด Register | SnackBar ช่องว่างหมด Registered: 1 | แสดง SnackBar ด้านล่างหน้าจอ ช่องกรอกทั้ง 4 ช่องถูกล้างว่างทั้งหมด และตัวนับเปลี่ยนเป็น Registered: 1 |

## AI use
(ใช้ gemini ทำความเข้าใจจุดที่เจอปัญหา)