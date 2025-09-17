# Headless_CMS_Directus

Một dự án mẫu dùng **Directus** làm headless CMS + **PostgreSQL** làm database + **Next.js** (tuỳ sau) làm frontend.

---

## 🎯 Mục đích

- Tạo một CMS mà team nội dung có thể đăng bài, chỉnh sửa nội dung dễ dàng.  
- Frontend có thể fetch dữ liệu từ CMS REST/GraphQL API.  
- Dự án dễ nhân bản, dễ deploy và dễ bảo trì.

---

## ⚙️ Công nghệ sử dụng

| Thành phần       | Phiên bản/Sự kiện |
|------------------|--------------------|
| Node.js          | 22.x               |
| Directus         | Bản mới nhất       |
| PostgreSQL       | 16.x (local hoặc Supabase) |
| Git / GitHub     | Quản lý mã nguồn   |

---

## 📦 Yêu cầu trước

- PostgreSQL server chạy ở `localhost:5432` hoặc DB cloud (Supabase etc.)  
- Tạo user + database phân quyền đúng  
- Node.js v22 đã cài và dùng qua `nvm` nếu cần

---

## 🛠️ Hướng dẫn setup (Local)

1. Clone repo về máy:

   ```bash
   git clone https://github.com/StephenSouth13/Headless_CMS_Directus.git
   cd Headless_CMS_Directus
Tạo database + user trong PostgreSQL:

CREATE DATABASE cms_role;
CREATE USER cms_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE cms_role TO cms_user;


Dùng Node v22:

nvm install 22
nvm use 22


Tạo project Directus:

npx create-directus-project cms_role_backend


Khi được hỏi, cung cấp:

Database Host: 127.0.0.1
Port: 5432
Database Name: cms_role
Database User: cms_user
Database Password: your_password
Enable SSL: No


Chạy Directus:

cd cms_role_backend
npx directus start


Truy cập admin:

Mở http://localhost:8055 để đăng nhập lần đầu với tài khoản admin.

🔐 Biến môi trường (Env Variables)

Nếu bạn sử dụng .env, các biến cần thiết có thể như:

DATABASE_URL=postgres://cms_user:your_password@127.0.0.1:5432/cms_role


(hoặc dùng thông số host/user/password riêng khi chạy lệnh setup)

🚀 Deploy

Database: có thể dùng Supabase hoặc Neon nếu muốn cloud.

CMS Directus: deploy lên Render, Railway hoặc server riêng.

Frontend: Next.js deploy lên Vercel/Netlify.

📁 .gitignore gợi ý

Nội dung mẫu .gitignore nên bao gồm:

node_modules/
.env
.env.local
.env.production
pnpm-lock.yaml
package-lock.json
yarn.lock
logs/
dist/
.directus/
.vscode/
.idea/

🔍 Gợi ý lỗi phổ biến + khắc phục
Lỗi	Nguyên nhân thường gặp	Khắc phục
“password authentication failed”	User chưa tồn tại/ mật khẩu sai	Tạo lại user + set password, dùng psql để kiểm tra
“server does not support SSL”	Enable SSL: Yes trong setup local	Chọn “No SSL” khi setup local
Node version mismatch	Directus yêu cầu Node mới	Dùng nvm để chuyển Node về đúng phiên bản