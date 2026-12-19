# Email / SMTP

Your site sends emails: password reset links, email verification, form notifications and other messages. This page tells RJ Nexus **how** to send them. You enter the details of a mail account or mail service once, and the site uses them for every email it sends.

This guide is written for beginners. You do not need to know what SMTP is, but it helps to know this much: **SMTP is the standard way an application sends email through a mail server.** The mail server is run by your email provider (Gmail, your hosting company, a mail service, and so on).

## Where to find it

In the admin sidebar open **Settings**, and under the **System** group click **Email / SMTP**. You can also open it directly at `/admin/settings/email`.

<p align="center">
  <img src="https://raw.githubusercontent.com/rj-nexus/rj-nexus.github.io/refs/heads/main/assets/image/screenshot-20-12/Screenshot%202026-12-20%20025359.png" alt="Email / SMTP settings page" width="90%"/>
</p>

> **Note:** In the screenshot, the gray text inside **Mail Host** and **From Name** is only an example (a placeholder). It is not a saved value. Your own values must be typed in.

## What you need before you start

Get these five things from your email provider. They are usually in the provider's help pages, under a title such as "SMTP settings" or "Send email from an app":

1. **Server address** (the host), for example `smtp.example.com`
2. **Port**, a number such as `587` or `465`
3. **Encryption type**, usually TLS or SSL
4. **Username**, usually your full email address
5. **Password**, which for some providers is a special *app password* and not your normal login password (see the Gmail section below)

## The fields

| Field | What to enter |
|---|---|
| **Mail Driver** | How the site sends mail. Choose **smtp** to send through a mail server. |
| **Mail Host** | The address of your provider's mail server, for example `smtp.gmail.com`. |
| **Mail Port** | The port number your provider tells you to use. The most common one is **587**. |
| **Mail Username** | The account you log in with, usually the full email address. |
| **Mail Password** | The password for that account, or an app password if your provider requires one. It is shown as dots. |
| **Mail Encryption** | How the connection is protected. The port decides which one you need: usually **TLS** for port 587 and **SSL** for port 465. Check your provider's page. |
| **From Address** | The sender address visitors see on your emails. Leave it empty to use the system default. Many providers only accept an address that belongs to the account you log in with. |
| **From Name** | The sender name visitors see, for example your site name. Leave it empty to use the system default. |

Two buttons are at the bottom of the form:

- **Save** stores the settings.
- **Send Test Email** sends a test message, so you can confirm that everything works.

## Step by step

1. Go to **Settings → Email / SMTP**.
2. Set **Mail Driver** to `smtp`.
3. Type the **Mail Host** from your provider.
4. Type the **Mail Port**.
5. Type your **Mail Username** and **Mail Password**.
6. Choose the **Mail Encryption** that matches your port.
7. Optional: fill in **From Address** and **From Name**.
8. Click **Save**.
9. Click **Send Test Email**.
10. Open the inbox that should receive the test message. If you do not see it within a minute, check the **Spam** folder.

If the test succeeds, your site can now send emails.

## Example: Gmail

Gmail works with RJ Nexus, but it does not accept your normal Google password for apps. You need an **app password**.

1. Turn on **2-Step Verification** in your Google account.
2. In your Google account, create an **App password** and copy it.
3. Use these values:

| Field | Value |
|---|---|
| **Mail Host** | `smtp.gmail.com` |
| **Mail Port** | `587` |
| **Mail Encryption** | TLS |
| **Mail Username** | Your full Gmail address |
| **Mail Password** | The app password from step 2 |

Google may change how its accounts work, so if these steps do not match what you see, check Google's own help pages for "sign in with app passwords".

## Example: your hosting provider's mail

Most hosting providers give you an email account together with your hosting plan. Look for the "mail client settings" or "manual settings" of that account in your hosting control panel. They list the host, port, encryption and username to enter here.

## Testing without sending real emails

If you only want to try the feature, you can use a mail testing service. These services give you SMTP details that catch every message in a private inbox instead of delivering it, so nobody receives your test emails.

## Troubleshooting

| Problem | What to try |
|---|---|
| Settings do not save | Make sure you are on **v1.12.5 or newer**. An older bug prevented SMTP settings from saving, and it was fixed in v1.12.5. |
| **Authentication failed** | The username or password is wrong. Retype them carefully. For Gmail, use an app password, not your normal password. |
| **Connection timed out** | The host or port is wrong, or your hosting blocks outgoing mail connections. Check the values with your provider, and ask your host whether it allows outgoing SMTP. Some hosts only allow one specific port. |
| Encryption or certificate errors | The encryption does not match the port. Try **TLS** with port **587**, or **SSL** with port **465**. A common mistake is a port 587 with encryption set to **None**. |
| The test email never arrives | Check **Spam**. Then check the log for details at **Tools → Logs**. |
| The email arrives, but in Spam | Use a **From Address** that belongs to your own domain and the same account you log in with. Ask your provider how to set up SPF and DKIM for your domain. |
| Form notifications do not arrive, but the test email does | Check the recipient address in the form's own settings, and check **Spam**. |

## Keep your credentials safe

- Use a dedicated email account or an **app password** for your site, not your personal main password.
- Never post a screenshot of this page with your real username or password in it. Blur those fields first.
- If you think a password was exposed, change it at your email provider and update it here.
