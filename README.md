# Daraz E-Commerce Web Scraper & Data Pipeline 🛒📊

An automated, anti-bot resilient web scraper for **Daraz.pk** built with Python, `undetected-chromedriver`, `BeautifulSoup4`, and `Pandas`. Designed for Data Science research and web data extraction, this tool extracts high-level search results as well as granular product details (prices, seller ratings, shipping fees, materials, and return policies) while bypassing modern anti-bot detection and captcha checks.

---

## 🌟 Features

- **Listing-Level Scraping**: Automatically traverses catalog search results to collect product titles, URLs, sales volume (`Items Sold`), and preview rating counts.
- **Deep Product Page Crawling**: Visits individual product detail pages (PDP) to harvest detailed metadata.
- **Anti-Bot Bypass**: Uses `undetected-chromedriver` alongside dynamic humanized scrolling routines to evade Daraz's bot detection.
- **Key Metadata Extracted**:
  - 💰 Current Price, Original Price, and Discount
  - ⭐ Product Ratings, Review Counts, and Seller Rating
  - 🚚 Shipping Fee and Estimated Delivery Duration
  - 🏷️ Brand Identification & Keyword-Based Material Extraction (e.g., Fleece, Cotton, Polyester)
  - 🛡️ Return Policy and Warranty Status
- **Structured Data Export**: Normalizes, cleans, and exports scraped data into a structured `.csv` format ready for exploratory data analysis (EDA).

---

## 🛠️ Tech Stack

- **Language**: Python 3.8+
- **Automation & Anti-Detection**: `undetected-chromedriver`, `Selenium`
- **Parsing**: `BeautifulSoup4`, `re` (Regular Expressions)
- **Data Structuring**: `Pandas`

---

## 📁 Repository Structure

```text
├── daraz_scraper.py      # Main scraping script
├── requirements.txt      # Dependencies
├── daraz_products.csv    # Generated dataset sample
└── README.md             # Project documentation
```

---

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/daraz-ecommerce-scraper.git
cd daraz-ecommerce-scraper
```

### 2. Set Up Virtual Environment (Optional but Recommended)
```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Required Libraries
```bash
pip install -r requirements.txt
```

---

## 💻 Usage

Run the main scraper:
```bash
python daraz_scraper.py
```

### Scraping Configurations
Adjust search terms and scraping limits inside `daraz_scraper.py`:
```python
BASE_URL = "https://www.daraz.pk/catalog/?q=track+suit"  # Query term
MAX_DETAIL_PAGES = 10                                  # Number of detail pages to process
START_PAGE = 1                                         # Catalog start page
END_PAGE = 1                                           # Catalog end page
OUTPUT_FILE = "daraz_products.csv"                      # Output CSV name
```

---

## 📊 Dataset Schema

| Field | Description |
| :--- | :--- |
| `Product Name` | Title of the product listing |
| `Product URL` | Direct link to the product page |
| `Items Sold` | Sales count (e.g., `100+ sold`) |
| `Listing Preview Reviews` | Review count shown on search catalog |
| `Description` | Extracted product description snippet |
| `Brand` | Product brand name or 'No Brand' |
| `Material` | Detected material keyword from product copy |
| `Current Price` | Selling price |
| `Original Price` | Original price prior to discount |
| `Discount` | Discount percentage / amount |
| `Seller Rating` | Seller positive rating score |
| `Rating` | Product average star rating |
| `Total Reviews Count` | Total confirmed customer review count |
| `Delivery Charges` | Shipping fee or 'Free' |
| `Delivery Time` | Estimated delivery window |
| `Return Policy` | Easy return policy eligibility |
| `Warranty` | Warranty coverage status |

---

## ⚖️ Disclaimer

This repository was developed strictly for academic and educational purposes as part of a Data Science coursework assignment. Please ensure compliant usage by reviewing Daraz's Terms of Service and `robots.txt`.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for details.
