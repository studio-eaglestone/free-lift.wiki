# சரிசெய்தல்

**மொழி:** [English](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting) · [한국어](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ko) · [Tiếng Việt](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-vi) · [日本語](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ja) · [हिन्दी](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-hi) · தமிழ் · [ไทย](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-th)

## "App not installed as package conflicts with an existing package"

இந்தப் பிழை என்றால் நிறுவப்பட்ட FreeLift ஆப்பும் பதிவிறக்கிய APK-யும் வெவ்வேறு கையொப்ப முக்கியங்களைப் (signing keys) பயன்படுத்துகின்றன. பொதுவாக உங்கள் போனில் பழைய டீபக் பில்ட் நிறுவப்பட்டிருக்கும்போது இது நிகழும். வெளியீட்டு APK-கள் எல்லா பதிப்புகளுக்கும் ஒரே வெளியீட்டு கையொப்ப முக்கியத்தைப் பயன்படுத்துகின்றன, எனவே வெளியீட்டுப் பதிப்புகளுக்கு இடையே புதுப்பிப்புகள் சாதாரணமாக நிறுவப்படும்.

1. நிறுவப்பட்ட FreeLift ஆப்பைத் திறந்து JSON காப்புப்பிரதியை ஏற்றுமதி செய்யவும் (**அமைப்புகள் > காப்புப்பிரதி > JSON ஏற்றுமதி**).
2. பழைய FreeLift ஆப்பை நீக்கவும். நீக்கினால் அதன் உள்ளூர் தரவு அழியும், எனவே முதலில் காப்புப்பிரதியை ஏற்றுமதி செய்யவும்.
3. [GitHub Releases](https://github.com/studio-eaglestone/free-lift/releases/latest)-இல் இருந்து சமீபத்திய `FreeLift-v<version>.apk`-ஐப் பதிவிறக்கி நிறுவவும்.
4. FreeLift-ஐத் திறக்கவும். வரவேற்புத் திரையில் **தவிர்த்து இப்போதே தொடங்கு**-வைத் தட்டவும். **அமைப்புகள் > காப்புப்பிரதி > வரலாற்றை இறக்குமதி செய்**-ஐத் திறந்து காப்புப்பிரதி கோப்பைத் தேர்ந்தெடுக்கவும். உடற்பயிற்சி வரலாறு, தனிப்பயன் திட்டங்கள், மொழி, எடை அலகு, இயல்புநிலை ஓய்வு நேரம், வார்ம்-அப் காட்சி, உடற்பயிற்சி ஃபீட்பேக் சுவிட்சுகள், டீலோட் சுழற்சி மற்றும் தோல்வி விதிகள், ஒவ்வொரு உடற்பயிற்சி அதிகரிப்பு, ஒவ்வொரு உடற்பயிற்சியின் அதிகரிப்பு, உடற்பயிற்சி நினைவூட்டல் அமைப்புகள் மீட்டெடுக்கப்படும். பதிவிறக்கிய மொழிப் பொதிகள் காப்புப்பிரதியில் இல்லை; சேமித்த மொழிப் பொதி நிறுவப்படவில்லை என்றால் ஆப் கணினி மொழியைப் பின்பற்றும். பழைய பதிப்புகளின் காப்புப்பிரதிகளில் அமைப்புகள் இல்லை, எனவே அவற்றை இறக்குமதி செய்தால் தற்போதைய அமைப்புகள் அப்படியே இருக்கும்.

டீபக் பில்ட்கள் `com.studioeaglestone.freelift.debug` என்ற பயன்பாட்டு ID-யையும், `FreeLift Debug` என்ற ஆப் பெயரையும், `-debug` என்ற பதிப்புப் பெயர் பின்னொட்டையும் பயன்படுத்துகின்றன. அவை தனி ஆப்பாக நிறுவப்படும், வெளியீட்டு புதுப்பிப்புகளைத் தடுக்காது.

## பிற நிறுவல் சிக்கல்கள்

Android நிறுவலைத் தடுத்தால் அல்லது வேறு நிறுவல் சிக்கல் இருந்தால், [நிறுவல்](https://github.com/studio-eaglestone/free-lift/wiki/Install-ta) அல்லது [அடிக்கடி கேட்கப்படும் கேள்விகள்](https://github.com/studio-eaglestone/free-lift/wiki/FAQ-ta) பார்க்கவும்.

---

[முகப்புக்குத் திரும்பு](https://github.com/studio-eaglestone/free-lift/wiki/Home-ta)
