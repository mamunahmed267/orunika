# Orunika — প্রাথমিক সংস্করণ

## চালানো
- `index.html` ফাইলটি ব্রাউজারে খুলে UI পরীক্ষা করা যাবে।
- PWA/offline install-এর জন্য ফোল্ডারটি HTTPS-এ হোস্ট করুন, তারপর Chrome-এর Install app ব্যবহার করুন।
- Android APK তৈরির জন্য Node.js ও Android Studio লাগবে:
  1. `npm install`
  2. `npx cap add android`
  3. `npx cap sync android`
  4. `npx cap open android`
  5. Android Studio থেকে Build > Build APK(s)

## গুরুত্বপূর্ণ সীমাবদ্ধতা
এটি একটি কার্যকর প্রোটোটাইপ। বই, কভার, অধ্যায়, PIN এবং ব্যাকআপ ব্রাউজারের localStorage-এ থাকে। PIN কেবল এই ডিভাইসে সাধারণ UI gate; এটি নিরাপদ সার্ভার-সাইড authentication নয়। একই ডেটা ওয়েব ও Android-এ সিঙ্ক হয় না। বাস্তব প্রকাশের আগে backend database, secure admin authentication, cloud image storage, user sync এবং নিয়মিত backup যুক্ত করতে হবে।
