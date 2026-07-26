# idp-sem2
# PriceCompare — AI Based Price Comparison Website

A real-time product price comparison web application that automatically fetches and compares product listings from Amazon and Flipkart using intelligent matching and filtering algorithms.

---

## 📌 Project Overview

PriceCompare helps online shoppers compare prices, specifications, and deals across multiple e-commerce platforms without manual searching. Users simply search for a product (mobiles, laptops, tablets) and get an accurate side-by-side comparison — filtered, matched, and ready.

---

## 🚀 Features

- 🔍 Real-time product fetching from Amazon and Flipkart
- 🤖 Intelligent product matching by brand, model, RAM, storage, and color
- 🚫 Automatic removal of accessories (covers, chargers, tempered glass)
- 📊 Side-by-side price comparison with Buy Now links
- 🗂️ Category filters (Mobiles, Laptops, Tablets) and brand filters
- ↕️ Sorting options (Best Deal, Price, Ratings)
- 📱 Responsive, user-friendly interface

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Scraping | Playwright (Chromium, headless) |
| Editor | Visual Studio Code |

---

## ⚙️ How It Works

1. User searches for a product on the website
2. Frontend sends the search query to the FastAPI backend
3. Backend triggers Playwright to scrape Amazon and Flipkart in parallel
4. Scraped data is passed through matching and filtering logic
5. Accessories and bad matches are removed
6. Final compared results are sent to the frontend
7. User sees a clean comparison table with prices and Buy Now options

---

## 🧠 Product Matching Logic

- Extracts and compares: **brand**, **model**, **RAM**, **storage**, **color**
- Special handling for Samsung model variants (Ultra, Plus, FE)
- Keyword-based accessory filter removes unrelated listings
- Fuzzy title matching reduces cross-platform naming mismatches

---

## 📁 Project Structure
price-comparison/
├── backend/
│ ├── main.py # FastAPI app and API routes
│ ├── scraper_amazon.py
│ ├── scraper_flipkart.py
│ └── matcher.py # Matching and filter logic
├── frontend/
│ ├── index.html
│ ├── style.css
│ └── script.js
└── README.md
---

## 🔧 Setup & Installation

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd price-comparison

# 2. Install Python dependencies
pip install fastapi uvicorn playwright

# 3. Install Playwright browser
playwright install chromium

# 4. Run the backend server
uvicorn backend.main:app --reload

# 5. Open frontend/index.html in your browser
```

---

## 📸 Screenshots

### Home Page
> Search bar, category filters, brand filters, and sorting options. Products shown with images and a Compare Prices button.

### Search Results
> Real-time listings from Amazon and Flipkart for the searched product, with prices and a Compare button.

### Product Comparison
> Detailed comparison view with best price highlighted, platform-wise breakdown, and direct Buy Now links.

---

## 📊 Results & Testing

- Tested with 4 users (students and online shoppers)
- Real-time fetching successfully implemented
- Samsung model mismatch significantly reduced
- Accessories correctly filtered out in all test cases
- User feedback: *"Better matching accuracy than many existing comparison websites"*

---

## 🔮 Future Enhancements

- Support for additional platforms (Croma, Myntra, Meesho)
- Advanced AI-based product matching (NLP/embeddings)
- User login, wishlist, and price drop alerts
- Product review and rating analysis
- Cloud deployment (AWS / Render / Railway)

---

## 📚 References

1. [E-commerce Price Comparison Using Web Scraping — ResearchGate](https://www.researchgate.net/publication/374386196)
2. [IJISRT Research Paper](https://www.ijisrt.com/assets/upload/files/IJISRT23DEC258.pdf)

---

## 👨‍💻 Author

**Aditya Hegde**  
B.E. Information Science & Engineering  
CMR Institute of Technology, Bengaluru  
Visvesvaraya Technological University (VTU) — 2025–26
