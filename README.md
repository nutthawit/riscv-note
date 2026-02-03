## Instruction Encoding

![32-bit RISC-V Instruction Formats](https://d36ai2hkxl16us.cloudfront.net/course-uploads/e0df7fbf-a057-42af-8a1f-590912be5460/or6sky822qxj-Ch2.GenStructInstr.png)

RV32I ISA specifies:

- 32-bit wide Program Counter (PC) Register 1 ตัว
- 32-bit wide Registers ตั้งแต่ x0 ถึง x31 32 ตัว
- 32-bit wide unprivileged instructions in six formats (R, I, S, B, U, J) รวมทั้งหมด 40 คำสั่ง
- 7 lsb เป็นตัวกำหนด opcode
- rs1 กินพื้นที่บิต 15-19 และ rs2 กินพื้นที่บิต 20-24
- rd กินพื้นที่บิต 7-11
- minor opcode *funct3* จะกินพื้นที่บิต 12-14
- minor opcode *funct7* มีเฉพาะ R-type กินพื้นที่ของ 7 msb

R-type ใช้คำนวนค่าจาก 2 register (rs1, rs2) แล้วส่งผลลัพธ์ไปที่ rd เช่น การบวก การลบ เปรียบเทียบ

I-type ใช้คำนวนค่าจาก immediate value กับค่าใน register (rs1) แล้วส่งผลลัพธ์ไปที่ rd เช่น การบวก การลบ

S-type ใช้ในการเก็บข้อมูลลงหน่วยความจำ ซึ่ง rd จะถูกเปลี่ยนเป็น immediate offset และ base address register เพื่อระบุ memory address

B-type ใช้เช็ค conditional branching

๊U-type ใช้เซ็ต upper bits of a register ใช้บ่อยในการ initial pointers คำสั่งเช่น **lui** (load upper immediate) **auipc** (add upper immediate to PC)

J-type ใช้สำหรับ uncondtional jump เช่น **jal** (jump and link) ใช้เมื่อมีการ subroutine calls.

Immediates สามารถเป็นค่า constants value สำหรับ arithmetic operations หรือ memory address หรือ offsets.

A **mnemonic** is a short string of letters that represents a specific instruction

mnemonic used in assembly language

ยกตัวอย่างคำสั่ง add x1, x2, x3 จะถูกแปลงไปเป็น machine code instruction 0x003100b3 ซึ่งแปลงเป็น binary ได้

0000 0000 0011 0001 0000 0000 1011 0011

ซึ่งแปลงเป็น R-type ได้ดังนี้

![Encoding of the add x1, x2, x3 Instruction](https://d36ai2hkxl16us.cloudfront.net/course-uploads/e0df7fbf-a057-42af-8a1f-590912be5460/cueea3dn4vvp-Ch2.Encodingx1x2x3.png)

### machine-mode (M-mode)

the machine-level features available in machine-mode (M-mode). M-mode is used for low-level access to a hardware platform and is the first mode entered at reset, when the processor finishes initializing and is ready to execute code. M-mode can also be used to implement features that are too difficult or expensive to implement in hardware directly

**Important Features of M-Mode**

- Physical Memory Attribute (PMA) vs Physical Memory Protection (PMP)

    | คุณสมบัติ | PMA (Physical Memory Attributes) | PMP (Physical Memory Protection) |
    |---|---|---|
    |หน้าที่หลัก | บอกว่าหน่วยความจำนั้นคืออะไร/ทำอะไรได้บ้าง (เช่น ROM, RAM) | บอกว่า "ใคร" มีสิทธิ์เข้าถึงหน่วยความจำนั้นบ้าง |
    ตัวกำหนดค่า | ผู้ออกแบบชิป หรือบอร์ด (Hardware/Platform) | ซอฟต์แวร์ระดับสูง (OS หรือ Monitor ใน M-mode)
    ความยืดหยุ่น | ส่วนใหญ่คงที่ (Fixed) หรือเปลี่ยนตามการต่อ Hardware | ปรับเปลี่ยนได้ตลอดเวลาตามการทำงานของซอฟต์แวร์
    การตรวจสอบ | เช็คตามคุณสมบัติทางกายภาพของอุปกรณ์ | เช็คตามสิทธิ์การเข้าถึง (Privilege Levels)

- NMI Non-maskable interrupts

    NMI คือขัดจังหวะ (Interrupt) ประเภทที่ "ปฏิเสธไม่ได้" และ "ปิดไม่ได้" โดยจะถูกใช้สำหรับกรณีที่เกิด ความผิดพลาดทางฮาร์ดแวร์ (Hardware Error Conditions) ที่ร้ายแรงและต้องการการตอบสนองทันที

    คุณสมบัติ:

    - เหนือกว่า Interrupt Enable: ปกติแล้วเราสามารถปิด Interrupt ได้ด้วยการตั้งค่า Bit (เช่น mstatus.MIE) แต่สำหรับ NMI ระบบจะทำการกระโดดไปยัง Handler ทันที โดยไม่สนใจว่า Software จะตั้งค่าเปิดหรือปิด Interrupt ไว้หรือไม่

    - M-mode Handler: เมื่อเกิด NMI เครื่องจะกระโดดไปรัน NMI Handler ใน Machine Mode (M-mode) ซึ่งเป็นระดับสิทธิสูงสุดทันที

    - เจาะจงสาเหตุด้วย mcause: NMI แต่ละตัวจะมีค่าใน Register mcause ระบุไว้ เพื่อให้ Software รู้ว่าเกิดอะไรขึ้น (เช่น หน่วยความจำพัง, ไฟตก, หรือ Bus error) โดยผู้ผลิตชิปแต่ละเจ้าสามารถนิยามสาเหตุเหล่านี้เองได้