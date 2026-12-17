git add index.html video.mp4 README.md assets/moon-eye.png assets/surprise.jpg
git commit -m "Prepare birthday site"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
# ফারিহার জন্মদিনের বই

## লোকালি চালান

এই folder থেকে চালান:

```powershell
python -m http.server 8080
```

তারপর `http://localhost:8080` খুলুন। বন্ধ করতে টার্মিনালে `Ctrl+C` চাপুন। ছবি ও ভিডিও `index.html`-এর ভেতরেই embed করা, তাই অন্য asset file লাগবে না।

## GitHub Pages

1. GitHub-এ একটি নতুন repository তৈরি করুন।
2. শুধু `index.html` repository-র root-এ upload করুন। GitHub-এর **Add file → Upload files** ব্যবহার করলেও হবে।
3. **Settings → Pages** খুলে **Deploy from a branch**, `main`, এবং `/(root)` বেছে **Save** করুন।
4. Pages যে URL তৈরি করবে, সেটি খুলে পরীক্ষা করুন। Password আলাদা, ব্যক্তিগত মাধ্যমে পাঠান; public README বা repository-তে লিখবেন না।

## গোপনীয়তা

এই password screen হলো client-side surprise gate, পূর্ণ নিরাপত্তা নয়। GitHub Pages static হওয়ায় আগ্রহী কেউ HTML inspect করে gate এড়াতে এবং embedded media পেতে পারে। ব্যক্তিগত ছবি/ভিডিও সত্যিই গোপন রাখতে server-side authentication বা Cloudflare Access-এর মতো access-controlled hosting ব্যবহার করতে হবে।
