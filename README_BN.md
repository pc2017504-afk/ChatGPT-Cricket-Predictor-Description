# ChatGPT Cricket Predictor — Android starter project

এটি একটি Android Studio project (Kotlin + Jetpack Compose)। এখনকার build-এ dashboard UI ও sample/demo data আছে। এটি এখনও live score service বা ChatGPT-এর সঙ্গে যুক্ত নয় এবং বাস্তব prediction তৈরি করে না।

## Android Studio-তে চালানোর নিয়ম
1. ZIP extract করুন।
2. Android Studio খুলে `ChatGPTCricketPredictor` folder নির্বাচন করুন।
3. Gradle sync শেষ হতে দিন (প্রথমবার internet লাগবে dependency নামানোর জন্য)।
4. Android phone-এ Developer options → USB debugging চালু করে USB দিয়ে যুক্ত করুন, অথবা emulator চালান।
5. Run ▶ চাপুন। APK বানাতে Build → Build APK(s) নির্বাচন করুন।

## Live data / AI যুক্ত করার আগে
- একটি নির্ভরযোগ্য cricket data provider-এর API terms ও free quota যাচাই করে backend-এ যুক্ত করতে হবে।
- ChatGPT/OpenAI model ব্যবহার করতে API key ও আলাদা billing/usage policy প্রযোজ্য হতে পারে। API key কখনও Android app-এর source code-এ hardcode করবেন না; backend-এ রাখুন।
- Prediction, confidence, win rate এবং ROI কেবল বাস্তব logged result থেকে গণনা করা উচিত।
- এই starter project কোনো betting বা নিশ্চিত লাভের দাবি করে না।
