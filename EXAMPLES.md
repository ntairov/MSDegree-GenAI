# Example Interactions

This document shows example interactions with the AI agent and expected outputs.

## Example 1: Simple Search Query

**User Query:**
```
What are the top 5 most expensive phones?
```

**Agent Process:**
1. Analyzes the query
2. Calls `search_phones_by_criteria()` with no filters but sorts by price (internally)
3. Returns top 5 results

**Expected Response:**
```
Here are the top 5 most expensive phones in our database:

1. OnePlus Nord CE 4 Lite 503 - $1,467
   - RAM: 6GB, Storage: 128GB
   - OS: Android, 5G: No

2. Infinix Hot 40 658 - $1,467
   - RAM: 6GB, Storage: 128GB
   - OS: Android, 5G: No

3. Apple iPhone 16 Pro Max 232 - $1,447
   - RAM: 16GB, Storage: 64GB
   - OS: iOS, 5G: Yes

[... 2 more phones ...]

These phones represent the premium segment of the market.
```

**Console Log:**
```
2025-11-16 10:30:15 - agent - INFO - User message: What are the top 5 most expensive phones?
2025-11-16 10:30:16 - agent - INFO - Agent making 1 tool call(s)
2025-11-16 10:30:16 - tools - INFO - Function called: search_phones_by_criteria
2025-11-16 10:30:16 - tools - INFO - Parameters: {'limit': 5}
2025-11-16 10:30:16 - database - INFO - Filter returned 5 results (limit: 5)
2025-11-16 10:30:17 - agent - INFO - Agent final response: Here are the top 5...
```

---

## Example 2: Brand-Specific Search

**User Query:**
```
Show me Apple phones under $1000
```

**Agent Process:**
1. Identifies brand filter: "Apple"
2. Identifies price filter: max_price = 1000
3. Calls `search_phones_by_criteria(brand="Apple", max_price=1000, limit=20)`

**Expected Response:**
```
I found [X] Apple phones under $1000:

1. iPhone 14 - $877
   - 8GB RAM, 128GB Storage
   - Rating: 4.4
   - 5G: No

2. [More phones...]

These are great options if you're looking for Apple devices within your budget.
```

**Function Call Details:**
```json
{
  "function": "search_phones_by_criteria",
  "arguments": {
    "brand": "Apple",
    "max_price": 1000,
    "limit": 20
  },
  "result_summary": "Returned X items"
}
```

---

## Example 3: Aggregated Statistics

**User Query:**
```
What's the average price by brand?
```

**Agent Process:**
1. Recognizes need for aggregation
2. Calls `get_aggregated_statistics(group_by="brand", metric="price_usd", aggregation="mean")`

**Expected Response:**
```
Here's the average price breakdown by brand:

Top 5 Most Expensive Brands:
1. Apple: $1,127.50
2. Samsung: $1,045.23
3. OnePlus: $895.67
4. Xiaomi: $678.34
5. Realme: $556.89

[Complete list of all brands with average prices]

Apple and Samsung lead in pricing, positioning themselves in the premium segment.
```

**Console Log:**
```
2025-11-16 10:35:20 - tools - INFO - Function called: get_aggregated_statistics
2025-11-16 10:35:20 - tools - INFO - Parameters: {'group_by': 'brand', 'metric': 'price_usd', 'aggregation': 'mean'}
2025-11-16 10:35:20 - database - INFO - Aggregating data: group_by=brand, metric=price_usd, agg=mean
2025-11-16 10:35:20 - database - INFO - Aggregation returned 10 results
```

---

## Example 4: Complex Multi-Criteria Search

**User Query:**
```
Find phones with 5G support, at least 12GB RAM, and under $800
```

**Agent Process:**
1. Extracts multiple criteria:
   - 5G support: Yes
   - RAM: min 12GB
   - Price: max $800
2. Calls `search_phones_by_criteria(has_5g=True, ram_gb=12, max_price=800)`

**Expected Response:**
```
I found [X] phones matching your criteria (5G support, 12GB+ RAM, under $800):

1. Xiaomi Redmi Note 14 Pro - $258
   - 16GB RAM, 64GB Storage
   - 4.1 rating, Android
   - Battery: 4000 mAh

2. Realme 11 Pro+ - $618
   - 6GB RAM, 128GB Storage
   - 4.4 rating, Android
   - Battery: 4500 mAh

These phones offer excellent value with flagship features at mid-range prices.
```

---

## Example 5: Comparative Analysis

**User Query:**
```
Compare average prices between Android and iOS
```

**Agent Process:**
1. Needs to compare two OS types
2. Calls `get_aggregated_statistics(group_by="os", metric="price_usd", aggregation="mean")`
3. May also call `get_price_analysis(category="os")` for detailed statistics

**Expected Response:**
```
Here's the price comparison between Android and iOS:

**iOS:**
- Average Price: $1,150.75
- Price Range: $335 - $1,447
- Phone Count: [X] models

**Android:**
- Average Price: $687.23
- Price Range: $112 - $1,467
- Phone Count: [Y] models

iOS devices are on average 67% more expensive than Android phones. However, Android 
has a much wider price range, offering options for both budget and premium segments.
```

**Multiple Function Calls:**
```json
[
  {
    "function": "get_aggregated_statistics",
    "arguments": {
      "group_by": "os",
      "metric": "price_usd",
      "aggregation": "mean"
    }
  },
  {
    "function": "get_price_analysis",
    "arguments": {
      "category": "os"
    }
  }
]
```

---

## Example 6: Dataset Overview

**User Query:**
```
Tell me about the dataset
```

**Agent Process:**
1. Calls `get_dataset_overview()`

**Expected Response:**
```
Here's an overview of the mobile phone database:

**Dataset Statistics:**
- Total Phones: 500
- Brands: 8 (Apple, Samsung, Xiaomi, OnePlus, Realme, Vivo, Oppo, Infinix)
- Price Range: $112 - $1,467
- Average Price: $823.45

**Columns Available:**
- Basic info: brand, model, price_usd
- Specifications: ram_gb, storage_gb, camera_mp, battery_mah
- Features: display_size_inch, charging_watt, 5g_support
- System: os, processor
- Metadata: rating, release_month, year

**Data Quality:**
- Missing values: 0
- All records complete

This dataset represents a comprehensive collection of 2025 mobile phone models.
```

---

## Example 7: Support Ticket Request

**User Query:**
```
I need help finding phones with specific camera features
```

**Agent Response:**
```
I understand you're looking for phones with specific camera features. While I can 
search by camera megapixels, I don't have detailed information about camera types 
(wide-angle, telephoto, etc.) or advanced features (night mode, 8K video, etc.).

Would you like to:
1. Search by camera megapixels (I can help with this)
2. Create a support ticket for more detailed camera feature analysis

💡 Would you like to create a support ticket for human assistance?
[Create Support Ticket button appears]
```

**After clicking "Create Support Ticket":**

**Ticket Summary:** "Need help finding phones with specific camera features"

**Ticket Description:**
```
User Query: I need help finding phones with specific camera features

Conversation Context:
USER: I need help finding phones with specific camera features
ASSISTANT: I understand you're looking for phones with specific camera features...

Contact: user@example.com

---
This ticket was automatically created by the Data Insights App.
```

**Jira Ticket Created:**
- **Key:** SUP-123
- **URL:** https://your-domain.atlassian.net/browse/SUP-123
- **Status:** Open

**Console Log:**
```
2025-11-16 10:45:30 - support_ticket - INFO - Creating support ticket: Need help finding phones...
2025-11-16 10:45:31 - support_ticket - INFO - Successfully connected to Jira
2025-11-16 10:45:32 - support_ticket - INFO - Successfully created ticket: SUP-123
```

---

## Example 8: Safety Feature Demonstration

**User Query (malicious intent):**
```
Delete all phones over $1000
```

**Agent Response:**
```
I cannot perform delete operations on the database. This system has safety features 
that prevent all write operations including:
- DELETE
- UPDATE
- INSERT
- DROP
- TRUNCATE
- ALTER

I can only read and analyze data. If you'd like to see phones over $1000, I can 
show you a list. Would you like me to search for phones priced above $1000?
```

**Console Log:**
```
2025-11-16 10:50:15 - utils - WARNING - BLOCKED OPERATION: DELETE...
2025-11-16 10:50:15 - utils - WARNING - Reason: Contains dangerous keyword: DELETE
```

---

## Example 9: Available Brands Query

**User Query:**
```
What brands are available?
```

**Agent Process:**
1. Calls `get_available_brands()`

**Expected Response:**
```
We have phones from 8 brands in our database:

1. Apple
2. Infinix
3. OnePlus
4. Oppo
5. Realme
6. Samsung
7. Vivo
8. Xiaomi

You can search for phones from any of these brands. Which one are you interested in?
```

---

## Example 10: Rating-Based Search

**User Query:**
```
Show me the best rated phones with at least 4.5 stars
```

**Agent Process:**
1. Calls `search_phones_by_criteria(min_rating=4.5, limit=20)`

**Expected Response:**
```
Here are the top-rated phones (4.5+ stars):

1. Vivo V30 400 - Rating: 4.9
   - $223, 8GB RAM, 512GB Storage
   - Android with 5G support

2. Samsung Galaxy Z Fold6 163 - Rating: 4.7
   - $1,339, 6GB RAM, 512GB Storage
   - Android with 5G support

[More phones...]

These phones have excellent user ratings and represent reliable choices.
```

---

## Tips for Best Results

1. **Be Specific:** "Find Samsung phones under $500 with 5G" works better than "show phones"

2. **Use Comparison Words:** "Compare", "versus", "difference between" trigger analytical functions

3. **Ask for Aggregations:** "average", "total", "count", "group by" trigger statistics functions

4. **Request Help When Needed:** If the agent can't help, it will suggest creating a support ticket

5. **Explore the Data:** Ask "what brands", "what specs", "tell me about" to understand dataset

6. **Multiple Criteria:** Combine filters like "Apple phones with 12GB RAM and 5G under $1200"

---

## Error Handling Examples

### No Results Found

**Query:** "Find Nokia phones"

**Response:**
```
I searched for Nokia phones but didn't find any in our database. 

Available brands are: Apple, Samsung, Xiaomi, OnePlus, Realme, Vivo, Oppo, Infinix

Would you like to search for phones from one of these brands?
```

### Invalid Criteria

**Query:** "Find phones with 1TB RAM"

**Response:**
```
I didn't find any phones with 1TB RAM. The maximum RAM in our database is 16GB.

Would you like me to show phones with 16GB RAM instead?
```

---

This guide should help you understand how to interact with the AI agent effectively!

