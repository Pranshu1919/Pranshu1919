# GitHub 3D Profile Setup Guide (`Pranshu1919`)

## Step 1: नया Special Repo बनाएँ
1. GitHub पर लॉगिन करके **New repository** क्लिक करें।
2. Repository name **ठीक यही** रखें: **`Pranshu1919`** (आपके username के बराबर — इससे GitHub एक special message दिखाएगा)।
3. **Public** रखें और **Create repository** क्लिक करें (README tick न करें या बाद में overwrite कर दें)।

## Step 2: इस फ़ोल्डर की फ़ाइलें Push करें
इस फ़ोल्डर (`github-profile-Pranshu1919`) में टर्मिनल खोलकर चलाएँ:

```bash
git init
git add .
git commit -m "Add 3D GitHub profile README and workflows"
git branch -M main
git remote add origin https://github.com/Pranshu1919/Pranshu1919.git
git push -u origin main
```

## Step 3: 3D Graph और Snake चालू करें (सिर्फ़ पहली बार)
1. अपने नए repo की **Settings → Actions → General → Workflow permissions** में जाकर **"Read and write permissions"** सेलेक्ट करें और **Save** करें।
2. **Actions** टैब में जाएँ:
   - **`GitHub-Profile-3D-Contrib`** पर क्लिक करके **Run workflow** दबाएँ (~30 सेकंड में 3D isometric graph बन जाएगा)।
   - **`Generate Snake`** push करते ही खुद चल जाएगा (या **Run workflow** दबा दें)।
3. अब `https://github.com/Pranshu1919` refresh करें — आपका 3D Overview पेज लाइव है!

## Step 4: Bio और Pinned Repos अपडेट करें (ज़रूरी polish)
**Fixed Bio** (copy-paste करें — आपके पुराने Bio का आख़िरी `"I"` कट रहा था):
```
MERN Stack Developer | Building full-stack & real-time apps (React, Node.js, WebRTC, Socket.IO) | 300+ DSA | Learning AI + MERN
```

**Recommended Pinned Repos** (4–6):
- `AgroLedger`
- `CriLocal`
- `DoctorLink`
- `Vmeet`
- *(optional)* `URL-SHORTENING`

*(Note: `vedio-Conferencing-website` repo का नाम सुधारकर `video-Conferencing-website` कर सकते हैं।)*
