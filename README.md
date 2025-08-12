# 🕵️‍♂️ Web Scraper Toolkit — Wikipedia & E-Commerce Data Extractor

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4-green.svg)](https://www.crummy.com/software/BeautifulSoup/)
[![Requests](https://img.shields.io/badge/Requests-2-orange.svg)](https://docs.python-requests.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A **powerful, lightweight, and easy-to-use scraping toolkit** to extract structured data from **Wikipedia articles** and **e-commerce product pages**.  
Perfect for **data collection, research, and automation projects**.  

---

## 📌 Features

✅ Scrape **Wikipedia articles** (titles, summaries, references, and infoboxes)  
✅ Extract **product details** from e-commerce sites (name, price, rating, reviews)  
✅ Built with **BeautifulSoup & Requests** — no heavy dependencies  
✅ Supports **CSV / JSON export**  
✅ Simple **modular structure** for easy extension to other sites  
✅ Includes **rate-limiting** to avoid blocking  

---

## 📂 Project Structure

```
📦 scraper-toolkit
 ┣ 📜 README.md
 ┣ 📜 requirements.txt
 ┣ 📜 main.py
 ┣ 📂 modules
 ┃ ┣ 📜 wikipedia_scraper.py
 ┃ ┗ 📜 ecommerce_scraper.py
 ┗ 📂 outputs
    ┣ 📜 wikipedia_data.csv
    ┗ 📜 products_data.json
```

---

## 🚀 Getting Started

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/scraper-toolkit.git
cd scraper-toolkit
```

### 2️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 3️⃣ Run the tool
```bash
python main.py
```

---

## ⚙️ Usage

### 🔹 Scraping Wikipedia
```python
from modules.wikipedia_scraper import scrape_wikipedia

data = scrape_wikipedia("Artificial Intelligence")
print(data)
```

### 🔹 Scraping E-Commerce Products
```python
from modules.ecommerce_scraper import scrape_product

product_url = "https://www.example.com/product/12345"
product_data = scrape_product(product_url)
print(product_data)
```

---

## 📊 Example Output

**Wikipedia:**
```json
{
    "title": "Artificial Intelligence",
    "summary": "Artificial intelligence (AI) is intelligence demonstrated by machines...",
    "references": ["https://en.wikipedia.org/wiki/..."],
    "infobox": {"Developer": "John McCarthy", "First appeared": "1956"}
}
```

**E-Commerce:**
```json
{
    "name": "Wireless Bluetooth Headphones",
    "price": "$49.99",
    "rating": "4.5",
    "reviews": "1,245"
}
```

---

## 🛠 Tech Stack

- **Python 3.8+**
- [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/) — HTML parsing  
- [Requests](https://docs.python-requests.org/) — HTTP requests  
- [Pandas](https://pandas.pydata.org/) — Data handling & export  

---

## 🤝 Contributing

Contributions are welcome!  
1. Fork the repo  
2. Create a new branch (`feature-new-scraper`)  
3. Commit changes  
4. Open a Pull Request  

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).

---

> 💡 **Pro Tip:** You can easily extend this tool to scrape blogs, news sites, or custom web pages by adding new modules.
