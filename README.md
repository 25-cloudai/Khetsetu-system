# 🌾 KhetSetu — Full Stack Agri Marketplace

India's farm-to-buyer marketplace. Eliminates middlemen, gives farmers real prices, AI crop advice, and direct access to buyers.

---

## 📁 Project Structure

```
khetsetu/
├── backend/
│   ├── server.js          ← Main Express server
│   ├── .env               ← Environment variables
│   ├── package.json
│   ├── db/
│   │   └── init.js        ← SQLite database + all tables
│   ├── middleware/
│   │   └── auth.js        ← JWT authentication
│   └── routes/
│       ├── auth.js        ← Register & Login
│       ├── listings.js    ← Crop listings CRUD
│       ├── orders.js      ← Order management
│       └── contact.js     ← Contact form
└── frontend/
    └── index.html         ← Complete SPA (all pages)
```

---

## 🚀 Quick Setup

### 1. Install Node.js
Download from https://nodejs.org (version 18+ recommended)

### 2. Install backend dependencies
```bash
cd khetsetu/backend
npm install
```

### 3. Start the server
```bash
npm start
# or for auto-reload during development:
npm run dev
```

Server runs at: **http://localhost:5000**

### 4. Open the frontend
Open `frontend/index.html` in your browser — or visit `http://localhost:5000`

---

## 🔌 API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register farmer or buyer |
| POST | `/api/auth/login` | Login and get JWT token |
| GET  | `/api/auth/me` | Get own profile (auth required) |

### Listings
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/api/listings` | Browse all crop listings |
| GET    | `/api/listings/:id` | Get single listing |
| POST   | `/api/listings` | Create listing (farmers only) |
| PUT    | `/api/listings/:id` | Update listing (owner only) |
| DELETE | `/api/listings/:id` | Delete listing (owner only) |
| GET    | `/api/listings/my/all` | My listings (farmer dashboard) |

### Orders
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST   | `/api/orders` | Place order (buyers only) |
| GET    | `/api/orders/my` | My orders (farmer or buyer) |
| PATCH  | `/api/orders/:id/status` | Update order status |

### Contact
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/contact` | Submit contact form |
| GET  | `/api/contact` | View all submissions (admin) |

---

## 🧪 Test the API

### Register a farmer
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Ramesh Kumar","email":"ramesh@gmail.com","phone":"9876543210","password":"secure123","role":"farmer","state":"UP","district":"Muzaffarnagar"}'
```

### Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"ramesh@gmail.com","password":"secure123"}'
```

### Create a listing (use token from login)
```bash
curl -X POST http://localhost:5000/api/listings \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{"crop_name":"Wheat","crop_emoji":"🌾","quantity_kg":500,"price_per_kg":21,"unit":"kg","state":"UP","district":"Muzaffarnagar"}'
```

---

## 🌐 Frontend Pages
- **Home** — Hero, Problems, How It Works, Features, Testimonials, CTA
- **About Us** — Story, Values, Team
- **Contact** — Form with backend integration
- **Privacy Policy** — DPDP Act 2023 compliant
- **Terms of Service** — Indian law compliant

## 🌍 Languages
Toggle between **English** and **हिंदी** on every page including the AI chatbot.

## 🤖 AI Chatbot
Powered by Claude Sonnet API. Answers crop prices, pest advice, weather, registration help — in Hindi or English.

---

## 🔒 Security Features
- Passwords hashed with **bcrypt** (12 rounds)
- JWT tokens with expiry
- Role-based access control (farmer vs buyer)
- SQL injection protection via parameterized queries
- CORS configured

---

## 🛣️ Roadmap (Next Steps)
- [ ] Add React/Next.js frontend
- [ ] Integrate real mandi price API (Agmarknet)
- [ ] SMS OTP verification via Twilio
- [ ] UPI payment integration (Razorpay)
- [ ] Migrate to PostgreSQL for production
- [ ] Add crop image upload (AWS S3)
- [ ] Mobile app (React Native)

---

Built with ❤️ for Bharat's farmers.
