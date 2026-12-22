---
description: Why Xaman warns that your account is on another device, and what to do
---

# Account present on another device

Xaman shows this warning when one of your accounts is added to Xaman on another phone or tablet. Most of the time there is a simple explanation: you set up a new phone and imported your account yourself. If you did not, the warning matters a great deal, because it means someone else has your [account secret](#user-content-fn-1)[^1]. This article helps you work out which case you are in, and walks you through what to do right away if it was not you.

Xaman is a self-custody wallet. Only you hold your account secrets, so we cannot freeze your account, block the other device, recover a lost secret, or reverse a transaction. What we can do is warn you, and that is what this message is for.

### What you see

The warning arrives in **Xaman Messages**, titled with your account's r-address[^2]. It looks like this:

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FioUgbL10MrwXb0DmAsEg%2Faccount-present-message-mockup-new-device.png?alt=media&#x26;token=1c09c6c0-595e-4d7c-a676-45a2e9c37f02" alt="The Account present on another device warning in Xaman Messages" width="375"><figcaption><p>The warning names the account by its r-address</p></figcaption></figure>

### Why it happens

Xaman shows this warning in one of two situations. Either you installed Xaman on a new phone or tablet and imported your account there, or someone else imported your account secret into Xaman on their own device. To Xaman, both look the same: an account that has appeared on a device it has not been on before.

Xaman cannot tell you who added your account, where the device is, or what kind of device it is. We do not collect personal information, so that information simply does not exist on our side. Only you can tell whether the new device is yours.

### What you can do

#### If you added your account to a new device

You do not need to do anything. The warning is Xaman letting you know that your account is now on more than one device, which is exactly what you did. If you no longer use the old device, consider removing the account from it, so fewer devices hold your account secret.

#### If you did not add your account to a new device

Treat this as an emergency. Someone else has your account secret, and they can move your funds at any moment, from their own device. Every minute counts, so protect your funds first and investigate afterward.

{% hint style="danger" %}
Someone else can control your account. Anything left in it can be taken at any moment, and a stolen transaction cannot be reversed. Protect your funds now, before you do anything else.
{% endhint %}

Act now, using one of these two options. Moving your funds is usually the fastest and safest, since it does not depend on getting there before the other person does. Rekeying lets you keep your account and its r-address, but it takes two transactions, and someone who acts first could lock you out.

**Option 1: Move your funds to another account that only you control.**

Send all your XRP and tokens there, then stop using the old account. If you create a new account for this, write its account secret down on paper only, and keep it somewhere private. Until you know how your old account secret got out, avoid saving the new one in photos, notes, or anywhere else digital, and make sure no one can see your screen while you write it down. A Xaman card account is another good choice, since its account secret never leaves the card. This article shows you how to send your funds:

* [Sending XRP and tokens from Xaman](../../sending-receiving-and-cashing-out/sending-tokens-from-xaman.md)

**Option 2: Rekey your account, then disable the master key.**

This stops your old account secret from working, so the other device can no longer sign anything for your account. Rekeying gives your account a new key that only you hold, and it has to come first: the XRP Ledger only lets you disable the [master key](#user-content-fn-3)[^3] once a new key is in place. Follow these two articles in order:

* [Rekeying your XRP Ledger account](../how-to-rekey-your-account.md)
* [Disabling your master key](../how-to-disable-the-master-key.md)

### Find out how your account secret got out

Once your funds are safe, it is worth working out how someone got your account secret, so it cannot happen again. Account secrets usually get out in ordinary ways that are easy to miss. Go through these questions honestly, and take your time:

* Did you ever type your account secret into a website, a form, another wallet, or an "airdrop" or "validation" page?
* Is your account secret saved anywhere digital, such as a photo, a screenshot, a note, an email, or a cloud backup?
* Did you share your account secret with anyone, including someone who said they were from support?
* Did you recently install a new app, a browser extension, or a file from outside the official stores?
* Did anyone ask you to install a screen-sharing or remote-access app?

If you cannot find the cause, check your phone for apps you do not recognize, especially screen-sharing or remote-access apps, and remove them. For the habits that matter most, see [_Security in Xaman_](../security-in-xaman.md).

### Frequently asked questions

**Can Xaman tell me who added my account?**

No. Xaman can only tell that your account appeared on a device it had not seen before. We do not collect personal information, so there is no name, location, or device type to share.

**Can Xaman block the other device?**

No. Anyone who has your account secret can use it in any wallet, not only in Xaman, so blocking one device would not protect you. Moving your funds to a safe account, or rekeying your account, is what protects you.

**My funds are already gone. What should I do?**

Stop using the account, and create a new account on a device you trust. Report the theft to your local police or national cybercrime authority, with your r-address and the transaction details. Be careful of anyone who contacts you offering to recover your funds, including people claiming to be investigators. Recovery scams often target people who have just lost crypto. To work through what to do next, open [_I've been scammed_](../../scams-and-staying-safe/ive-been-scammed.md).

**Will Xaman support ask for my account secret to help me?**

Never. Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it. We only offer support through the Xaman Support xApp, never through social media.

Not sure which option to choose, or need a hand? Tell us what happened, and we will help.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Security in Xaman](../security-in-xaman.md)
* [How to create an XRP Ledger account](../../getting-started-with-xaman/what-is-xaman/how-to-create-an-xrpl-account.md)
* [Rekeying your XRP Ledger account](../how-to-rekey-your-account.md)
* [Disabling your master key](../how-to-disable-the-master-key.md)
* [Sending XRP and tokens from Xaman](../../sending-receiving-and-cashing-out/sending-tokens-from-xaman.md)
* [I've been scammed!](../../scams-and-staying-safe/ive-been-scammed.md)

[^1]: The secret that controls your account, as Secret Numbers, a Family Seed, or a Mnemonic. Never share it with anyone.

[^2]: Your account's address on the XRP Ledger. It always starts with "r", and it is safe to share.

[^3]: The key created with your account, from its account secret. It can be turned off once another key is in place.
