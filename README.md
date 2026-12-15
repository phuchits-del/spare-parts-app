# ตรวจสอบและเบิกอะไหล่พัสดุ

แอปมือถือ (เว็บ) สำหรับตรวจสอบยอดอะไหล่ เบิกอะไหล่ ระบุสถานที่ใช้งาน และแนบรูป ข้อมูลเก็บใน Supabase

- เปิดใช้งานผ่าน GitHub Pages: `https://phuchits-del.github.io/spare-parts-app/`
- ฐานข้อมูล: ตาราง `parts`, `withdrawals`, view `parts_stock`, ฟังก์ชัน `withdraw_part` / `cancel_withdrawal`, bucket `part-photos`
- โค้ดมีเฉพาะ anon key ของ Supabase ซึ่งเปิดเผยได้ สิทธิ์ถูกจำกัดด้วย Row Level Security
- ยังไม่มีระบบ login จริง: ใครมีลิงก์ก็เบิกได้
