# समस्या निवारण

**भाषा:** [English](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting) · [한국어](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ko) · [Tiếng Việt](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-vi) · [日本語](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ja) · हिन्दी · [தமிழ்](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ta) · [ไทย](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-th)

## "App not installed as package conflicts with an existing package"

इस त्रुटि का मतलब है कि इंस्टॉल किया गया FreeLift ऐप और डाउनलोड किया गया APK अलग साइनिंग कुंजियाँ इस्तेमाल करते हैं। यह अक्सर तब होता है जब आपके फ़ोन पर पुराना डीबग बिल्ड इंस्टॉल होता है। रिलीज़ APK हर संस्करण के लिए एक ही रिलीज़ साइनिंग कुंजी का उपयोग करते हैं, इसलिए रिलीज़ संस्करणों के बीच अपडेट सामान्य रूप से इंस्टॉल होते हैं।

1. इंस्टॉल किया गया FreeLift ऐप खोलें और JSON बैकअप निर्यात करें (**सेटिंग्स > बैकअप > JSON निर्यात करें**)।
2. पुराना FreeLift ऐप अनइंस्टॉल करें। अनइंस्टॉल करने से उसका लोकल डेटा हट जाता है, इसलिए पहले बैकअप निर्यात करें।
3. [GitHub Releases](https://github.com/studio-eaglestone/free-lift/releases/latest) से नवीनतम `FreeLift-v<version>.apk` डाउनलोड करें और इंस्टॉल करें।
4. FreeLift खोलें। स्वागत स्क्रीन पर **छोड़ें और अभी शुरू करें** टैप करें। **सेटिंग्स > बैकअप > इतिहास आयात करें** खोलें और बैकअप फ़ाइल चुनें। वर्कआउट इतिहास, कस्टम प्रोग्राम, भाषा, वज़न की इकाई, डिफ़ॉल्ट आराम समय, वार्म-अप प्रदर्शन, वर्कआउट फ़ीडबैक स्विच, रिकवरी साइकिल और असफलता नियम, प्रति-वर्कआउट वृद्धि, प्रति-एक्सरसाइज़ वृद्धि और वर्कआउट रिमाइंडर सेटिंग्स बहाल होती हैं। डाउनलोड किए गए भाषा पैक बैकअप में शामिल नहीं होते; अगर सहेजा गया भाषा पैक इंस्टॉल नहीं है, तो ऐप सिस्टम भाषा का पालन करता है। पुराने संस्करणों के बैकअप में सेटिंग्स नहीं होतीं, इसलिए उन्हें आयात करने पर मौजूदा सेटिंग्स बनी रहती हैं।

डीबग बिल्ड एप्लिकेशन ID `com.studioeaglestone.freelift.debug`, ऐप नाम `FreeLift Debug`, और संस्करण नाम प्रत्यय `-debug` का उपयोग करते हैं। वे अलग ऐप के रूप में इंस्टॉल होते हैं और रिलीज़ अपडेट को नहीं रोकते।

## अन्य इंस्टॉल समस्याएँ

अगर Android इंस्टॉलेशन रोकता है या आपको कोई अन्य इंस्टॉल समस्या है, तो [इंस्टॉल](https://github.com/studio-eaglestone/free-lift/wiki/Install-hi) या [सामान्य प्रश्न](https://github.com/studio-eaglestone/free-lift/wiki/FAQ-hi) देखें।

---

[होम पर वापस जाएँ](https://github.com/studio-eaglestone/free-lift/wiki/Home-hi)
