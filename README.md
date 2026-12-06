# 🐞 Udemy Website – Bug Report

![Testing](https://img.shields.io/badge/Testing-Manual-blue)
![Focus](https://img.shields.io/badge/Focus-Localization%20(RTL)%20%7C%20Network-informational)
![Platform](https://img.shields.io/badge/Platform-Windows%2011%20%7C%20Web-lightgrey)
![Bugs](https://img.shields.io/badge/Bugs%20Reported-3-red)

Manual testing of the **Udemy** course video player on the web in September 2025, focusing on **Arabic (right-to-left) localization** and **network interruptions**.
Each bug is documented with preconditions, steps to reproduce, expected vs actual result, severity and priority.

**Tester:** Reham Hesham · [LinkedIn](https://www.linkedin.com/in/reham--hesham/)

📄 **[Bug Report (Excel)](Udemy_Bug_Report.xlsx)** · **[Bug Report (PDF)](Udemy_Bug_Report.pdf)**

---

## 🐞 Bugs

| ID | Title | Severity | Priority |
|----|-------|----------|----------|
| BUG-01 | Video progress bar seeks in the opposite direction when the site language is Arabic | 🔴 High | High |
| BUG-02 | Volume slider disappears before the volume can be changed when the site language is Arabic | 🔴 High | High |
| BUG-03 | Play button sometimes doesn't respond after the internet connection is restored; page reload needed | 🟡 Low | Low |

Full steps to reproduce, expected and actual results are in the [Excel report](Udemy_Bug_Report.xlsx).

---

## 🛠️ Techniques used

- **Localization testing:** video player controls with the site in Arabic (right-to-left layout)
- **Network interruption testing:** disconnecting and reconnecting during video playback
- **Functional UI testing:** progress bar, volume control and play button

---

## 🧭 Severity definitions

| Severity | Meaning |
|----------|---------|
| 🔴 High | Blocks a core flow (video playback, navigation) or loses user data |
| 🟠 Medium | Feature works but gives a wrong or confusing result; a workaround exists |
| 🟡 Low | Cosmetic or minor issue with little impact on the user |

---

## 🔗 More QA projects

- [Manual Testing – EspoCRM](https://github.com/RehamHesham224/Manual-Testing-EspoCRM-QA-Project): full test cycle for a CRM, with a test plan, 195 scenarios, 33 test cases, a bug report and a summary report
- [Bug Reporting – Jisr Mobile App](https://github.com/RehamHesham224/Bug-Reporting-Jisr-Mobile-App): exploratory testing of an HR mobile app on iOS, with 10 documented bugs
- [SauceDemo Selenium Automation](https://github.com/RehamHesham224/saucedemo-selenium-automation): UI test automation with Selenium

---

## ℹ️ Disclaimer

Independent testing as an end user of udemy.com in September 2025, for portfolio purposes.
Not affiliated with or endorsed by Udemy. Some issues may have been fixed since.
