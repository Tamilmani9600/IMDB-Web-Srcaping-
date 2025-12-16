# IMDb Top 250 Movies Scraper 🎬📊

This project scrapes the **IMDb Top 250 Movies** list using **Python, Requests, and BeautifulSoup**, and saves the extracted data into an **Excel file** for easy analysis.

---

## 📌 Project Description

The script automatically:

* Sends an HTTP request to the IMDb Top 250 page
* Parses the HTML content using BeautifulSoup
* Extracts the following details for each movie:

  * Rank
  * Movie Title
  * IMDb Rating
  * Release Year
* Saves the collected data into an **Excel (.xlsx) file**

This project is ideal for **web scraping practice**, **data analysis beginners**, and **portfolio projects**.

---

## 🛠️ Technologies Used

* Python 3
* Requests
* BeautifulSoup (bs4)
* Pandas
* Regular Expressions (re)

---

## 📂 Project Structure

```
📁 imdb-top-250-scraper
│
├── imdb_scraper.py        # Main Python script
├── imdb_top_250.xlsx     # Output Excel file
├── README.md             # Project documentation
```

---

## ⚙️ Installation & Setup

1. **Clone the repository**

```bash
git clone https://github.com/your-username/imdb-top-250-scraper.git
cd imdb-top-250-scraper
```

2. **Install required libraries**

```bash
pip install requests beautifulsoup4 pandas
```

---

## ▶️ How to Run the Script

```bash
python imdb_scraper.py
```

After successful execution:

* An Excel file named **`imdb_top_250.xlsx`** will be created
* The file will contain the IMDb Top 250 movie list

---

## 📊 Output Columns

| Column | Description           |
| ------ | --------------------- |
| Rank   | Movie ranking on IMDb |
| Title  | Movie title           |
| Rating | IMDb user rating      |
| Year   | Release year          |

---

## ⚠️ Important Notes

* IMDb may block frequent requests — use responsibly
* Headers are added to mimic a real browser
* Website structure changes may break the scraper
* This project is intended for **educational purposes only**

---

## 🚀 Future Enhancements

* Export data to CSV format
* Add genre, director, and runtime
* Schedule automatic scraping
* Add basic data visualization

---

## 👤 Author

**Tamil mani Elangovan**
Aspiring Data Analyst | Python Developer

---

## ⭐ Support

If you found this project helpful, please ⭐ star the repository on GitHub!
