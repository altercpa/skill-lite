# Profile and sign-in

Everything about your account is in one place, the "My profile" page: personal details, password, API token and two-factor authentication. To open it, click your name in the menu and choose "Profile". If your tracker has the [Inclusive design](lighter.md#switch) add-on module, its block is on this page too, and that's where you turn on the second interface.

The settings of the tracker itself - goals, events, table columns, site storage and others - are collected on the "[Tracker settings](settings.md)" page.

<a id="data"></a>
## Personal details

The whole form, password included, is saved with a single button.

![The "My profile" page: personal details, password and API token in one form with a save button](img/profile-form.png)

- **Your name** - a required field: leave it empty and you get an error, and nothing is saved at all. It's nothing more than a word shown on the site, so it can be anything you like.
- **E-mail** - your login for signing in.
- **Language** - one of the tracker's languages or "— auto —".
- **Timezone** - the same as the tracker's by default. The field is only there if personal time zones are allowed.
- **Appearance** - how the site looks, if the tracker gives you a choice.
- **Avatar** - a JPG, PNG, GIF or WEBP picture, which gets cropped to a square. Once you have an avatar, the "Remove existing avatar" checkbox appears.
- **Contacts** - the set of fields depends on your tracker.

If you're on a [team](team.md), other members may be able to see your name, email and contacts.

> [!WARNING]
> **Important!** If the new email already belongs to another account or doesn't look like an email address at all, the tracker silently keeps the old one and saves everything else. A typo, on the other hand, goes unnoticed, and the misspelled address becomes your login. So check this field both before and after saving. If the address has changed, sign in again with the new one on your other devices.

<a id="password"></a>
## Changing the password

Come up with a strong password of up to 32 characters, type it into the "Password" field, repeat it in the "Confirmation" field and save the form. You stay signed in in this browser, but on every other device you'll have to sign in again.

> [!WARNING]
> **Important!** If the two passwords don't match or the second field is empty, the password doesn't change, even though the tracker still reports that everything was saved.

<a id="token"></a>
## API token

The "API-interface" block has an "API token" field: your user ID and a key, joined by a hyphen. You need the token for [API requests](../../references/api.md).

> [!WARNING]
> **Important!** The token opens your account without a password or a code. Never show it to anyone. For postbacks, give affiliate networks the link with your [postback key](../../references/api-tracker.md#postback) instead.

If the token falls into the wrong hands, click "Generate new API token" below the field and confirm. The old token stops working immediately. Replace it in your scripts and postbacks, download your [filter files](code.md#download) again and [set up the site storage](sites.md#change) once more. The full list is in the description of the [API key reset](../../references/api-profile.md#reset).

<a id="twofa"></a>
## Two-factor authentication

With two-factor authentication (2FA), signing in takes not only your password but also a one-time code from an app on your phone. Any app that generates such codes will do, Google Authenticator for example. The "Two-factor authentication" block is below the form and also shows whether the protection is on.

To turn it on:

1. Click "Enable two-factor authentication".
2. Scan the QR code with the app or type the "2FA key" into it by hand.
3. Enter the "2FA code" from the app and click "Enable two-factor authentication".

![The window that turns 2FA on: the key, the QR code, a field for the code from the app and the buttons to enable it now or set it up later](img/profile-2fa.png)

Until you enter a correct code, the protection stays off. The "Set it up later" button simply closes the window.

To turn 2FA off, enter the current code in the same block and click "Disable two-factor authentication".

If the tracker says "Incorrect code", check the clock on your phone: it has to be accurate, and being off by more than half a minute to a minute can already get in the way.

Lost your phone? You can't turn 2FA off yourself without a code. Contact your administrator, who can disable the protection or give you the key to set the app up again.

<a id="signin"></a>
## Signing in

Enter your email and password. If 2FA is on, the next screen asks for the code from the app, and it does so every time you sign in anew. To leave that screen and use another account, click "Sign in as a different user".

The sign-in screen only has a registration button on trackers where registration is open.

> [!WARNING]
> **Important!** After ten or so wrong passwords or codes, the account stops accepting even the right ones. Don't keep trying: every new attempt only makes the lockout longer. Stop and wait, the counter goes down by one attempt a minute. If there are too many failed attempts, signing in from your network is blocked for a while too.

<a id="recover"></a>
## Forgot your password?

On the sign-in screen, click "Forgot your password?", enter your email and click "Recover password": you'll get a message with a link. If a [Telegram bot](tgbot.md#mail) is connected to your account, the message may land in the chat with the bot instead of your inbox. If there's no such address in the system, the tracker shows an error.

The link lets you straight into your account, though with 2FA on it asks for the code first. The password doesn't change by itself, so set a new one [in your profile](#password).

> [!WARNING]
> **Important!** The link never expires: it works until the password or email changes. Be sure to change the password, and don't forward the message to anyone.

There are API functions for your own scripts: [signing in with an email and password](../../references/api-profile.md#login) and [password recovery](../../references/api-profile.md#recover).
