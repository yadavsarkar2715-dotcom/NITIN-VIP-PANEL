NITIN VIP PANEL - ANDROID STUDIO PROJECT

महत्वपूर्ण:
- यह Android source project है, तैयार APK नहीं।
- इस ZIP में gradle-wrapper.properties और gradlew scripts दिए गए हैं।
- Gradle Wrapper JAR इस ZIP में शामिल नहीं है; इसलिए gradlew सीधे चलाने के लिए यह project पर्याप्त नहीं है।
- Android Studio या ऐसा IDE इस्तेमाल करें जो Gradle 8.9 और Android Gradle Plugin 8.7.3 को सपोर्ट करता हो।
- JDK 17 और Android SDK Platform 35 आवश्यक हैं।
- Code on the Go में इस प्रोजेक्ट का build होना सत्यापित नहीं है।

ऐप क्या करता है:
1. Overlay permission लेकर floating ⚡ bubble दिखाता है।
2. Bubble से छोटा panel खुलता है।
3. Start दबाने पर Android का screen-capture consent prompt आता है।
4. ML Kit स्क्रीन पर दिखाई देने वाले text को OCR से पढ़ने की कोशिश करता है और Logcat में लिखता है।

सीमाएँ:
- केवल स्क्रीन पर दिखाई देने वाला टेक्स्ट पढ़ने की कोशिश करता है।
- छिपे हुए कार्ड, भविष्य के परिणाम, जीत की गारंटी या auto-betting नहीं करता।
- OCR की सटीकता गेम के UI, भाषा और स्क्रीन पर निर्भर है।
- यह starter prototype है; वास्तविक डिवाइस पर build और testing आवश्यक है।
