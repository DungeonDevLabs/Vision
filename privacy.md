# Vision Privacy Policy

[Português](privacidade) · **English**

_Last updated: December 7, 2026_

Vision is a personal finance app made by an independent developer, Dungeon Dev Labs. This policy explains which data the app uses and why.

## Your financial data stays on your device

Everything you enter is saved **only on your phone**, in a local database:
- chests (your savings);
- deposits and withdrawals;
- fixed expenses and payments;
- spending tracker: accounts, cards, entries, categories, caps and statements you import;
- loans and installments;
- settings.

Vision has **no account, login or server of its own**, and the developer **does not receive** this data. It only leaves your device in the two optional cases described below, which you turn on yourself: the [AI you configure](#ai-you-configure-optional) and the [home server](#home-server-optional).

## Bank notifications (optional)

If you give Vision access to notifications and choose the bank of an account or card, Vision reads **only that bank's notifications** to turn purchases and Pix into entries. Other apps' notifications are ignored right away. The text is read on the device and **sent nowhere**. The ones the app doesn't understand stay in a local list (the last 10) you can clear in Settings. To stop, turn off Vision's access in Android's notification settings.

## Backup

- **File:** you can export a backup file and save it wherever you want. Vision doesn't read or send this file without your action.
- **What the backup includes:** besides your data, the backup (file and Google Drive) keeps the AIs you set up (name, address, model and favorites), the data areas you allowed them to see and the AI switches. **The API key is never in the backup**, nor in Android's automatic backup. When you restore, you type the key again for the AIs that weren't on the device. The chat history isn't in the backup either.
- **Automatic backup to Google Drive (optional):** if you tap "Connect Google Drive", Vision asks Google for access **only to the app's own data folder** in your Drive (scope `drive.appdata`). It's hidden and only Vision can see it: the app does **not** access your other files. Once a day the app saves a copy of your data there, and you can restore it on another device. The file stays in **your** Google account; the developer has no access to it. To stop, tap "Disconnect" or remove Vision's access at myaccount.google.com/permissions.

Vision's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## What the app fetches from the internet

Apart from the AI and the home server (optional, described below), Vision uses the internet only to **download** public information, without sending your data:
- **CDI rate:** public series from the Central Bank of Brazil (api.bcb.gov.br), used to calculate the chests' yield.
- **News:** public headlines (RSS) from Valor Econômico and Money Times. Tapping a story opens it in your browser, on the source's site.
- **Mascot lines and dragons:** a public text file on GitHub with the lines and the dragons.
- **Bank notification templates:** a public file on GitHub (banks.json) that says how to read each bank's notifications.
- **Community and Report:** the app sends nothing. Tapping opens Discord in your browser or its app, under Discord's privacy rules. "Report" copies the app version, Android version and phone model to your clipboard; you decide whether to paste it.

## AI you configure (optional)

Vision can chat with an AI that you choose and configure (for example, a cloud API such as Gemini or OpenAI, or a model on your local network, such as Ollama). You enter the address, key and model, in the OpenAI format. It is **off by default**.

- **What leaves the device:** only the kinds of data you allow in the chat's gear (spending, fixed bills, investments, loans, financings, income and chests). In the chat and in categorization, only when you ask a question or turn on automatic categorization; the other uses are listed below. Unless you allow it, the app doesn't even read that data for the AI. The text of your questions and the last 20 messages of the conversation go along as context. On the first question of each conversation, the start of it (up to 300 characters) also goes to the AI, so it can suggest a nickname.
- **Automatic categorization (optional, requires allowing "Spending"):** for entries left in "Outros" (Other), it sends only the entry's description, with no amount, account or date. A daily review sends the description and current category of new entries, and only suggests changes, never altering anything by itself. If you ask in the chat to review categories, the AI may change the categories of entries you didn't categorize by hand, and you can undo it.
- **Reading documents with the AI (optional, each with its own permission, off by default):** for screenshots and photos of purchases (receipt, cart, price tag), the text is read on the device and **only that text** goes to the AI, never the image. For a financing, only the contract text in the box is sent (pasted or read from your photos). With "Understand entries with AI", only the sentence the app didn't understand is sent.
- **Things you ask for (require the data to be allowed):** "Can I buy?" sends the item, the amount, totals of your period and the monthly goal; the leech x-ray sends names, amounts and status of the recurring charges; "Analyze with AI" on an imported file sends the totals and up to 150 of the largest lines (date, description and amount), without the account or the file name. The weekly report, if you turn it on, sends the allowed data on the day and time you choose.
- **Voice and camera:** dictation uses Android's speech recognition, and the audio is handled by your device's voice service under its policy; Vision only gets the text. The purchase photo is taken with the camera app, read on the device and then deleted.
- **Where it goes:** straight from your device to the address you entered, without passing through us. From there, that provider's privacy policy applies. The developer does not receive this data. Unencrypted `http` addresses are only accepted on the local network; elsewhere, only `https`.
- **Export:** the export button builds a text with the data you allowed and opens Android's share menu. The text goes to the app you pick there; Vision doesn't send it on its own.
- **Key and history:** the API key stays only on your device. The conversation history also stays only on your device, in a private app file (up to 20 conversations, with the last 200 messages of each), and isn't in Google Drive or Android's backup.

## Home server (optional)

If you turn on and configure a server (for example, an assistant at home), Vision sends it alerts and a summary. It is **off by default** and only works after you enter the address and key. Unencrypted `http` addresses are only accepted on the local network; elsewhere, only `https`.
<!-- Review: the code accepts https to any host; "home server" is the intended use, not a restriction. -->

- **Alerts:** a fixed bill close to due or overdue (the bill's name, no amount; bills marked sensitive go only as "A bill") and a card bill that closed (card name and total).
- **Summary:** month, balance, the month's spending, use of the category caps and the next fixed bills (name, due date and amount; sensitive ones go without name or amount).
- **When:** in the daily 6:30 AM routine, when you open the app and when you change fixed expenses or payments.
- The key stays only on your device and isn't in the backup. To stop, turn the server off in Settings. The developer receives none of this.

## Tutorial videos (YouTube)

The app downloads the list of videos from GitHub. A video plays in YouTube's embedded player, inside the app: on that screen Google may collect data such as your IP address and device information, under [Google's Privacy Policy](https://policies.google.com/privacy). None of your financial data is sent.

## Ads (Google AdMob)

Some screens show a Google AdMob ad, and you can choose to watch a video to unlock a dragon.

To show and measure ads, Google may collect device data such as the advertising ID, IP address and ad interaction information, under [Google's Privacy Policy](https://policies.google.com/privacy) and [how Google uses information from partner apps](https://policies.google.com/technologies/partner-sites).

You can reset or turn off the advertising ID in Android settings. Where the law requires it, for example in the European Union, the app asks for your consent before showing personalized ads.

## Fingerprint or PIN

If you turn on the lock, Vision uses Android's own biometrics or PIN. The app only receives "unlocked" or "not unlocked"; your fingerprint never reaches the app.

## Notifications

The app sends local notifications with the day's yield, reminders for fixed expenses, installments and card bills, and spending cap alerts. They're generated on the device, with no server.

## Support via Pix

The "Support Vision" area only copies the developer's Pix key. The transfer happens in your bank's app, and Vision has no access to it.

## Children

Vision is not directed at children under 13.

## Your rights

Since your financial data stays only on your device, you have full control over it:
- to delete it, uninstall the app or clear its data in Android settings;
- the AI chat history can be erased with "Clear all chats" in the chat's gear (or chat by chat, in the history menu);
- the API key is erased when you delete the AI in Settings or clear the app's data;
- what was already sent to an AI provider or to your server follows their policy; to delete it there, use the provider's own options;
- the Google Drive backup is removed when you remove Vision's access in your Google account;
- for ad data, see Google's options above.

## Contact

Questions: **luidy.moura.dev@gmail.com**
