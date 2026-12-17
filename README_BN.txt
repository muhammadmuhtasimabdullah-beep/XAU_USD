XAUUSD SMART SMC PRO — ANDROID PROJECT

এই ZIP-এর ভেতরে সম্পূর্ণ Android project source এবং GitHub Actions build workflow আছে।

GitHub-এ আপলোড:
1. ZIP Extract করুন।
2. Extract করা ফোল্ডারের ভেতরের সব ফাইল/ফোল্ডার GitHub repository-র root-এ আপলোড করুন।
   খেয়াল রাখবেন .github ফোল্ডারটিও আপলোড হবে।
3. GitHub repository-তে Actions tab খুলুন।
4. “Build XAUUSD Android APK” workflow নির্বাচন করে Run workflow চাপুন; অথবা main branch-এ push করলে এটি নিজে থেকেই চলবে।
5. Build সফল হলে workflow run-এর নিচে Artifacts থেকে XAUUSD-SMC-APK ডাউনলোড করুন।
6. ZIP extract করে app-debug.apk ফোনে install করুন। পুরোনো app থাকলে নতুন APK ইনস্টলের আগে/সময় update করুন।

গুরুত্বপূর্ণ:
- এটি source project; সরাসরি APK নয়। APK GitHub Actions build সফল হওয়ার পর তৈরি হবে।
- এই project-এ Gradle wrapper নেই; workflow Gradle 8.9 ব্যবহার করে।
- লাইভ ডেটা XAUS public API-এর ওপর নির্ভরশীল। API বা নেটওয়ার্ক কাজ না করলে অ্যাপে price/chart load নাও হতে পারে।
- BUY/SELL/WAIT হলো rule-based technical estimate, নিশ্চিত ট্রেডিং পরামর্শ নয়।
- No Auto Trading: অ্যাপ নিজে কোনো অর্ডার দেবে না।
