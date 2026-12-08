---
title: Yori Privacy Policy
---
{% raw %}
# Yori Privacy Policy

**Effective date:** {{EFFECTIVE_DATE}}

Yori is a personal spending tracker for iPhone made by {{DEVELOPER_NAME}} ("we", "us"). This policy explains what happens to your information when you use Yori.

## The short version

- **We do not collect any of your data.** Everything you enter in Yori stays on your iPhone and, if you use iCloud sync, in your own iCloud account, which only you can access.
- Yori has **no accounts, no analytics, no advertising and no tracking**.
- Our only server is a small service that hands out exchange rates. Yori downloads the rate table from it and never sends your expenses or anything about you.
- Yori **never connects to your bank** and never asks for bank logins.
- We **cannot see, recover or delete** your data, because we never have it.

## What Yori stores on your device

To work, Yori saves the following **only on your iPhone**, inside the app's private storage:

- Expenses you log: amount, currency, category, date and time, and an optional title (for example a merchant name).
- Categories and subcategories you create or edit.
- Budgets: income amounts, budget sections and how categories are assigned to them.
- Recurring payments: amount, title, frequency and next due date.
- Settings: home currency, the day your month starts (payday), the buttons on your widget, and whether you have finished onboarding.

**Widgets.** So that Yori's Home Screen widgets can show your totals, the app keeps a small summary on your device in an area shared only between Yori and its widgets: this month's total, today's total and the categories on your widget buttons. Anyone who can see your Home Screen can see what the widget displays.

**Siri, Shortcuts and Apple Pay automations.** You can log an expense with Shortcuts, Siri, or an automation that runs when you pay with Apple Pay. In each case iOS passes only the values your shortcut sends (such as the amount, merchant and category) directly to Yori on your device. Yori does not read your Apple Wallet, your cards or your payment history. You set up these automations yourself in Apple's Shortcuts app and can remove them at any time.

**Background refresh.** Yori may run briefly in the background to add recurring payments when they fall due. This happens entirely on your device.

## iCloud sync

If you use iCloud sync, Yori stores a copy of the data listed above in the private area of **your own iCloud account**, using Apple's CloudKit, so it stays up to date on your devices. Only your Apple Account can read this data. We cannot see or access it. Apple stores it under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/). You can turn sync off at any time in iOS Settings > [your name] > iCloud.

## Exchange rates

To convert between currencies, Yori downloads the current exchange-rate table from our own rate service over an encrypted connection. The rates come from {{RATES_SOURCE}}. The request contains no information about you: not your currencies, amounts, expenses, or any identifier for you or your device. Yori stores the downloaded rates on your device and refreshes them about once a day.

Our rate service runs on [Cloudflare](https://www.cloudflare.com/privacypolicy/), which receives your device's IP address only to deliver the response and protect the service from abuse. We do not log, store or analyse IP addresses or any other request details, and we do not use them to work out your location.

## What we collect

Nothing through the app. Yori does not send your expenses or other information to us. Yori contains no third-party analytics, advertising, crash-reporting or tracking code, and it does not use your device's advertising identifier.

**If you email us**, we receive your email address and whatever you write. We use these only to reply to you, and we delete the conversation once your request is resolved, unless the law requires us to keep it.

## Apple's services

Some Apple features you use may handle Yori data under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/), not ours:

- **Device backups.** If you back up your iPhone to iCloud or a computer, Yori's data is included in that backup.
- **Crash reports.** If you turned on "Share With App Developers" in Settings > Privacy & Security > Analytics & Improvements, Apple may send us anonymous crash and performance reports. They do not include the expenses or other content you entered in Yori, and we use them only to fix bugs.
- **Purchases.** If Yori offers in-app purchases, Apple processes the payment. We do not receive your name, email address or payment details. The app only learns from Apple, on your device, whether a purchase is active.

## Keeping or deleting your data

Your data stays on your device for as long as Yori is installed. You can delete any expense, budget, category or recurring payment in the app. Changes you make in the app also apply to your iCloud copy if you use sync.

- **Deleting Yori deletes all of its data from your iPhone.**
- **To delete your iCloud copy**, go to iOS Settings > [your name] > iCloud > Manage Account Storage > Yori > Delete Data.
- Copies in existing device backups are kept or deleted according to your backup settings.

Your data never reaches our servers, so we cannot restore lost data. Use iCloud sync or keep your iPhone backed up to protect your records.

## Security

Yori's data is protected by iOS, including the encryption that keeps an iPhone's data locked when a passcode is set. Use a device passcode, Face ID or Touch ID to keep your spending private.

## Your rights

Privacy laws such as the GDPR, UK GDPR and the California Consumer Privacy Act (CCPA/CPRA) give you rights to access, correct, delete or move your personal data, and to opt out of its sale or sharing. We do not hold any personal data about you, apart from emails you choose to send us. We do not sell or share personal data. You can view, edit and delete all of your Yori data directly in the app. To ask about, or delete, emails you have sent us, contact us using the details below. You also have the right to complain to the Swedish Authority for Privacy Protection ([IMY](https://www.imy.se/en/)) or the data protection authority where you live.

## Children

Yori is a general-audience app and is not directed at children. We do not knowingly collect information from anyone, including children.

## Changes to this policy

If Yori starts handling data differently (for example, adding a new online service), we will update this policy and change the effective date above before that version of the app is released. For significant changes we will also tell you in the app.

## Contact

{{DEVELOPER_NAME}}, Sweden
Email: yori-info@pm.me
{% endraw %}
