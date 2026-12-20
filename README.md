# Drive PDF Library — GitHub Pages

এই প্যাকেজটি GitHub Pages-এ বসানোর জন্য। Drive ফোল্ডারে নতুন PDF যোগ করলে GitHub Actions প্রতি ৬ ঘণ্টায় নিজে নিজে `books.json` আপডেট করে দেবে, আর পেজে নতুন বই অটোমেটিক দেখাবে।

## ধাপে ধাপে বসানো

1. GitHub-এ নতুন একটি repository তৈরি করুন (Public রাখুন, তাহলে GitHub Pages ফ্রি চলবে)।
2. এই zip-এর সব ফাইল repository-তে upload করুন — `index.html`, `books.json`, `README.md` এবং `.github/workflows/update-books.yml`। খেয়াল রাখুন: `.github` ফোল্ডারটাও যেন upload হয়।
3. Repository-তে **Settings → Pages**-এ যান। **Source** হিসেবে **Deploy from a branch** বেছে নিন, branch `main` আর folder `/ (root)` দিয়ে **Save** করুন। কিছুক্ষণ পর সাইটের লিংক দেখাবে।
4. API চাবি যোগ করুন: **Settings → Secrets and variables → Actions → New repository secret**। Name দিন `DRIVE_API_KEY`, আর Secret-এর ঘরে আপনার Google Drive API key বসিয়ে **Add secret** করুন। চাবিটা কোডের কোনো ফাইলে লিখবেন না — শুধু এই Secret-এই থাকবে।
5. একবার হাতে চালিয়ে দেখুন: উপরের **Actions** ট্যাবে যান → **Update books list** → **Run workflow** → আবার **Run workflow**। সবুজ টিক এলে বুঝবেন কাজ হয়েছে।
6. এরপর থেকে প্রতি ৬ ঘণ্টায় অটোমেটিক চলবে। Drive-এ নতুন PDF যোগ করলে পরের অটোমেটিক আপডেটের পর পেজে দেখাবে; তাড়াতাড়ি চাইলে Actions ট্যাব থেকে হাতে Run workflow করে দিলেই হবে।

## ফাইলগুলো কী করে

- `index.html` — মূল পেজ। খুললেই `books.json` থেকে বইয়ের তালিকা পড়ে, আর Drive ফোল্ডারে তখন যতগুলো PDF আছে ঠিক ততগুলোই দেখায় — নতুন যোগ করলে বাড়বে, মুছে ফেললে কমবে, একটাও না থাকলে মাঝখানে "কোনো PDF নেই" লেখা দেখাবে। শুধু `books.json` ফাইলটাই লোড করা না গেলে ভেতরে থাকা বর্তমান ২০টি বই দেখায়।
- `books.json` — বইয়ের তালিকা (নাম + Drive file ID)। Actions এটা নিজে আপডেট করে, হাতে বদলানোর দরকার নেই।
- `.github/workflows/update-books.yml` — অটোমেটিক আপডেটের কাজটা করে। Secret থেকে চাবি নিয়ে Drive থেকে PDF-এর তালিকা এনে `books.json`-এ লেখে, বদল থাকলেই commit করে।
