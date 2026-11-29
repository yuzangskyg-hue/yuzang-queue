Yuzang Shop Firebase Starter
1 สร้างโปรเจกต์ Firebase console
2 เปิด Firestore, Storage และ Authentication (Email/Password)
3 สร้าง admin user ใน Authentication แล้วคัดลอก UID
4 ใส่ Firebase config ใน firebase-config.js และ UID ในไฟล์ config/rules ทั้งหมด
5 npm install -g firebase-tools; firebase login
6 firebase init hosting firestore storage (Hosting public directory = .)
7 firebase deploy

เว็บนี้ยังเป็น starter: ต้องเติมค่า config และ deploy ก่อนใช้จริง.
Google Calendar ในต้นฉบับเป็นการเปิด event/template ให้บันทึกเอง ไม่ได้ sync อัตโนมัติ.
