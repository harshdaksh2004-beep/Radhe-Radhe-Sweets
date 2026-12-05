राधे राधे स्वीट्स एंड केटर्स - Android प्रोजेक्ट

यह Android Studio प्रोजेक्ट है, तैयार APK नहीं।

APK बनाने के लिए GitHub Actions workflow जोड़ा गया है:
.github/workflows/android.yml

GitHub पर इस प्रोजेक्ट की सभी फाइलें repository के root में upload करें।
फिर Actions टैब में “Build Android APK” workflow चलाएँ। सफल build के बाद
Radhe-Radhe-Sweets-APK नाम का artifact मिलेगा, जिसमें app-debug.apk होगा।

ऐप में फिलहाल ग्राहक ऑर्डर विवरण भरकर WhatsApp पर भेज सकता है। ग्राहक को
WhatsApp में Send खुद दबाना होगा। UPI भुगतान दुकान पर होगा; कोई UPI ID
इस प्रोजेक्ट में सेट नहीं है। यह केवल pickup ऑर्डर के लिए है।
