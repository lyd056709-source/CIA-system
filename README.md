# 🔒 بوت لوحة التحكم الأمنية — CIA / FBI / Sheriff / LSPD
# =========================================================

## 📋 خطوات التشغيل:

### 1️⃣ تثبيت المكتبات
```
npm install
```

### 2️⃣ إعداد الـ config.js (مهم جداً)
افتح ملف config.js وعدّل الأسطر التالية:

TOKEN: "YOUR_BOT_TOKEN_HERE"
← ضع Token البوت من: https://discord.com/developers/applications

ROLES.CIA    → ضع Role IDs رتب CIA
ROLES.FBI    → ضع Role IDs رتب FBI
ROLES.SHERIFF → ضع Role IDs رتب Sheriff
ROLES.LSPD   → ضع Role IDs رتب LSPD

### 3️⃣ إعداد الـ index.js
في السطر:
Routes.applicationGuildCommands("YOUR_CLIENT_ID", "YOUR_GUILD_ID")

YOUR_CLIENT_ID = Application ID من Discord Developer Portal
YOUR_GUILD_ID  = ID السيرفر الخاص بك

### 4️⃣ تشغيل البوت
```
node index.js
```

### 5️⃣ في ديسكورد اكتب:
```
/panel
```

## 🏗️ هيكل الملفات:
```
security-bot/
├── index.js                    ← الملف الرئيسي
├── config.js                   ← الإعدادات والـ IDs
├── package.json
└── handlers/
    ├── permissionHandler.js    ← نظام الصلاحيات
    ├── panelHandler.js         ← بناء اللوحات والـ Embeds
    └── buttonHandler.js        ← معالجة الأزرار والـ Modals
```

## 🔐 نظام الصلاحيات الهرمي:
- CIA     → يدخل: CIA + FBI + Sheriff + LSPD
- FBI     → يدخل: FBI + Sheriff + LSPD  (محظور من CIA)
- Sheriff → يدخل: Sheriff + LSPD فقط
- LSPD   → يدخل: LSPD فقط
