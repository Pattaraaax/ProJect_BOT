# En-Route Attraction Recommendation System (Web-based AI Chatbot) 🌐🤖

ระบบผู้ช่วยท่องเที่ยวอัจฉริยะที่พัฒนาในรูปแบบ Web Application โดยใช้ **Google Gemini (LLM)** เป็นหัวใจหลักในการวิเคราะห์เจตนาของผู้ใช้ (**Intent Classification**) เพื่อมอบคำแนะนำการเดินทางและข้อมูลสถานที่ท่องเที่ยวแบบ Real-time

---

## 🚀 Key Highlights
* **AI-Driven Intent Recognition:** ใช้ Gemini API ในการวิเคราะห์เจตนาและดึงข้อมูล (Entity Extraction) จากข้อความที่ผู้ใช้พิมพ์ ทำให้ระบบเข้าใจคำสั่งที่ซับซ้อนได้
* **Context-Aware Chat:** จัดการ State การสนทนาผ่าน Flask Session ทำให้แชทบอทจำบริบทผู้ใช้ได้ต่อเนื่อง ไม่ว่าจะเป็นการวางแผนเส้นทางหรือการขอรีวิว
* **Service-Oriented Architecture:** ออกแบบโค้ดแบบแยกส่วน (Modular) เช่น `route_service` และ `gemini_service` ช่วยให้ระบบขยายฟีเจอร์ได้ง่ายและดูแลรักษาสะดวก
* **Seamless Web Integration:** ออกแบบมาเพื่อเป็น Web Chat ที่โต้ตอบได้อย่างรวดเร็วและเป็นธรรมชาติ

## 🛠️ Technology Stack
* **Framework:** Flask (Backend & API)
* **AI Engine:** Google Gemini API (gemini-2.0-flash)
* **State Management:** Flask-Session
* **Data Handling:** SQLAlchemy

## 📐 High-Level Architecture

1. **Frontend:** รับ Input จากผู้ใช้ผ่าน Web Chat UI
2. **Intent Engine:** ตรวจสอบเจตนา (Intent) ของผู้ใช้
3. **Services:** ดึงข้อมูลจากฐานข้อมูล/Google Maps API
4. **LLM Integration:** Gemini สรุปข้อมูล/รีวิว และตอบคำถาม
5. **Response:** แสดงผลแบบโต้ตอบกลับบนหน้าเว็บ
