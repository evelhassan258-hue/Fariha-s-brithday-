# ফারিহার জন্মদিনের বই

## সেকশন

লক স্ক্রিন → হ্যাপি বার্থডে ফারিয়া’স ওয়ার্ল্ড welcome popup → বই → কেক → বেলুন → ভাগ্যের চাকা → টাইম ক্যাপসুল → মজার কুইজ → ফারিহা রান: কেক ও বেলুন উৎসব → সারপ্রাইজ। Welcome popup-এ 7.18 recording বাজবে; বই, কেক ও বেলুনে 7.25, 7.28 ও 7.31 recording বাজবে। Time Capsule poster-এ 7.34 এবং Quiz poster-এ 7.36 recording শেষ হলে Continue সক্রিয় হবে। ভাগ্যের চাকা poster popup-এ 11.39.48 AM recording বাজে এবং ফারিহা গেম ওয়ার্ল্ড popup-এ 1.48.54 PM recording বাজে; playback শেষ না হওয়া পর্যন্ত Continue locked থাকে। সিরিজের cross বোতাম দিয়ে voice skip করে সরাসরি সেকশনে যাওয়া যায়। সারপ্রাইজে কোনো popup নেই; ribbon ও existing surprise-এর সাথে 11.43.07 AM voice সরাসরি বাজে। Arcade-এর run stats শুধু memory-তে থাকে। Wheel-এ দুই পর্বে মোট সাতটি নির্ধারিত spin আছে। Time Capsule ও Fun Quiz-এর উত্তর localStorage-এ saved থাকে।

## লোকালি চালান

এই folder-এ PowerShell খুলে চালান:

```powershell
python -m http.server 8080
```

তারপর `http://localhost:8080` খুলুন। বন্ধ করতে টার্মিনালে `Ctrl+C` চাপুন। 3D arcade-এর জন্য Three.js CDN থেকে লোড হয়, তাই প্রথমবার খেলতে internet connection লাগবে।

## GitHub Pages

1. GitHub-এ একটি নতুন repository তৈরি করুন।
2. `index.html`, `assets/`, `video.mp4`, এবং `voiceover/` folder repository-র root-এ upload করুন। GitHub-এর **Add file → Upload files** ব্যবহার করলেও হবে।
3. **Settings → Pages** খুলে **Deploy from a branch**, `main`, এবং `/(root)` বেছে **Save** করুন।
4. Pages যে URL তৈরি করবে, সেটি খুলে পরীক্ষা করুন।

## ভয়েস ও সেকশন অডিও

`assets/birthday-world-welcome.jpg` welcome poster; `assets/time-capsule-world.jpg`, `assets/quiz-world.jpg`, `assets/game-world.jpg` ও `assets/wheel-birthday-special.jpeg` নতুন poster; `voiceover/`-এ phone-compatible MP3 recordings; এবং `video.mp4` cake popup video। Recorded intro-তে voice চলাকালে Continue locked থাকে এবং MP3-এর আসল `ended` event পাওয়ার পর খোলে। GitHub Pages-এ publish করার সময় `index.html`, `assets/`, `video.mp4`, এবং `voiceover/` folder একই repository root-এ upload করতে হবে।

## Gate ও গোপনীয়তা

ভয়েস dock bottom navigation-এর উপর পড়লেও navigation click intercept করবে না।

Gate-এ পরপর পাঁচটি ভুল প্রচেষ্টার পর cooldown চালু হয়; পরের cooldown-গুলো বাড়ে। Correct passcode input `.trim().toUpperCase().replace(/\s+/g, ' ')` দিয়ে normalize হয়ে compare করা হয়। GitHub Pages static hosting হওয়ায় HTML ও embedded media public; client-side gate-কে পূর্ণ access control ধরা যাবে না। সত্যিকারের private hosting দরকার হলে server-side authentication বা access-controlled hosting ব্যবহার করুন।
