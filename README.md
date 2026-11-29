<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="IronLog"></p>

**English** · [Français](README.fr.md) · [Español](README.es.md) · [Deutsch](README.de.md)

# IronLog Legal

This repository contains the legal documents for IronLog.

## Why it exists

An app with auto-renewable subscriptions needs a public privacy policy and terms of use before it can be reviewed by the App Store. IronLog, a workout and RIR tracking app, keeps its legal text in a repository so it has a fixed public address and a visible revision history.

## What it does

- Holds the IronLog privacy policy in `index.md`: workout and body data, preferences, local SQLite storage with no cloud sync, and the third-party services RevenueCat and Apple.
- Summarises the privacy policy and the terms of use below: subscriptions, refunds handled by Apple, a medical disclaimer and a limitation of liability.
- Links to Apple's standard EULA.

## What it is good for

- Providing the privacy and terms URLs required for an auto-renewable subscription app.
- Users who want to know what the app collects and how subscriptions work.
- Keeping legal wording under version control so changes can be reviewed.
- A starting point for similar fitness apps that only need a short, plain policy.

## Ideas for future work

- Move the terms of use into their own page; today they exist only in this README.
- Keep the README text and `index.md` in sync: the README mentions anonymous analytics and crash reports, while the page describes local-only storage.
- Add a support page and a Pages configuration so the site has a landing page.
- Add a last-updated date to the README policy, as `index.md` already has.
- Translate the policy into the languages the app is offered in.
- Add a link checker for the external policy URLs.

## Screenshots

![Privacy policy page of IronLog](docs/images/privacy-page.png)

*The top of the IronLog privacy policy page: introduction, information collected, data storage and third-party services.*

## Privacy Policy

IronLog respects your privacy.

### Information We Collect

* Account and subscription information managed through Apple and RevenueCat
* Workout history and training data stored locally on your device
* Anonymous analytics and crash reports, if enabled

### How We Use Information

We use collected information to:

* Provide subscription features
* Improve app performance and stability
* Restore purchases and premium access

### Data Sharing

IronLog does not sell personal information.

We may use trusted third-party providers, including:

* Apple App Store
* RevenueCat
* Analytics and crash reporting services

### Security

We take reasonable measures to protect user data. However, no internet transmission or storage system is completely secure.

### Contact

For privacy-related questions, contact: [GitHub Issues](https://github.com/blgymtr/ironlog-legal/issues)

---

## Terms of Use

By using IronLog, you agree to these terms.

### Subscription

IronLog offers auto-renewable subscriptions.

* Payment is charged to your Apple ID account.
* Subscription renews automatically unless canceled at least 24 hours before the end of the current period.
* You can manage or cancel subscriptions in your Apple ID settings.

### Refunds

Refund requests are handled by Apple according to App Store policies.

### Medical Disclaimer

IronLog provides fitness and workout tracking tools only.

The app does not provide medical advice, diagnosis, or treatment.

Always consult a qualified healthcare professional before making health-related decisions.

### Limitation of Liability

IronLog is provided "as is" without warranties of any kind.

The developers are not responsible for any damages arising from the use of the app.

---

### Standard Apple EULA

https://www.apple.com/legal/internet-services/itunes/dev/stdeula/
