# 🍲 Food Hub

**Food Hub** is a campus food stall pre-order website. It helps students skip long lunch lines by letting them see which stalls are open, check the menu, and pre-order their food before pickup.

## 🌐 Live Website

👉 **https://food-hub-sable.vercel.app**

## 📸 Screenshots

_Add your screenshots here._

## ✨ Features

- **Hero section** with a receipt-style sample order slip
- **Today's Stalls** cards showing each stall's category and open/closed status
- **Menu Board** styled like a café chalkboard with prices and badges
- **How It Works** section explaining the 3-step ordering process
- **Pre-Order Form** with name, email, stall, pickup time, and order details
- **Responsive design** that works on desktop (1280px+) and mobile (375px)
- **CSS animations**: floating food emojis, scrolling food strip, and hover effects

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and content |
| CSS3 | Design, layout (Flexbox & Grid), animations, and responsive styles |
| Google Fonts | Fraunces (titles) and DM Sans (body text) |
| GitHub | Version control and code hosting |
| Vercel | Live deployment |

## 🚀 How to Run Locally

1. Download or clone this repository:
   ```bash
   git clone https://github.com/christianacpac24/food-hub.git
   ```
2. Open the `food-hub` folder in **VS Code**.
3. Install the **Live Server** extension (by Ritwick Dey).
4. Right-click `index.html` and choose **Open with Live Server**.

You can also simply double-click `index.html` to open it in any browser.

## 📁 Project Structure

```
food-hub/
├── index.html   # All HTML content and CSS styles
└── README.md    # Project information
```

## 🗄️ Planned Database (Future Version)

This version is a front-end design prototype built with HTML and CSS only. The pre-order form does not save data yet. A future version will connect to a Supabase (PostgreSQL) database with these planned tables:

- `profiles` – user accounts and roles (admin, user)
- `stalls` – food stall information
- `menu_items` – food and drinks sold by each stall
- `orders` – pre-orders placed by users
- `order_items` – junction table linking orders and menu items (many-to-many)

## 🤖 AI-Use Disclosure

Claude (AI assistant by Anthropic) was used to help generate the initial HTML/CSS layout and to explain the deployment steps. All code was reviewed and is understood by the author.

## 👤 Author

**Christian Acpac**
GitHub: [@christianacpac24](https://github.com/christianacpac24)
