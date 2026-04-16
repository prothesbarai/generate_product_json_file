# 📦 Product JSON Generator (Beginner Friendly)
এই প্রোজেক্টটি Python ব্যবহার করে স্বয়ংক্রিয়ভাবে একাধিক **Product JSON Data**
তৈরি করার জন্য তৈরি করা হয়েছে।\

এই প্রোজেক্টটি এমনভাবে তৈরি করা হয়েছে যাতে **একদম beginner হলেও** আপনি
সহজে বুঝতে পারেন এবং ব্যবহার করতে পারেন।
 
------------------------------------------------------------------------

# 🚀 এই প্রোজেক্ট কী করে?

👉 এটি Python ব্যবহার করে **automatic product data তৈরি করে JSON file
আকারে save করে**\
👉 আপনি এটি ব্যবহার করতে পারবেন: - Flutter App Testing - API Testing -
Database Seed Data

------------------------------------------------------------------------

## 🚀 Features

✅ Random Product Data Generate\
✅ Multiple Images Support\
✅ Dynamic Pricing & Discount Calculation\
✅ Category / Subcategory / Tag System\
✅ Color & Size Variations\
✅ Stock, Featured, Published Control\
✅ Auto Date Generate (created_at, updated_at)\
✅ JSON File Auto Export

------------------------------------------------------------------------

# 🛠️ Requirements

-   Python 3.x

------------------------------------------------------------------------
## ⚙️ কিভাবে ব্যবহার করবেন

### 1️⃣ Clone / Download করুন

``` bash
git clone https://github.com/prothesbarai/generate_product_json_file
cd generate_product_json_file
```

# ⚙️ কিভাবে Run করবেন

``` bash
python script.py
```

Run করার পরে একটি file তৈরি হবে:

    products_10.json

------------------------------------------------------------------------

# 🔢 Product সংখ্যা পরিবর্তন

``` python
numberOfItemsProduct = 10
```

👉 এখানে সংখ্যা পরিবর্তন করলে আপনি যত খুশি Product তৈরি করতে পারবেন।

------------------------------------------------------------------------

# 🧠 পুরো Code Line-by-Line Explanation

------------------------------------------------------------------------

## 📌 1. Library Import

``` python
import json
import random
from datetime import datetime, timedelta
```

🔹 `json` → JSON file তৈরি করার জন্য\
🔹 `random` → Random data generate করার জন্য\
🔹 `datetime` → Date & Time তৈরি করার জন্য

------------------------------------------------------------------------

## 📌 2. Image URL List

``` python
photo_urls = ["url1", "url2", "url3"]
```

👉 এখানে কিছু image link রাখা হয়েছে\
👉 পরে random ভাবে এগুলো থেকে image নেওয়া হবে

------------------------------------------------------------------------

## 📌 3. Category & Other Lists

``` python
categories = [[1,2],[2,3]]
tags_list = ["trending","new"]
colors_list = ["red","blue"]
sizes_list = ["small","large"]
```

👉 এগুলো হচ্ছে predefined data\
👉 Random ভাবে এগুলো থেকে value নেওয়া হবে

------------------------------------------------------------------------

## 📌 4. Empty Product List

``` python
products = []
```

👉 সব product এখানে জমা হবে

------------------------------------------------------------------------

## 📌 5. Loop শুরু

``` python
for i in range(1, numberOfItemsProduct + 1):
```

👉 যতগুলো product বানাতে চাই, ততবার loop চলবে

------------------------------------------------------------------------

## 📌 6. Random Price Generate

``` python
price = random.uniform(50, 5000)
```

👉 ৫০ থেকে ৫০০০ এর মধ্যে random price তৈরি

------------------------------------------------------------------------

## 📌 7. Purchase Price

``` python
purchase_price = price * random.uniform(0.5, 0.9)
```

👉 cost price = selling price এর ৫০% - ৯০%

------------------------------------------------------------------------

## 📌 8. Discount System

``` python
discount = random.randint(0, 50)
discount_type = random.choice(["%", "amount"])
```

👉 discount random হবে\
👉 type হতে পারে: - percentage - fixed amount

------------------------------------------------------------------------

## 📌 9. Discount Calculation

``` python
if discount_type == "%":
    discounted_price = price * (1 - discount / 100)
else:
    discounted_price = price - discount
```

👉 Discount apply করে final price বের করা হয়

------------------------------------------------------------------------

## 📌 10. Image Generate

``` python
photos = random.sample(photo_urls, num_photos)
```

👉 random image select করা হয়

------------------------------------------------------------------------

## 📌 11. Tags Generate

``` python
tags = ",".join(random.sample(tags_list, num_tags))
```

👉 একাধিক tag string আকারে তৈরি হয়

------------------------------------------------------------------------

## 📌 12. Color & Size

``` python
colors = ",".join(random.sample(colors_list, num_colors))
variations = ",".join(random.sample(sizes_list, num_sizes))
```

👉 product variation তৈরি করা হয়

------------------------------------------------------------------------

## 📌 13. Category Select

``` python
category = random.choice(categories)
```

👉 random category assign

------------------------------------------------------------------------

## 📌 14. Stock System

``` python
stock_in = random.randint(0, 500)
```

👉 কতগুলো product available তা সেট করা হয়

------------------------------------------------------------------------

## 📌 15. Feature / Publish Logic

``` python
featured = 1 if random.random() < 0.2 else 0
published = 1 if random.random() < 0.95 else 0
```

👉 কিছু product featured হবে\
👉 বেশিরভাগ publish থাকবে

------------------------------------------------------------------------

## 📌 16. Date Generate

``` python
created_at = datetime.now()
```

👉 product create date

------------------------------------------------------------------------

## 📌 17. Final Product Object

``` python
product = {
    "name": "Product 1",
    "price": price
}
```

👉 সব data একত্রে object বানানো হয়

------------------------------------------------------------------------

## 📌 18. List এ Add

``` python
products.append(product)
```

👉 product list এ যোগ করা হয়

------------------------------------------------------------------------

## 📌 19. JSON File Save

``` python
with open("products.json", "w") as f:
    json.dump(output, f, indent=2)
```

👉 সব data file এ save হয়

------------------------------------------------------------------------

# 📄 Output Example

``` json
{
  "name": "Product 1",
  "price": 500,
  "discount": 10
}
```

------------------------------------------------------------------------

# 🎯 Summary

👉 এই script automatically: - Product তৈরি করে - Random data দেয় - JSON
file বানায়

------------------------------------------------------------------------

# ❤️ Author

👤 Prothes Barai

------------------------------------------------------------------------
