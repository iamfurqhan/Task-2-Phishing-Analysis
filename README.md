# Task 2 - Phishing Email Analysis

## 📌 Objective
Analyze a suspicious email and identify phishing characteristics using manual inspection and header analysis.

---

## 📨 Sample Email Overview
- **Subject:** "Important: Verify Your Account Immediately"
- **Claimed Sender:** PayPal Support <support@paypal.com>
- **Actual Sender:** randomuser@mal1cious-domain.com
- **Date Received:** 22 September 2025

---

## 🔎 Phishing Indicators Found
1. **Sender Email Spoofing**
   - Claimed to be from PayPal, but the actual sending domain was `mal1cious-domain.com`.

2. **Mismatched URLs**
   - Link text: `https://paypal.com/login`
   - Real link (on hover): `http://fake-login.ru/paypal`

3. **Urgency and Threatening Language**
   - “Your account will be suspended within 24 hours unless you verify your details.”

4. **Suspicious Attachments**
   - File: `Update_Account_Info.zip` (malicious executable inside).

5. **Grammar and Spelling Errors**
   - Example: “Your account are suspend due to unusual activity.”

6. **Header Analysis Results**
   - SPF: **Fail**
   - DKIM: **Fail**
   - Received IP does not match PayPal’s official mail servers.
   - Multiple relay hops through unknown servers.

---

## 🛠 Tools Used
- **Email Client Raw Header View** (Gmail)
- **MxToolbox Header Analyzer**
- **Google Admin Toolbox - Messageheader**

---

## ✅ Outcome
Through this task, I learned how to:
- Detect phishing attempts based on email body, links, and sender details.
- Analyze email headers for spoofing and authenticity.
- Recognize the role of **social engineering** in phishing attacks.

---

## 📂 Repository Contents
- `README.md` → Report of phishing analysis.
- `samples/` → Contains phishing email samples (.eml, .txt).
- `screenshots/` → (Optional) Add screenshots of phishing email & header analyzer here.
