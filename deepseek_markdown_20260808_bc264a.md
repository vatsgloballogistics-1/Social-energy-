# ☀️ Social Power - Solar Investment Website with User Login

A complete solar investment platform with **user authentication**, **real QR code generation**, and **personalized portfolio** tracking.

## ✨ Features

- ✅ **User Authentication** - Login/Register system
- ✅ **9 Investment Plans** - From ₹1,200 to ₹50,000 with guaranteed returns
- ✅ **Real QR Code** - Generates actual UPI QR codes for payment
- ✅ **Personal Portfolio** - Each user has their own investment history
- ✅ **Local Storage** - All data persists across sessions
- ✅ **Responsive Design** - Works on all devices

## 🔐 User System

- **Login**: Email + Password
- **Register**: Full name, Email, Phone, Password
- **Demo Account**: `demo@socialpower.com` / `password123`
- **Session Management**: Auto-login with "Remember me" option

## 📊 Investment Plans

| Investment | Days | Return |
|------------|------|--------|
| ₹1,200     | 15   | ₹2,475.25 |
| ₹1,500     | 15   | ₹3,125.25 |
| ₹1,700     | 15   | ₹3,642.25 |
| ₹2,500     | 15   | ₹5,430.29 |
| ₹5,000     | 15   | ₹10,740.31 |
| ₹10,000    | 15   | ₹22,042.36 |
| ₹15,000    | 15   | ₹33,000.13 |
| ₹25,000    | 15   | ₹59,432.80 |
| ₹50,000    | 45   | ₹1,32,000 |

## 🔍 How QR Codes Work

- Click any investment plan
- **Real UPI QR code** is generated
- QR contains: `upi://pay?pa=socialpower@upi&am=AMOUNT`
- Scan with any UPI app (Google Pay, PhonePe, Paytm, etc.)

## 🚀 How to Use

1. **Register** or **Login** with demo account
2. Browse investment plans
3. Click on any plan
4. **Real QR code** appears for payment
5. Scan QR with UPI app
6. Investment automatically added to your **personal portfolio**
7. Track all your investments in portfolio section

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla)
- **QRCode.js** - For real QR code generation
- Font Awesome Icons
- Google Fonts

## 📦 Setup

1. Clone this repository
2. Open `index.html` in your browser
3. No build tools required!

## 🌐 Deploy to GitHub Pages

1. Push code to GitHub repository
2. Go to Settings → Pages
3. Select branch `main` and save
4. Site live at: `https://username.github.io/social-power`

## 📝 Note

- UPI ID: `socialpower@upi` (change in script.js)
- All data stored in browser's LocalStorage
- Each user has separate portfolio
- This is a demo; for production, use a real payment gateway

---

**Social Power** - Invest in solar energy, earn guaranteed returns! ☀️