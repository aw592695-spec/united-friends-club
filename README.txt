UFC Tournament 2027 — Offline PWA

এই ফোল্ডারের ফাইলগুলো একই জায়গায় রেখে HTTPS ওয়েব হোস্টিংয়ে প্রকাশ করতে হবে।
তারপর Android Chrome দিয়ে ওয়েব ঠিকানা খুলে:
1. Chrome menu (⋮) চাপুন
2. "Install app" বা "Add to Home screen" নির্বাচন করুন
3. Install চাপুন

ইনস্টল সম্পন্ন হওয়ার পর অ্যাপটি হোম স্ক্রিন থেকে খুলবে এবং একবার প্রয়োজনীয় ফাইল ক্যাশ হওয়ার পর অফলাইনে চলবে।

গুরুত্বপূর্ণ:
- শুধু ZIP ডাউনলোড করে বা index.html file:// দিয়ে খুললে PWA install/offline service worker কাজ করবে না।
- PWA ইনস্টল করার প্রথমবার HTTPS এবং ইন্টারনেট প্রয়োজন।
- এটি APK নয়; Android APK বানাতে আলাদা Android build/signing পরিবেশ প্রয়োজন।
- টুর্নামেন্টের ডেটা browser localStorage-এ থাকে। ব্রাউজারের ডেটা clear করলে হারাতে পারে; অ্যাপের Backup সুবিধা ব্যবহার করুন।
