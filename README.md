[Grubhub Restaurant Reviews Scraper](https://apify.com/easyapi/grubhub-restaurant-reviews-scraper?fpr=data)

## 🎯 Overview

Extract detailed customer reviews and ratings from any Grubhub restaurant page. This powerful scraper collects comprehensive review data including ratings, reviewer information, order details, menu items, and sentiment analysis.

## ✨ Features

- 🔍 Scrapes detailed review information from Grubhub restaurant pages
- ⭐ Captures star ratings and review content
- 👤 Includes reviewer details (name, type, review count)
- 📊 Provides order accuracy and food quality metrics
- 🍜 Lists ordered menu items
- 📅 Includes review and order timestamps
- 😊 Includes sentiment analysis
- 💪 Built-in proxy rotation and anti-blocking measures

## 💡 Use Cases

- Market research and competitor analysis
- Restaurant performance monitoring
- Customer satisfaction tracking
- Menu item popularity analysis
- Review sentiment trending

## 🔧 Input Parameters

- `restaurantUrls`: Array of Grubhub restaurant URLs to scrape
- `maxItems`: Maximum number of reviews to collect (optional)
- `proxyConfiguration`: Proxy settings (optional)

## 📦 Output

Detailed JSON format containing:

- Restaurant URL
- Review content and rating
- Reviewer information
- Order details and timestamps
- Menu items ordered
- Sentiment analysis
- Customer feedback metrics

## 💪 Benefits

- Reliable and efficient data collection
- Rich, structured review data
- Built-in rate limiting and retry mechanism
- Automatic proxy rotation
- Production-ready stability

## 🎮 Sample Usage

### Input Example

A full explanation of an input example in JSON.

```
{
    "restaurantUrls": [
        "https://www.grubhub.com/restaurant/noodle-world-1935-s-atlantic-blvd-monterey-park/2249885/"
    ],
    "maxItems": 50
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "restaurantUrl": "https://www.grubhub.com/restaurant/noodle-world-1935-s-atlantic-blvd-monterey-park/2249885/",
        "content": "I love the variety and the food is always great",
        "reviewer": "Maria",
        "star_rating": 5,
        "diner_type": "Regular",
        "review_count": 2,
        "review_created_date": 1735333733067,
        "order_placed_time": 1735328684418,
        "reviewer_last_order_from_customer_date": 0,
        "id": "c6c459b0-c496-11ef-99b1-9b2490cb3d38",
        "brand": "grubhub",
        "sentiment": "Positive",
        "responses": [],
        "menu_items": [
            {
                "id": "20522860476",
                "name": "THAI COFFEE"
            },
            {
                "id": "20522860413",
                "name": "21. Seafood Tom Yum."
            }
        ],
        "facet_responses": {
            "order_accuracy": "Yes",
            "food_quality": "Yes"
        }
    },
    ...
]
```

## Related Actors

- 🍽️ [Grubhub Restaurant Scraper](https://apify.com/easyapi/grubhub-restaurant-scraper) - Extract restaurant data including menus, prices, ratings, and delivery information
- 🍽️ [Uber Eats Store Search Scraper](https://apify.com/easyapi/uber-eats-store-search-scraper) - Get comprehensive restaurant data from Uber Eats search results
- 🍽️ [Zomato Restaurant Reviews Scraper](https://apify.com/easyapi/zomato-restaurant-reviews-scraper) - Extract detailed restaurant reviews with ratings and user information
- 🛍️ [Myntra Reviews Scraper](https://apify.com/easyapi/myntra-reviews-scraper) - Extract detailed review data including ratings, comments and user info
- 🛍️ [Flipkart Review Scraper](https://apify.com/easyapi/flipkart-review-scraper) - Scrape detailed product reviews with ratings, comments and user information
- 🛍️ [Noon.com Reviews Scraper](https://apify.com/easyapi/noon-com-reviews-scraper) - Extract customer feedback, ratings and review images
- 🏨 [Hotels.com Review Scraper](https://apify.com/easyapi/hotels-com-review-scraper) - Scrape detailed hotel reviews including ratings and management responses
- 🏨 [TripAdvisor Reviews Scraper](https://apify.com/easyapi/tripadvisor-reviews-scraper) - Extract detailed hotel reviews with comprehensive data and user information
- 🛍️ [Etsy Reviews Scraper](https://apify.com/easyapi/etsy-reviews-scraper) - Scrape product reviews with ratings, text and reviewer information
- 🛍️ [Meesho Reviews Scraper](https://apify.com/easyapi/meesho-reviews-scraper) - Extract product reviews including ratings, comments and review images
- 🎮 [Steam Reviews Scraper](https://apify.com/easyapi/steam-reviews-scraper) - Collect comprehensive review data including helpfulness and play time
- 📱 [App Store Reviews Scraper](https://apify.com/easyapi/app-store-reviews-scraper) - Extract user reviews from the App Store with customizable options
- 🛍️ [Lidl Reviews Scraper](https://apify.com/easyapi/lidl-reviews-scraper) - Extract detailed review data including ratings and author info
- 🧖‍♀️ [Treatwell Reviews Scraper](https://apify.com/easyapi/treatwell-reviews-scraper) - Scrape salon & spa reviews with detailed ratings and treatment info
- 🏨 [Booking Reviews Scraper](https://apify.com/easyapi/booking-reviews-scraper) - Extract guest reviews, ratings and booking information
- 🎬 [IMDB Reviews Scraper](https://apify.com/easyapi/imdb-reviews-scraper) - Extract detailed user reviews, ratings and engagement metrics
- 📚 [Goodreads Review Scraper](https://apify.com/easyapi/goodreads-review-scraper) - Extract book reviews with ratings and user information