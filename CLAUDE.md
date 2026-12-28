# n8n-lab: งานอัตโนมัติด้วย n8n
- workflow อยู่ใน workflows/ เป็น JSON
- แก้แล้ว: ทดสอบใน n8n → Export JSON → ตรวจ Files changed ใน PR
- ห้ามอ่านหรือแก้ .env
- ห้ามใส่ credentials ใน JSON
- ทุกงานผ่าน branch + PR
- ถ้าใช้ n8n บน Docker: ห้าม docker compose down -v
