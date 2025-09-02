# 🗂 NLD Programs Data Crawler

Crawl data from [https://www.nld.org/programs](https://www.nld.org/programs) by ZIP code.

## 📋 Output Fields

- 🏷 **Name**
- 🏠 **Street Address**
- 🌆 **City**
- 🗺 **State**
- 📮 **Zip code**
- 📞 **Phone number**
- 🔍 **Search zipcode**

## 📝 Notes

- ZIP codes are taken from [USPS ZIP Code Lookup](https://postalpro.usps.com/ZIP_Locale_Detail).
- Data is exported to **Excel**.
- Crawling is done in **batches** to handle large datasets.
- Only include the **cleaned JSON file** in Git.
