# Student Management System - Layered Architecture

## 📋 Project Information
- **Student Name:** [อภิรญา สายนาคำ]
- **Student ID:** [67543210075-7]
- **Section:** [Sec 2]
- **Course:** ENGSE207 Software Architecture

---

## 🏗️ Architecture Style
**Layered Architecture (3-tier)**
ระบบได้รับการ Refactor จาก Monolithic เดิม ให้เป็นสถาปัตยกรรมแบบแยกเลเยอร์ โดยแบ่งหน้าที่การทำงานชัดเจนดังนี้:
1. **Presentation Layer**: ส่วนติดต่อผู้ใช้และจัดการ HTTP Request/Response
2. **Business Logic Layer**: ส่วนประมวลผลกฎเกณฑ์ทางธุรกิจและการตรวจสอบข้อมูล
3. **Data Access Layer**: ส่วนจัดการการเชื่อมต่อและคำสั่งฐานข้อมูล

---

## 📂 Project Structure
```text
midterm-individual-xxxx/
├── public/                  # Frontend UI (HTML/CSS/JS)
├── src/
│   ├── presentation/        # Layer 1: Presentation
│   │   ├── controllers/     # Controller logic
│   │   ├── routes/          # API Routes definition
│   │   └── middlewares/     # Error handling middleware
│   ├── business/            # Layer 2: Business Logic
│   │   ├── services/        # Business logic services
│   │   └── validators/      # Input validation
│   └── data/                # Layer 3: Data Access
│       ├── repositories/    # Database operations
│       └── database/        # SQLite connection
├── server.js                # Application Entry Point
└── package.json             # Project dependencies


🎯 Refactoring Summary
🔴 ปัญหาของ Monolithic (Code เดิม):
1. Code Maintenance: โค้ดทุกส่วนปนกันในไฟล์เดียว (server.js) ทำให้ยากต่อการแก้ไขและดูแลรักษา
2. Separation of Concerns: Business Logic ผูกติดกับ Database Logic และ Routing ทำให้ไม่สามารถแยกทดสอบได้ง่าย
3. Collaboration: การทำงานร่วมกันหลายคนทำได้ยาก เพราะต้องแก้ไฟล์เดียวกันตลอดเวลา
🟢 การแก้ไขด้วย Layered Architecture:
1. Modularity: แยกโค้ดออกเป็นส่วนๆ (Modules) ตามหน้าที่ ทำให้โค้ดเป็นระเบียบ อ่านง่าย
2. Maintainability: การแก้ไข Logic ส่วนหนึ่ง (เช่น เปลี่ยน Database) ไม่กระทบกับส่วนอื่น (เช่น Controller)
3. Reusability: แยก Validator และ Service ออกมา ทำให้สามารถเรียกใช้ซ้ำได้ง่าย

✨ ประโยชน์ที่ได้รับ:
ค้ดมีความยืดหยุ่นและรองรับการขยายตัวในอนาคต (Scalability)
ง่ายต่อการ Debug เพราะรู้ว่า Error เกิดขึ้นที่ Layer ไหน
ทีมพัฒนาสามารถแบ่งงานกันทำตาม Layer ได้ชัดเจน
