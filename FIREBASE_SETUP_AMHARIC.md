# የሞመንትስ ካፌ (MOMENTS Cafe & Restaurant) — የ Firebase ማዋቀሪያ መመሪያ

## ደረጃ 1፦ አዲስ Firebase Project መፍጠር
1. ወደ **https://console.firebase.google.com** ይግቡ።
2. **Add project** (ወይም **Create a project**) ይጫኑ።
3. የፕሮጀክት ስም ያስገቡ (ለምሳሌ፡ `moments-cafe-os`) እና ሂደቱን ጨርሰው **Continue** ይበሉ።

## ደረጃ 2፦ Realtime Database መክፈት
1. በግራ በኩል ያለውን **Build** ሜኑ ይክፈቱና **Realtime Database** ይምረጡ።
2. **Create Database** ይበሉ።
3. የዳታቤዝ **Location** ይምረጡ (ለምሳሌ `europe-west1` ወይም `us-central1`) → **Next**።
4. **Security rules** ላይ **Start in locked mode** ወይም **Start in test mode** መርጠው **Create** ይበሉ።

## ደረጃ 3፦ Rules ማስተካከል
1. በ Realtime Database ውስጥ **Rules** የሚለውን ታብ ይክፈቱ።
2. ከዚፕ ፋይሉ ውስጥ ያለውን **`firebase-database.rules.json`** ይዘት ኮፒ አድርገው (ወይም `{ "rules": { ".read": "true", ".write": "true" } }`) ለጥፈው **Publish** ይበሉ።
*(ማሳሰቢያ፡ ሲስተሙ በተረጋጋ ሁኔታ ከሰራ በኋላ እንደ ፍላጎትዎ Rules ን ማጠበቅ ይችላሉ።)*

## ደረጃ 4፦ Database URL ን በ `index.html` ውስጥ ማስገባት
1. ከ Realtime Database ገጽ አናት ላይ የሚታየውን የዳታቤዝ ሊንክ (ለምሳሌ `https://moments-cafe-os-default-rtdb.europe-west1.firebasedatabase.app/`) ይቅዱ።
2. የሲስተሙን **`index.html`** ፋይል በ Notepad ወይም በ Code Editor ይክፈቱ።
3. **`LUKA_FIREBASE_CONFIG`** የሚለውን ፈልገው `databaseURL` ውስጥ የቀዱትን አዲስ ሊንክ ያስገቡና ፋይሉን ያስቀምጡ (`Save`)።
4. ከዚያ `index.html` ን ወደ **GitHub Pages** ይጫኑ — በደንበኛ ሜኑ፣ በኪችን፣ በባሪስታ፣ በካሸር፣ በአስተናጋጅ እና በክምችት መካከል የቀጥታ Sync ይጀምራል!
