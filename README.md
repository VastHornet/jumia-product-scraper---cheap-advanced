[Jumia Product Scraper   Cheap Advanced](https://apify.com/scrapestorm/jumia-product-scraper---cheap-advanced?fpr=data)

## 🛍️ Jumia Product Scraper 📦🌍

The Jumia Product Scraper is a powerful tool built to extract structured product data from the Jumia online marketplace, which operates in multiple African countries. Whether you're monitoring product trends, building a product catalog, or analyzing e-commerce competition, this scraper helps you collect real-time, structured listings with ease.

## 🔍 What It Does

Simply provide a Jumia search or filter URL, and the scraper will fetch:

✅ All products listed on the page (up to the limit you specify)
✅ Detailed data for each product, including:
📦 Field Descriptions:

```
🆔 sku – Unique product ID

🏷️ name – Raw product name

🖼️ displayName – Display name (marketing format)

🏢 brand – Product brand

🧾 sellerId – Seller's ID

📂 categories – List of categories

💰 prices – Price details including:

    rawPrice – Numeric price

    price – Formatted price (e.g. ₦ 10,895)

    oldPrice – Previous price

    discount – Discount percentage

    priceEuro, taxEuro, oldPriceEuro, discountEuro – Euro equivalents (if available)

🏷️ tags – Jumia product tags

⭐ rating.average – Average product rating

👥 rating.totalRatings – Number of ratings

🖼️ image – Main image URL

📢 isSponsored – Is the product sponsored?

🔗 url – Product page URL

🛒 isBuyable – Is the product currently purchasable?

🧪 simples – Product variations

🎯 selectedVariation – Default variation

💖 wishlist.added – Is it in the wishlist?

❌ wishlist.removeUrl – URL to remove from wishlist
```

## 🛠 How to Use the Scraper

Using this scraper is simple—even for non-developers:

1. Clone the repository or deploy it via Apify or your preferred scraping platform.
2. Provide the Jumia search URL with any desired filters or keywords.
3. Set the maxitems to limit how many products you want.
4. Start the scraper and wait for the run to complete.
5. Export your data in:

```
JSON

 CSV

 Excel

 XML

 HTML
```

## 💰 Pricing

This scraper uses a pay-per-month model. You’re only charged for successful results.

- **Price**: $19.49 per month.

## Related Actors

If you're interested in other social media (Facebook, YouTube, Pinterest & more) or real estate Actors:

- [PropertyFinder Search Scraper 🏡 🏘️ - Cheap](https://apify.com/scrapestorm/propertyfinder-search-scraper---cheap)
- [PropertyFinder Agent - Cheap 🏷️ 🏠👨‍💼](https://apify.com/scrapestorm/propertyfinder-agent---cheap)
- [Bayut Search Scraper 🏠](https://apify.com/scrapestorm/bayut-search-scraper---cheap)
- [🛍️ Dubizzle Search Scraper - Cheap 🏷️](https://apify.com/scrapestorm/dubizzle-search-scraper---cheap)
- [Zillow Agent Scraper (All-in-one) 🏡📧📞🤖](https://apify.com/scrapestorm/zillow-agent-scraper-all-in-one)
- [Facebook Comments Scraper (All-in-One) 💬](https://apify.com/scrapestorm/facebook-comments-scraper-all-in-one)
- [Facebook Likes Scraper (Fast & Cheap) 👍 🌟](https://apify.com/scrapestorm/facebook-likes-scraper-fast-cheap)
- [Pinterest Profiles Search Scraper 🖼️👥🔍](https://apify.com/scrapestorm/pinterest-profiles-search-scraper)
- [Pinterest Boards Search Scraper 🎨🔍](https://apify.com/scrapestorm/pinterest-boards-search-scraper)
- [Pinterest Pins/Videos Search Scraper 🎨🔍](https://apify.com/scrapestorm/pinterest-pins-videos-search-scraper)
- [YouTube Scraper (By Keyword) - ⭐⭐⭐⭐⭐ Fast & cheap](https://apify.com/scrapestorm/youtube)
- [YouTube Scraper (By Keyword) - ⭐ Fast & cheap - Result](https://apify.com/scrapestorm/youtube-scraper-by-keyword---fast-cheap---resultl)
- [Youtube Channel Scraper](https://apify.com/scrapestorm/youtube-channel-scraper)
- [Youtube Shorts Scraper 📺 (Rental) - Fast & cheap](https://apify.com/scrapestorm/youtube-shorts-scraper-rental---fast-cheap)
- [YouTube Transcript Video Scraper 📝 (⚡ Fast & 💸 Cheap)](https://apify.com/scrapestorm/youtube-transcript-videos)
- [Youtube Playlist Scraper 🎵 - Rental (Fast & cheap)](https://apify.com/scrapestorm/youtube-playlist-scraper---rental-fast-cheap)
- [Zillow (Find a Home Improvement Agent) 🛠️)](https://apify.com/scrapestorm/zillow-find-a-home-improvement-agent)

---

## 💡 Why Use This Scraper?

- 📈 Market Analysis – Track pricing, brand popularity, and product availability
- 🤖 Competitor Monitoring – Analyze competitor listings and promotional strategies
- 🛒 Product Sourcing – Discover trending or discounted items
- 🧠 E-commerce Intelligence – Build datasets for research, dashboards, or automation

## 📥 Input Schema

Input example for scraping Jumia products:

```
{
  "url": "https://www.jumia.com.ng/catalog/?q=iphone",
  "maxitems": 130
}
```

Input Fields:

- 🔗 url (string, required) – The Jumia product search URL
- 🔢 maxitems (integer, optional) – Maximum number of items to scrape (default: 100)
- 🌍 Note: The scraper works with any Jumia country site, including Nigeria, Kenya, Egypt, Ghana, Uganda, Côte d'Ivoire, Morocco, and more.

## Output for Jumia Products Scraper

```
{
  "sku": "K9870MI3RUB77NAFAMZ",
  "name": "Dual Wireless Lapel Microphone",
  "displayName": "K9 Dual Wireless Lapel Microphone Lavalier Tie Mic...",
  "brand": "K9",
  "sellerId": 9550,
  "categories": ["Musical Instruments", "Microphones"],
  "prices": {
    "rawPrice": "10895.00",
    "price": "₦ 10,895",
    "priceEuro": "6.03",
    "taxEuro": "0.42",
    "oldPrice": "₦ 29,995",
    "oldPriceEuro": "16.61",
    "discount": "64%",
    "discountEuro": "10.58"
  },
  "tags": "APWK|CP_UN100|JA",
  "rating": {
    "average": 4.2,
    "totalRatings": 642
  },
  "image": "https://ng.jumia.is/unsafe/fit-in/300x300/product.jpg",
  "isSponsored": false,
  "url": "/k9-dual-wireless-lapel-microphone-255326182.html",
  "isBuyable": true,
  "simples": [...],
  "selectedVariation": "K9870MI3RUB77NAFAMZ-387610871",
  "wishlist": {
    "added": false,
    "removeUrl": "/wishlist/remove/K9870MI3RUB77NAFAMZ/"
  }
}
```

## 📫 Support

😊 Leave us a star ⭐ if you are satisfied with the product!
🌍 For any questions, specific needs or issues, please reach out through Apify's platform or via email - [Storm_Scraper 🌪️🌩️](https://apify.com/scrapestorm)