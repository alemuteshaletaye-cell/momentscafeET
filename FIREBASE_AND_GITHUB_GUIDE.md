# የሞመንትስ ካፌ (MOMENTS Cafe & Restaurant) — አዲስ Firebase እና GitHub Pages መመሪያ

## 1. አዲስ Firebase Realtime Database መፍጠር
1. ወደ **https://console.firebase.google.com** ይግቡና **Add project** (ለምሳሌ `moments-cafe-os`) ይፍጠሩ።
2. በግራ በኩል **Build → Realtime Database** የሚለውን ይምረጡና **Create Database** ይበሉ።
3. የዳታቤዝ **Location** ይምረጡ (ለምሳሌ `europe-west1` ወይም `us-central1`)።
4. Realtime Database URL ሊንኩን ይቅዱ (ለምሳሌ፡ `https://moments-cafe-os-default-rtdb.firebaseio.com/`)።
5. የወረደውን `index.html` ፋይል በ Text Editor / Notepad ይክፈቱና `LUKA_FIREBASE_CONFIG` ውስጥ ያለውን `databaseURL` በአዲሱ የእርስዎ URL ይቀይሩ።

## 2. በ GitHub Pages ላይ መጫን
1. በ **https://github.com** አዲስ Repository ይፍጠሩ (ለምሳሌ `moments-cafe-system`)።
2. ከዚፕ ፋይሉ (`Moments-GitHub-Deploy-Bundle.zip`) ውስጥ ያሉትን ፋይሎች በሙሉ ወደ Repository-ው ያስገቡ (Upload files)፦
   - `index.html`
   - `manifest.webmanifest`
   - `icon-192.png`
   - `icon-512.png`
   - `sw.js`
3. በ Repository-ው **Settings → Pages** ይግቡ።
4. **Branch** ላይ `main` እና `/ (root)` መርጠው **Save** ይበሉ።
5. ከ1–2 ደቂቃ በኋላ የቀጥታ ሊንክዎ (`https://<username>.github.io/moments-cafe-system/`) ይዘጋጃል!
