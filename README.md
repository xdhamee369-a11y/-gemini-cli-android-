# 📱 Gemini CLI on Termux (Android)

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-brightgreen?style=for-the-badge&logo=android" alt="Android Support" />
  <img src="https://img.shields.io/badge/Environment-Termux-black?style=for-the-badge&logo=linux" alt="Termux Environment" />
  <img src="https://img.shields.io/badge/Powered%20By-Google%20AI%20Studio-blue?style=for-the-badge&logo=google" alt="Google AI Studio" />
</p>

---

टर्मक्स (Termux) का उपयोग करके सीधे अपने एंड्रॉइड डिवाइस पर जेमिनी सीएलआई (Gemini CLI) को सेटअप और रन करने की एक संपूर्ण, स्टेप-बाय-स्टेप प्रोफेशनल गाइड। इस सेटअप के बाद आप अपने फोन पर ही एक पावरफुल AI एजेंट को स्वायत्त (Autonomous) रूप से चला सकते हैं।

## 📋 सिस्टम आवश्यकताएँ (System Requirements)

सर्वोत्तम प्रदर्शन (Smooth Performance) के लिए आपके डिवाइस में निम्नलिखित आवश्यकताएँ होनी चाहिए:

* **रैम (RAM):** 4 GB से 6 GB (ताकि डेटा प्रोसेसिंग के समय रुकावट न आए)
* **स्टोरेज (Storage):** 2 GB से 4 GB खाली जगह (भविष्य के पैकेज अपडेट्स के लिए)
* **इंटरनेट:** एक सक्रिय वाई-फाई या मोबाइल डेटा कनेक्शन

---

## 🚀 इंस्टॉलेशन स्टेप्स (Installation Steps)

### स्टेप 1: टर्मक्स इंस्टॉल करें
सबसे पहले नीचे दिए गए आधिकारिक F-Droid लिंक से टर्मक्स डाउनलोड और इंस्टॉल करें (गूगल प्ले स्टोर वाले वर्जन का उपयोग न करें, क्योंकि वह पुराना हो चुका है):
👉 [Download Termux via F-Droid](https://f-droid.org/en/packages/com.termux/)

### स्टेप 2: एपीआई कुंजी (API Key) प्राप्त करें
Gemini CLI को कनेक्ट करने के लिए आपको एक API की (Key) की आवश्यकता होगी। इसे आप गूगल के आधिकारिक स्टूडियो से मुफ्त में जनरेट कर सकते हैं:
👉 [Get Google AI Studio API Key](https://aistudio.google.com/)

### स्टेप 3: जरूरी कमांड्स रन करें
अपने टर्मक्स को खोलें और Gemini CLI इंस्टॉल करने के लिए नीचे दिए गए कमांड्स को एक-एक करके चलाएं:

```bash
# रिपॉजिटरी और पैकेजेस को अपडेट करें
pkg update && pkg upgrade -y

# नोड जेएस (Node.js) इंस्टॉल करें
pkg install nodejs -y

# Gemini CLI को ग्लोबल इंस्टॉल करें
npm install -g gemini-cli
