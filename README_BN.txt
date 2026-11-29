SSL AI PHOTO MAGIC — PROJECT

ফোল্ডারের ভেতরে index.html, netlify.toml এবং netlify/functions/remove-background.mjs আছে।

যা এখন কাজ করে:
- ছবি আপলোড ও প্রিভিউ
- Brightness, Contrast, Saturation, Blur
- Rotate, Flip, Grayscale, Sepia, Undo
- Resize, Square crop
- Text ও heart sticker
- দুই ছবির সাধারণ collage
- সাধারণ photo filters
- 2x2 square photo crop
- PNG download
- remove.ac API দিয়ে AI background removal (Netlify-তে API key বসালে)

যা এখনো চালু নয়:
Object removal, face swap, AI makeup/bridal, hair/dress/jewelry try-on, generative AI background, AI HD enhancement। এগুলোর জন্য আলাদা AI provider/model এবং সম্ভাব্য খরচ/সার্ভার দরকার। UI-তে এগুলোকে সক্রিয় বলে দেখানো হয়নি।

NETLIFY DEPLOY (Git-connected deployment recommended):
1. ZIP extract করে GitHub repository-তে সব ফাইল upload করুন।
2. Netlify-তে Add new site > Import an existing project দিয়ে ওই GitHub repository connect করুন।
3. Build command ফাঁকা রাখুন; Publish directory হিসেবে . ব্যবহার করুন। netlify.toml functions path নির্ধারণ করে।
4. Netlify site dashboard > Site configuration > Environment variables-এ যান।
5. Key: REMOVE_AC_API_KEY ; Value: আপনার remove.ac API key (rac_live_...)। এটি HTML বা GitHub-এ দেবেন না।
6. Save করে নতুন deploy দিন।
7. Site URL খুলে ছবি upload করে Background > Remove Background চাপুন। API-তে সফল call হলে remove.ac credit খরচ হবে।

নিরাপত্তা:
- API key কাউকে পাঠাবেন না, HTML-এ রাখবেন না, GitHub-এ commit করবেন না।
- এই project-এর function 4 MB-এর বেশি image পাঠায় না।
- Netlify Functions-এর deploy-এর জন্য Git-connected deployment ব্যবহার করুন; শুধু index.html drag-and-drop করলে server function নাও deploy হতে পারে।
