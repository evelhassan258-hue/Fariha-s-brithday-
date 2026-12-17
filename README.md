# ফারিহার জন্মদিনের বই

## সেকশন

লক স্ক্রিন → স্বাগত ছবি ও বাংলা voice → বই → কেক → বেলুন → টাইম ক্যাপসুল → মজার কুইজ → ভাগ্যের চাকা → সারপ্রাইজ। স্বাগত ও প্রতিটি section-এর voice `voiceover` folder থেকে auto-play হবে। Wheel-এ দুই পর্বে মোট সাতটি নির্ধারিত spin আছে। Time Capsule ও Fun Quiz-এর উত্তর localStorage-এ saved থাকে।

## লোকালি চালান

এই folder-এ PowerShell খুলে চালান:

```powershell
python -m http.server 8080
```

তারপর `http://localhost:8080` খুলুন। বন্ধ করতে টার্মিনালে `Ctrl+C` চাপুন। ছবি ও ভিডিও `index.html`-এর মধ্যে embed করা, তাই site চালাতে অন্য asset file লাগে না।

## GitHub Pages

1. GitHub-এ একটি নতুন repository তৈরি করুন।
2. শুধু `index.html` repository-র root-এ upload করুন। GitHub-এর **Add file → Upload files** ব্যবহার করলেও হবে।
3. **Settings → Pages** খুলে **Deploy from a branch**, `main`, এবং `/(root)` বেছে **Save** করুন।
4. Pages যে URL তৈরি করবে, সেটি খুলে পরীক্ষা করুন।

## ভয়েস ও সেকশন অডিও

`voiceover` folder-এ WhatsApp voice/audio recordings রাখা আছে। প্রতিটি section entry-এর জন্য একটি recording auto-play হবে এবং section-এর নিচে text caption sink-এর মতো বদলাবে। Audio play/pause/ replay control নিচের voice dock-এ আছে। GitHub Pages-এ publish করার সময় `index.html` সহ `voiceover/` folder repository-তে upload করতে হবে।

## Gate ও গোপনীয়তা

Gate-এ পরপর পাঁচটি ভুল প্রচেষ্টার পর cooldown চালু হয়; পরের cooldown-গুলো বাড়ে। Passcode source-এ plaintext নয়, SHA-256 digest হিসেবে রাখা আছে। তবু GitHub Pages static hosting: HTML ও embedded media public, তাই client-side gate-কে পূর্ণ access control ধরা যাবে না। সত্যিকারের private hosting দরকার হলে server-side authentication বা access-controlled hosting ব্যবহার করুন। Passcode public README-তে রাখবেন না।
