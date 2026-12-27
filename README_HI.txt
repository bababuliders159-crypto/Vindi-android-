VINDI Android Demo Project

यह Android Studio के लिए source project है। यह अभी install करने योग्य APK नहीं है।
इस project में demo home screen और prize category cards हैं। कोई असली टिकट बिक्री,
payment gateway, lottery draw या winner selection नहीं है।

APK बनाने का तरीका:
1. Android Studio (नया stable version) इंस्टॉल करें।
2. Android Studio में इस VINDI folder को Open करें।
3. Gradle sync पूरा होने दें। जरूरत पड़े तो Android SDK Platform 35 इंस्टॉल करें।
4. Build > Build Bundle(s) / APK(s) > Build APK(s) चुनें।
5. APK आम तौर पर app/build/outputs/apk/debug/app-debug.apk में बनेगा।
6. अपने फोन में APK भेजकर install करें। फोन में “Install unknown apps” की अनुमति
   केवल भरोसेमंद APK के लिए दें।

जरूरी:
- यह starter/demo है, production-ready lottery platform नहीं।
- भारत में paid lottery संचालन से पहले लागू केंद्रीय/राज्य कानून, लाइसेंस और अन्य
  अनुमतियों की पुष्टि किसी योग्य वकील से करें।
- असली यूजर अकाउंट, डेटाबेस, secure payment, audited draw process, privacy policy,
  terms, refund policy और admin security अभी implement नहीं हैं।
- कीमतें केवल मांगे गए demo display text हैं; भुगतान या टिकट खरीद संभव नहीं।
