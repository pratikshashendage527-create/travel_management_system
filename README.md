# Safar - Premium Travel & Tourism Management System

Safar is a responsive and comprehensive web platform designed to streamline holiday planning, luxury hotel bookings, premium flights, and agency operations. It serves both premium travelers (with customized itineraries, ticket printouts, and wishlists) and system administrators (with transaction ledgers, analytics reports, and system configurations).

## 🚀 Key Features

- **Role-Based Access Control (RBAC):**
  - **User Role:** Explore destinations, filter categories, view packages, manage wishlists, edit profiles, book tours, and print customized tickets/invoices.
  - **Admin Role:** Access Elite Customer listings, view the live Payment Ledger (auto-calculating revenue), study market analytics reports, and configure system maintenance settings.
- **Multilingual Support:** Instant UI translation between English and Marathi.
- **Interactive Light & Dark Mode:** Smooth theme switcher designed with Tailwind CSS transitions.
- **Comprehensive Booking Engine:** Inputs for custom hotels, travelers count, transport mode, food preference, and special requests.
- **Custom Print Engine:** Generates official, stylized billing receipts/tickets dynamically using dedicated CSS Print Media queries.
- **Data Persistence:** Persistent browser data synchronization utilizing **LocalStorage** with schema versioning to prevent data decay.

## 🛠️ Tech Stack Used

- **Markup & Layout:** HTML5
- **Styling & Themes:** Tailwind CSS (via CDN)
- **Icons:** FontAwesome v6.4
- **Scripting & Business Logic:** Vanilla JavaScript (ES6)
- **Database Simulation:** Browser LocalStorage

## 📁 Project Structure

├── index.html       # Primary application layout and state logic (HTML + JS)
└── README.md        # Project documentation