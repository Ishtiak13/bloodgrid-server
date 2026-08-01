<div align="center">

# 🩸 BloodGrid — Server

**Blood Donation Platform API — Firebase-Verified RBAC, MongoDB Aggregation Pipelines, and Stripe Payment Intents**

[![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express.js-5-000000?logo=express)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-6-47A248?logo=mongodb)](https://www.mongodb.com/)
[![Firebase](https://img.shields.io/badge/Firebase_Admin-13-FFCA28?logo=firebase)](https://firebase.google.com/)
[![Stripe](https://img.shields.io/badge/Stripe-18-635BFF?logo=stripe)](https://stripe.com/)

</div>

---

## 📋 Overview

BloodGrid Server is the API layer for a blood donation platform connecting donors, volunteers, and administrators. Built with **Node.js**, **Express.js**, and the **MongoDB Native Driver**, it implements **server-side Firebase ID token verification** via the Admin SDK, a **five-layer middleware authorization chain** (token → role → email match), **MongoDB `$facet` aggregation pipelines** for dashboard analytics, and **Stripe Payment Intents** for direct card-based fundraising. The server operates as a single-file architecture optimized for rapid deployment on Vercel.

> 🔗 **Frontend Repo:** [bloodgrid-client](https://github.com/ishtiakalhumaidi/bloodgrid-client)  
> 🔗 **API Base:** [https://bloodgrid-server.vercel.app](https://bloodgrid-server.vercel.app/)

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| **🔐 Server-Side Firebase ID Token Verification** | `verifyFirebaseToken` middleware uses `firebase-admin` to cryptographically verify Firebase ID tokens via `admin.auth().verifyIdToken()`, attaching the decoded payload to `req.decoded` for downstream middleware |
| **🛡️ Five-Layer Middleware Authorization Chain** | Sequential middleware stack: `verifyFirebaseToken` → `verifyAdmin` / `verifyVolunteer` / `verifyAdminVolunteer` → `verifyEmailQueryMatch` / `verifyEmailMatch` — each layer adds a new authorization dimension |
| **📊 MongoDB `$facet` Aggregation Pipelines** | Dashboard analytics use `$facet` to compute status breakdowns and totals in a single query — e.g., donation request counts by status + total count simultaneously |
| **💳 Stripe Payment Intents** | Direct card processing via `stripe.paymentIntents.create()` with amount normalization (dollars → cents), returning `clientSecret` for frontend confirmation |
| **🩸 Donor Search with Multi-Field Filtering** | Public `/donors` endpoint filters by `bloodGroup`, `district`, and `upazila` with mandatory field validation — only active donors are returned |
| **📰 Role-Based Content Filtering** | The `/blogs` endpoint dynamically constructs filters: public users see only `status: "published"`, while Admins and Volunteers can filter by any status |
| **📄 Skip/Limit Pagination** | Implemented on `/admin/users`, `/admin/donation-requests`, and `/my-donation-requests` with `totalPages` calculation from `countDocuments()` |
| **🧾 Donation Request Lifecycle** | Four-state status machine (`pending` → `inprogress` → `done` / `canceled`) with `$set` updates and donor attribution tracking |
| **🔒 Email Ownership Verification** | `verifyEmailQueryMatch` and `verifyEmailMatch` middleware ensure users can only access/modify their own data by comparing query/param emails against the decoded Firebase token |
| **🌱 User Onboarding Pipeline** | `/add-user` creates new users with default `role: "donor"` and `status: "active"`, while `/users/:email/last-login` tracks session activity |
| **📈 Admin Dashboard Stats** | Aggregation pipeline computing `totalUsers`, `totalDonationRequests`, and `totalFunds` via `$group` with `$sum` on the payments collection |

---

## 🛠️ Tech Stack

**Core**
- [Node.js](https://nodejs.org/) — Runtime
- [Express.js](https://expressjs.com/) — Web framework

**Database**
- [MongoDB Native Driver](https://www.mongodb.com/docs/drivers/node/current/) — Direct MongoDB interaction
- [MongoDB Atlas](https://www.mongodb.com/atlas) — Cloud-hosted MongoDB

**Authentication**
- [Firebase Admin SDK](https://firebase.google.com/docs/admin/setup) — Server-side token verification
- Base64-encoded service account key — Secure credential storage

**Payments**
- [Stripe](https://stripe.com/) — Payment Intents for direct card processing

**Utilities**
- [CORS](https://www.npmjs.com/package/cors) — Cross-origin middleware
- [dotenv](https://www.npmjs.com/package/dotenv) — Environment variables

---

## 🚀 Getting Started

### Prerequisites
- Node.js `>= 18`
- MongoDB Atlas cluster (or local MongoDB instance)
- Firebase project with service account credentials
- Stripe account (for payments)

### Installation

```bash
# Clone the repository
git clone https://github.com/ishtiakalhumaidi/bloodgrid-server.git
cd bloodgrid-server

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Start the development server
npm run dev
```

### Environment Variables

Create a `.env` file:

```env
# Server
PORT=5000

# MongoDB
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/?retryWrites=true&w=majority

# Firebase Admin (base64-encoded service account JSON)
SAK_FIREBASE=eyJ0eXBlIjoic2VydmljZV9hY2NvdW50IiwicHJvamVjdF9pZCI6Ii4uLiJ9...

# Stripe
STRIPE_SECRET_KEY=sk_test_...
```

> ⚠️ **Never commit `.env` to version control.**

> **Note:** The `SAK_FIREBASE` value is a **base64-encoded** Firebase service account JSON. Use the included `keyConverter.js` script to encode your service account key:
> ```bash
> node -e "console.log(Buffer.from(JSON.stringify(require('./serviceAccountKey.json'))).toString('base64'))"
> ```

### Build for Production

```bash
npm start
```

---

## 📁 Project Structure

```
bloodgrid-server/
├── index.js              # Main application (single-file architecture)
├── keyConverter.js       # Firebase key base64 encoding utility
├── vercel.json           # Vercel deployment configuration
├── .gitignore            # Git ignore rules
├── package.json
└── README.md
```

> **Note:** The server currently follows a single-file architecture for rapid prototyping and deployment. As the feature set grows, it is recommended to refactor into a modular MVC structure with separate route controllers, service layers, and validation middleware.

---

## 📡 API Endpoints

### Auth & Users
| Method | Endpoint | Middleware | Description |
|--------|----------|------------|-------------|
| `POST` | `/add-user` | — | Register new user (defaults to `role: donor`, `status: active`) |
| `PATCH` | `/users/:email/last-login` | — | Update user's last login timestamp |
| `GET` | `/user` | `verifyFirebaseToken`, `verifyEmailQueryMatch` | Get user by email (self-only) |
| `GET` | `/user-role` | — | Get user role by email query param |
| `PUT` | `/user/update/:email` | — | Update user profile |
| `GET` | `/donors` | — | Search donors by bloodGroup, district, upazila |

### Donation Requests
| Method | Endpoint | Middleware | Description |
|--------|----------|------------|-------------|
| `POST` | `/donation-requests` | — | Create donation request (status: `pending`) |
| `GET` | `/donation-requests` | — | List requests with optional status/bloodGroup filters |
| `GET` | `/donation-requests/:id` | — | Get single request details |
| `GET` | `/my-donation-requests/user` | `verifyFirebaseToken`, `verifyEmailQueryMatch` | Paginated list of user's requests |
| `PATCH` | `/donation-requests/:id/donate` | — | Update status and attach donor info |
| `PATCH` | `/donation-requests/:id` | — | General request update |
| `DELETE` | `/donation-requests/:id` | — | Delete request |
| `GET` | `/request-status-count` | `verifyFirebaseToken`, `verifyEmailQueryMatch` | `$facet` aggregation of status counts |

### Blogs
| Method | Endpoint | Middleware | Description |
|--------|----------|------------|-------------|
| `POST` | `/blogs` | — | Create blog (status defaults to `draft`) |
| `GET` | `/blogs` | — | List blogs (role-based filtering: public sees `published` only) |
| `GET` | `/blogs/:id` | `verifyFirebaseToken` | Get blog details |
| `PATCH` | `/blogs/:id` | — | Update blog fields |
| `DELETE` | `/blogs/:id` | — | Delete blog |
| `GET` | `/blogs/stats` | `verifyFirebaseToken` | `$facet` aggregation of blog status counts |

### Admin
| Method | Endpoint | Middleware | Description |
|--------|----------|------------|-------------|
| `GET` | `/admin/dashboard-stats` | `verifyFirebaseToken` | Platform-wide stats (users, requests, funds) |
| `GET` | `/admin/users` | `verifyFirebaseToken`, `verifyAdmin` | Paginated user list with status filter |
| `PATCH` | `/admin/users/:id` | — | Update user role/status |
| `GET` | `/admin/donation-requests` | `verifyFirebaseToken`, `verifyAdminVolunteer` | Paginated request list with status filter |

### Payments
| Method | Endpoint | Middleware | Description |
|--------|----------|------------|-------------|
| `POST` | `/api/create-payment-intent` | — | Create Stripe PaymentIntent (amount in dollars, converted to cents) |
| `POST` | `/api/save-payment` | — | Persist completed payment to MongoDB |
| `GET` | `/fundraiser-payments` | `verifyFirebaseToken`, `verifyAdmin` | List all platform payments |

---

## 🔑 Key Architectural Decisions

### 1. Server-Side Firebase Token Verification
Unlike client-side auth libraries, the server verifies every request token using the Firebase Admin SDK:

```javascript
const verifyFirebaseToken = async (req, res, next) => {
  const token = req.headers.authorization?.split(" ")[1];
  const decoded = await admin.auth().verifyIdToken(token);
  req.decoded = decoded;
  next();
};
```

This ensures:
- **Cryptographic verification** — Tokens are validated against Google's public keys, not just parsed
- **Instant revocation** — Banned Firebase users are blocked at the API boundary
- **Decoding for downstream use** — The decoded `email`, `uid`, and `exp` are available to all subsequent middleware

### 2. Base64-Encoded Service Account Key
The Firebase service account JSON is stored as a base64 string in the environment variable:

```javascript
const decodedKey = Buffer.from(process.env.SAK_FIREBASE, "base64").toString("utf8");
const serviceAccount = JSON.parse(decodedKey);

admin.initializeApp({
  credential: admin.credential.cert(serviceAccount),
});
```

This approach:
- **Prevents JSON parsing errors** in environment files where quotes and newlines cause issues
- **Enables single-env-variable deployment** — No need for a separate `serviceAccountKey.json` file
- **Works with Vercel/Render** — Base64 strings are safe in all deployment platform UIs

### 3. Five-Layer Middleware Authorization Chain
The server implements a composable middleware stack where each layer adds a new authorization dimension:

**Layer 1 — Token Validity:**
```javascript
verifyFirebaseToken // Is the Firebase token valid and unexpired?
```

**Layer 2 — Role Verification:**
```javascript
verifyAdmin           // Is role === "admin"?
verifyVolunteer       // Is role === "volunteer"?
verifyAdminVolunteer  // Is role ∈ {"admin", "volunteer"}?
```

**Layer 3 — Email Ownership:**
```javascript
verifyEmailQueryMatch  // Does req.query.email === req.decoded.email?
verifyEmailMatch       // Does req.params.email === req.decoded.email?
```

This composable pattern allows precise access control: a user can view their own data (token + email match) but not another user's data, while an admin can view all data (token + admin role, no email check needed).

### 4. MongoDB `$facet` Aggregation for Dashboards
The server uses `$facet` to compute multiple metrics in a single query:

```javascript
const result = await requestsCollection.aggregate([
  { $match: { requesterEmail: email } },
  {
    $facet: {
      statusBreakdown: [
        { $group: { _id: "$status", count: { $sum: 1 } } },
      ],
      total: [{ $count: "total" }],
    },
  },
]).toArray();
```

This returns:
```json
{
  "statusBreakdown": [
    { "_id": "pending", "count": 3 },
    { "_id": "done", "count": 5 }
  ],
  "total": [{ "total": 8 }]
}
```

**Benefits:**
- **Single round-trip** — No N+1 query problem
- **Consistent snapshot** — All counts reflect the same point in time
- **Extensible** — New facets (e.g., `bloodGroupBreakdown`) can be added without changing the query structure

### 5. Role-Based Content Filtering
The `/blogs` endpoint dynamically constructs its filter based on the requester's role:

```javascript
let filter = {};
if (role === "admin" || role === "volunteer") {
  if (status) filter.status = status; // Admins/Volunteers see all with optional filter
} else {
  filter.status = "published"; // Public sees only published
}
```

This implements content governance at the database query level rather than client-side filtering, ensuring unpublished drafts are never exposed to public users even if the frontend is compromised.

### 6. Stripe Payment Intents (Not Checkout Sessions)
The server uses Stripe Payment Intents rather than Checkout Sessions:

```javascript
const paymentIntent = await stripe.paymentIntents.create({
  amount: amount * 100, // Dollars → cents
  currency: "usd",
});
res.json({ clientSecret: paymentIntent.client_secret });
```

This approach:
- **Embeds the payment form in the frontend** — Users never leave the application
- **Returns a `clientSecret`** — The frontend uses Stripe.js to confirm the payment client-side
- **Amount normalization** — Accepts dollars from the frontend, converts to cents for Stripe's API

### 7. Skip/Limit Pagination with Total Count
List endpoints implement consistent pagination:

```javascript
const skip = (parseInt(page) - 1) * parseInt(limit);
const total = await collection.countDocuments(query);
const results = await collection.find(query).skip(skip).limit(limit).toArray();

res.send({
  requests: results,
  totalPages: Math.ceil(total / limit),
});
```

This provides:
- **Predictable page counts** — `totalPages` enables frontend pagination UI
- **Consistent ordering** — `sort({ createdAt: -1 })` ensures newest-first across all list endpoints
- **Filter composability** — Query objects are built conditionally from request params

---

## 🗺️ Roadmap

- [ ] **Modular Architecture** — Refactor from single-file to MVC with `/routes`, `/controllers`, `/services`, and `/middleware` directories
- [ ] **Input Validation** — Add Zod or Joi validation middleware to sanitize all incoming request bodies
- [ ] **Rate Limiting** — Integrate `express-rate-limit` on auth and payment endpoints
- [ ] **MongoDB Indexes** — Add compound indexes on `usersCollection` (email, role, status) and `requestsCollection` (requesterEmail, status)
- [ ] **API Documentation** — OpenAPI/Swagger spec generation
- [ ] **Testing Suite** — Jest + Supertest for endpoint coverage
- [ ] **Redis Caching** — Cache donor search results and blog listings
- [ ] **WebSockets** — Socket.io for real-time donation request status updates
- [ ] **Email Notifications** — Post-request creation and status change emails via Nodemailer
- [ ] **SMS Alerts** — Twilio integration for urgent blood request notifications
- [ ] **Background Jobs** — Queue for email sending and report generation
- [ ] **Soft Deletes** — Replace hard deletes with `deletedAt` timestamps for data recovery

---

## 🤝 Contributing

Contributions are welcome! Please open an issue or submit a pull request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

<div align="center">

**🩸 Every drop counts. Save a life today.**

Built with ❤️ by [Ishtiak Al Humaidi](https://github.com/ishtiakalhumaidi)

</div>
