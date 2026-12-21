APK (بێ دابەزاندنی هیچ شتێک، لە GitHub):
1. لە www/index.html دوو دێڕی SB_URL و SB_KEY ڕاست بکەرەوە (SB_URL بێ /rest/v1/).
2. لە github.com ریپۆیەکی نوێ دروست بکە و هەموو ناوەڕۆکی ئەم فۆڵدەرە باربکە (بە فۆڵدەری .github یەوە).
3. بچۆ Actions > Build Android APK > Run workflow.
4. دوای ٣-٥ خولەک، لە خوارەوەی ئەو run دا keshnas-apk دابەزێنە (zip)، app-debug.apk ی تێدایە.
5. APK بنێرە بۆ مۆبایل و دایبمەزرێنە (Install unknown apps ڕێگە بدە).

IPA (ئایفۆن): پێویستی بە Mac + Xcode + هەژماری Apple Developer هەیە:
npm install && npx cap add ios && npx cap sync ios && npx cap open ios
