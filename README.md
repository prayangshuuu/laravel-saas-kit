# 🚀 Laravel SaaS Kit  

A modern **Laravel boilerplate** designed to kickstart your next **SaaS or web app** — featuring authentication, profile management, and pre-built pages out of the box.  

---

## ⚙️ Features  

✅ User Authentication (Login, Register, Logout)  
✅ Profile Management (Update info, password, avatar, etc.)  
✅ Role-based Access (Admin / User)  
✅ Ready-made Pages (Dashboard, Settings, About, Contact)  
✅ TailwindCSS + DaisyUI Integration  
✅ Laravel Breeze / Jetstream-ready structure  
✅ Easy customization for any future project  

---

## 🧱 Tech Stack  

- **Laravel** 12.x  
- **PHP** 8.4  
- **Tailwind CSS + DaisyUI**  
- **PostgreSQL / MySQL (Configurable)**  
- **Vite + Blade Components**  

---

## 🚀 Setup  

```bash
git clone https://github.com/prayangshuuu/laravel-saas-kit.git
cd laravel-saas-kit
cp .env.example .env
composer install
php artisan key:generate
php artisan migrate --seed
npm install && npm run dev
php artisan serve

