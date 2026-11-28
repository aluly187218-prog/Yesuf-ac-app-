# Yesuf Cooling System — Capacitor Android APK Project

ይህ ፕሮጀክት **Yesuf Cooling System (የሱፍ የማቀዝቀዣ ሲስተም)** አፕሊኬሽንን ያለ ኮምፒውተር በስልክዎ ብቻ (በነጻ GitHub Actions) ወይም በ Android Studio ወደ ትክክለኛ **`.apk`** ፋይል ለመቀየር ዝግጁ ሆኖ ተዘጋጅቷል።

---

## መንገድ 1፡ ያለ ኮምፒውተር በስልክዎ ብቻ `.apk` ማውጣት (GitHub Actions — ነጻ Cloud Build)

1. በስልክዎ Browser ወደ **[github.com](https://github.com)** ገብተው አዲስ Repository (ለምሳሌ `yesuf-cooling-app`) ይፍጠሩ።
2. የዚህን ZIP ፋይል ውስጥ ያሉትን ፋይሎች በሙሉ (`package.json`, `capacitor.config.json`, `www/`, እና `.github/workflows/build-apk.yml`) ወደ Repository ይጫኑ (Upload)።
3. GitHub ላይ **"Actions"** የሚለውን Tab ይክፈቱ።
4. **"Build Yesuf Cooling System Android APK"** የሚለው Workflow ራሱ ይጀምራል (ከ 2–3 ደቂቃ በኋላ አረንጓዴ ምልክት ✅ ያሳያል)።
5. የተጠናቀቀውን Run ሲነኩ ከታች **Artifacts** ውስጥ **`Yesuf-Cooling-System-APK`** የሚል ፋይል ያገኛሉ፤ እሱን አውርደው Unzip ሲያደርጉት `app-debug.apk` ስልክዎ ላይ ይጫናል!

---

## መንገድ 2፡ በኮምፒውተር (Node.js & Android Studio) `.apk` መገንባት

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```
የተገነባው APK እዚህ ይገኛል፦
`android/app/build/outputs/apk/debug/app-debug.apk`
