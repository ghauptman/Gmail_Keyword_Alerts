# Gmail Keyword Alerts

Gmail Keyword Alerts is an Android app that checks your Gmail inbox and sends a phone notification when new mail matches a keyword or phrase. You can keep notifications from the Gmail app turned off.

## What's new in v1.6

- **Only recent emails trigger alerts.** The app now ignores emails more than 7 days old, even if they contain a saved keyword. This uses Gmail's own `newer_than:7d` search, so the age is based on when Gmail received the email.
- **Reinstall required.** v1.6 is signed with a new key, so it can't install over v1.5. See [Upgrading from v1.5](#upgrading-from-v15).

## Features

- Set up to three keywords or phrases, such as *delivered*, *out for delivery*, and *ready for pickup*.
- See which keyword matched in the notification title. If a message matches two saved terms, it can trigger an alert for each one.
- Only emails less than 7 days old can trigger an alert.
- Choose how often the app checks Gmail automatically, or tap **Check now** to queue a manual check.
- Receive alerts without setting up Gmail filters, labels, or SMS.

## Requirements

- Android 8.0 or later and an internet connection.
- A Gmail account that supports Google app passwords. Google requires 2-Step Verification to create one. Some work, school, or Advanced Protection accounts may restrict app passwords.
- Notification permission for Gmail Keyword Alerts.

## Upgrading from v1.5

1. Uninstall Gmail Keyword Alerts v1.5 from your phone. This removes your saved settings and app password.
2. Install v1.6 using the steps below and enter your settings again. You can reuse your existing Google app password if you still have it, or create a new one.

Later updates signed with the v1.6 key will install over it and keep your settings.

## Install and set up

1. Download `Gmail-Keyword-Alerts-v1.6.apk` and open it on your phone. If Android prompts you, allow APK installation from the app you used to open the file.
2. Sign in to Google App Passwords with the Gmail account you want to monitor. Create an app password named *Gmail Keyword Alerts*. Google will show you a 16-character password. Keep it private.
3. Open Gmail Keyword Alerts. Enter your Gmail address and paste the generated password into **Google app password**.
4. Enter at least one keyword or phrase. Leave unused fields blank.
5. Allow app notifications when prompted, then tap **Start alerts**. Wait until the app says *Connected to Gmail* before testing.

The first successful check establishes a starting point. To test an alert, send a fresh message with one of your keywords in the subject, wait for it to arrive in the inbox, then tap **Check now**.

## Change the automatic check interval

Enter a whole number in **Automatic check interval (minutes)**. The default and minimum are 15 minutes. For example, enter 30 for a check about every half hour.

Tap **Save settings** while alerts are running. If alerts are off, tap **Start alerts** to apply the interval. Android may delay scheduled checks, especially when the phone is idle. **Check now** queues a manual check.

## Troubleshooting

| What you see | What to check |
|---|---|
| "App not installed" or a package conflict when installing v1.6 | Uninstall v1.5 first, then install v1.6. |
| Gmail rejected the sign-in | Confirm the Gmail address matches the Google account that generated the app password. If needed, generate a new app password and enter it in the app. |
| No alert for a test email | Make sure the email arrived in the inbox after the first successful check, is less than 7 days old, includes a saved keyword or phrase, and the Android notification permission is enabled for Gmail Keyword Alerts. Tap **Check now** after the email arrives. |
| No alert for an older email moved back into the inbox | Expected in v1.6. Emails Gmail received more than 7 days ago don't trigger alerts. |
| Automatic checks run later than expected | Android controls background scheduling. Open the app to see the last check or use **Check now**. |

## Gmail access

The app connects directly to Gmail over encrypted IMAP and opens the inbox in read-only mode. It stores the app password encrypted on the device using Android Keystore. **Stop alerts** clears the saved app password from the app. You can also revoke it from the Google App Passwords page.

For more details about app password availability, see Google Account Help.
