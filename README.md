# নামাজের সময়সূচী (Siddik)

একটি মোবাইল-ফ্রেন্ডলি বাংলা Prayer Times PWA। এটি HTML, CSS ও Vanilla JavaScript দিয়ে তৈরি।

## ফিচার
- AlAdhan API থেকে দৈনিক ও মাসিক নামাজের সময়
- GPS অথবা বাংলাদেশের ৮ বিভাগ ও ৬৪ জেলার ম্যানুয়াল নির্বাচন
- পরবর্তী নামাজের কাউন্টডাউন
- কিবলার bearing হিসাব
- AlQuran Cloud API থেকে আরবি কুরআন ও বাংলা অনুবাদ
- কয়েকটি পরিচিত দৈনন্দিন দোয়া
- ব্রাউজার নোটিফিকেশন (অ্যাপ/পেজ খোলা থাকলে)
- PWA install ও static asset caching

## লোকালি চালানো
সরাসরি `index.html` খুললে কিছু ব্রাউজারে GPS, service worker ও install সুবিধা কাজ করবে না। লোকাল HTTP সার্ভার চালান:

```bash
python -m http.server 8000
```

তারপর ব্রাউজারে `http://localhost:8000` খুলুন।

## বিনামূল্যে প্রকাশ
প্রজেক্টের সব ফাইল GitHub repository-তে আপলোড করে GitHub Pages চালু করা যায়। বিকল্প হিসেবে Netlify বা Cloudflare Pages-এর static hosting ব্যবহার করা যায়। GPS ও PWA-এর জন্য HTTPS প্রয়োজন; localhost-ও secure context হিসেবে কাজ করে।

## নামাজের সময়ের সেটিংস
- ডিফল্ট calculation method: Karachi (AlAdhan method 1)
- ডিফল্ট Asr school: Hanafi (school 1)
- ব্যবহারকারী Settings থেকে method ও Asr school পরিবর্তন করতে পারবেন।
- জেলা বেছে নিলে জেলা শহরের আনুমানিক কেন্দ্রীয় স্থানাঙ্ক ব্যবহার করা হয়; GPS আরও নির্দিষ্ট অবস্থান দেয়।
- API-র সময় স্থানীয় মসজিদের ঘোষিত সময়ের সঙ্গে কয়েক মিনিট ভিন্ন হতে পারে। স্থানীয় ইসলামিক কর্তৃপক্ষের সময়সূচি মিলিয়ে নিন।

## গুরুত্বপূর্ণ সীমাবদ্ধতা
- এটি প্রথম কার্যকর সংস্করণ। নোটিফিকেশন পেজ খোলা থাকলে চলে; ব্রাউজার বন্ধ থাকলে নির্ভরযোগ্য ব্যাকগ্রাউন্ড অ্যালার্মের জন্য server push এবং service-worker push subscription backend প্রয়োজন।
- কিবলা স্ক্রিন ভৌগোলিক bearing দেখায়; ফোনের orientation sensor calibration সব ডিভাইসে সমান নয়।
- Admin dashboard, user accounts, saved favorites এবং server-side push এই সংস্করণে অন্তর্ভুক্ত নয়। এগুলোর জন্য পরবর্তী পর্যায়ে backend/database যোগ করতে হবে।
- ইন্টারনেট প্রয়োজন; API data offline-এ পাওয়া যাবে না।

## ব্যবহৃত API
- Prayer times & Hijri date: https://aladhan.com/prayer-times-api
- Quran text & translation: https://alquran.cloud/api
