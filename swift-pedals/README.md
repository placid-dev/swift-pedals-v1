# 🚲 Swift Pedals — Mountain Bike Rental & Sales Web Platform

A fast, mobile-first web platform built for **Swift Pedals**, a local mountain bike rental and sales shop located at Kasten, right beside Egerton University in Njoro, Kenya. 

Designed to turn social media and Google Maps visitors into confirmed bookings via a frictionless, zero-backend WhatsApp reservation flow.

🔗 **Live Staging Demo:** [swift-pedals-v1.placid-dev.workers.dev](https://workers.dev)

---

## 🎯 Problem & Engineering Approach

Local campus-adjacent businesses often lose bookings due to slow-loading websites, complicated checkout forms, or expensive monthly hosting/database fees. 

For **V1 (MVP)**, I chose a **pure static frontend architecture** with structured WhatsApp deep-linking:
* **Zero Monthly Infrastructure Cost:** Hosted on Cloudflare's global edge network with automated CI/CD from GitHub.
* **Instant Mobile Load Times:** Lightweight semantic HTML, responsive CSS, and compressed `.webp` photography optimized for mobile data connections.
* **Structured Booking Pipeline:** Instead of vague *"Hi, how much?"* texts, the booking form validates user inputs (name, date, pickup time, duration, bike count) and encodes them into a pre-formatted `wa.me` message ready for one-tap confirmation by the shop owner.

---

## ✨ Key Features

* **Interactive WhatsApp Booking Engine:** Dynamically constructs URL-encoded WhatsApp messages from form inputs so the shop receives complete reservation details immediately.
* **Transparent Rental Tiers:** Clear breakdown of hourly (`KES 50/hr`), full-day (`KES 350/day`), and repeat-rider loyalty pricing.
* **Bikes for Sale Showcase:** Highlights commuter and trail-ready mountain bikes with direct stock inquiry links.
* **Social Proof & Local SEO:** Features verified Google review highlights (`4.9 ★` across 108 riders), shop gallery, and direct Google Maps navigation to Kasten, Egerton University.
* **Fully Responsive UI:** Designed mobile-first for students and riders booking on the go.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
* **Assets:** Optimized `.webp` imagery
* **Deployment & CI/CD:** GitHub + Cloudflare Workers & Pages (auto-deploys on push to `main`)

---

## 📁 Project Structure

```text
├── index.html          # Main semantic layout, pricing tiers, gallery & booking form
├── css/                # Responsive stylesheets and layout rules
├── js/                 # Form validation & dynamic WhatsApp URL generator
├── images/             # Compressed .webp shop and trail photography
└── README.md           # Project documentation
```

---

## 🚀 Running Locally

Since this is a zero-dependency static project, no build step or package installation is required:

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd swift-pedals-v1
   ```
2. **Open in browser:**
   Open `index.html` directly in your browser, or run a local development server (e.g., VS Code **Live Server** or Python):
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

---

## 🗺️ Roadmap (Planned V2 Upgrades)

* [ ] **Pre-selected Pricing Actions:** Auto-populate the booking form's duration dropdown when clicking *"Book hourly"* or *"Book a full day"*.
* [ ] **Live Inventory & Availability State:** Integrate a lightweight backend (Supabase / Firebase or Google Sheets API) so the shop owner can toggle bike availability (`Available` / `Rented Out`) in real time.
* [ ] **Individual Bike Catalog:** Dynamic filtering for bicycles currently available for purchase.
* [ ] **Custom Domain Migration:** Point `swiftpedals.co.ke` to production hosting.

---

## 👨‍💻 Author

Built by **[Your Name]** — Computer Science Student & Freelance Web Developer.  
* [GitHub](https://github.com)
