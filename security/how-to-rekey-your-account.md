---
description: How to let a second account sign for yours, and when it makes sense
---

# Rekeying your XRP Ledger account

Every XRP Ledger (XRPL) account starts with one key, its [master key](#user-content-fn-1)[^1], which comes from its [account secret](#user-content-fn-2)[^2]. Rekeying adds a second key, called a regular key, that can sign for the account as well. The regular key belongs to another account you control, so you can approve transactions for your main account from that second account. Your XRP and tokens stay exactly where they are.

People rekey for two main reasons. Some want a second way to sign, kept somewhere separate, so that losing one key does not lock them out. If you use Xaman cards, you have seen this already: your Backup card is a regular key for your Primary card's account. Others rekey because they believe their account secret has leaked, and want to take signing away from it, which takes a second step after this one. Xahau accounts can be rekeyed too, as [_How to Rekey a Xahau account_](../xahau/how-to-rekey-a-xahau-account.md) explains.

### Before you get started

Check that you have both of these in place:

* Your main account in Xaman, with **Full access** and enough XRP to pay the [network fee](#user-content-fn-3)[^3].
* A second account in Xaman, also with **Full access**. It does not need any XRP, and it does not need to be activated.

{% hint style="danger" %}
A regular key can sign anything for your account, including sending all of your funds away. Anyone who asks you to set a regular key to their address is trying to take your account. Only set a regular key to an account you own and control in Xaman.
{% endhint %}

### Set a regular key

Xaman has no button for this on purpose. A regular key gives full control of an account, and scammers often try to talk people into setting one. To set a regular key, you use XRP Ledger Services, the site Xaman has pointed people to for years, made by an independent XRP Ledger developer. It prepares the transaction and sends it to Xaman, where you check it and sign.

You sign in to XRP Ledger Services first, so it knows which account the regular key is for. If you skip that, the site asks you to sign in when you send the request, and you then have to send it a second time. These steps use your phone, with XRP Ledger Services open in your phone's web browser.

#### Sign in to XRP Ledger Services

If XRP Ledger Services already shows **Logout**, you are signed in. Check that the r-address under it is your main account's, and if it is not, tap **Logout** and sign in again.

1. In your phone's web browser, go to [XRP Ledger Services](https://xrpl.services/).
2. Tap **Sign in with Xaman**. Xaman opens a **Sign In** request.
3. Under **Sign As**, select your main account, then use **Slide to accept**.
4. Enter your passcode or use biometrics if Xaman asks, then tap **Next**. XRP Ledger Services opens again.
5. Check that your main account's r-address shows under **Logout**.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FKxnPuxgc5HLhpH8QP7mz%2Frekey-sign-in-sign-as%402x.png?alt=media&#x26;token=2dde5415-1759-4385-a3a2-f00e44a58c27" alt="Xaman&#x27;s Sign In screen with Stargate selected under Sign As, above the Slide to accept button" width="453"><figcaption><p>The account under Sign As is the one that changes</p></figcaption></figure>

#### Send and sign the regular key

Xaman treats this transaction as security sensitive, so before it shows the details, it asks a few questions about how you came to be signing. If someone else is walking you through this, stop and close the request.

1. Tap **Set Regular Key** to open it.
2. Enter your second account's r-address. Check it character by character.
3. Tap **Send Set Regular Key to Xaman**.
4. Check the address under **Set RegularKey to**, then tap **Sign with Xaman**. Xaman opens.
5. Enter your passcode or use biometrics if Xaman asks. The **Review transaction** screen opens.
6. Answer each safety question.
7. Check that **Sign with** shows your main account, and **Regular Key** shows your second account.
8. Use **Slide to accept**.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FjrzSDjSjXjWk12AYXY4f%2Frekey-review-transaction-regular-key%402x.png?alt=media&#x26;token=821143c3-bc5e-493c-be9b-8fb04f431d6d" alt="The Review transaction screen with Stargate under Sign with and Atlantis under Regular Key" width="457"><figcaption><p>Your second account should appear under Regular Key</p></figcaption></figure>

### Check that it worked

Open **Settings** > **Accounts**. Under your second account's name, the status line now reads **Regular key for** followed by your main account's name. From now on, you can sign for your main account with either account.

### If you rekeyed because your account secret leaked

A regular key on its own does not lock anyone out. The master key keeps working until you turn it off, so anyone who has your account secret can still sign anything for your account. They could send your funds away, or replace your regular key with one of their own. If they then turned off the master key, you would be locked out of your account for good. Your next step is to disable the master key, as soon as you can, with [_Disabling your master key_](how-to-disable-the-master-key.md).

If you think someone is already using your account secret, moving your funds to a new account is often the safest choice, since it does not depend on getting there first. You can compare both options in [_Account present on another device_](all-about-security/account-present-on-another-device.md). Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it.

### Change or remove a regular key

The XRP Ledger allows only one regular key per account. Setting a new one replaces the old one straight away, and the old account can no longer sign. To remove a regular key, sign in and tap **Set Regular Key** as above, then tap **Delete Regular Key** instead of entering an address. Check and sign the request the same way. You can sign the removal with your main account or with the regular key account.

The XRP Ledger also refuses to remove the regular key when it is the only way left to sign. That happens when the master key is disabled and no multi-signing[^4] setup is in place. Removing the key would lock you out for good, so turn the master key back on first, by following [_Enabling your master key_](https://help.xaman.app/app/security/how-to-enable-the-master-key). These are rules of the XRP Ledger itself, not of Xaman, so they work the same way in every wallet.

### Frequently asked questions

**Can I still use my master key after rekeying?**

Yes. Rekeying adds a second key alongside the first, so your master key keeps working until you choose to disable it. Your main account stays **Full access** in Xaman, and you can go on signing with it exactly as before.

**Does the second account need XRP?**

No. It only signs for your main account, so it does not need to be activated. Your main account pays the network fee.

**If someone else has my account secret, can they still use it after I rekey?**

Yes, until you disable the master key. They can sign anything, replace your regular key with their own, and then turn off the master key to lock you out. The _If you rekeyed because your account secret leaked_ section explains what to do, and why moving your funds is often the safer choice.

**Can the regular key move my funds?**

Yes, and that is why it matters who holds it. A regular key can sign any transaction for your account, so set it only to an account you control.

**Why does Xaman ask which account should sign?**

Once your account has a regular key, two accounts can sign for it: your main account, with its account secret, and your regular key account. When both are in Xaman, it shows a **Signing** sheet and asks which one to use. Either works, so you can keep your main account selected and tap **Sign**. If your master key is turned off, Xaman uses your regular key account without asking.

Not sure whether rekeying is right for you? Tell us what you are trying to do, and we will help you decide.



<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Disabling your master key](how-to-disable-the-master-key.md)
* [Enabling your master key](how-to-enable-the-master-key.md)
* [Account present on another device](all-about-security/account-present-on-another-device.md)
* [I've been scammed](../scams-and-staying-safe/ive-been-scammed.md)
* [Security in Xaman](security-in-xaman.md)
* [How to Rekey a Xahau account](../xahau/how-to-rekey-a-xahau-account.md)

[^1]: The key created with your account, from its account secret. It can be turned off once another key is in place.

[^2]: The secret that controls your account, as Secret Numbers, a Family Seed, or a Mnemonic. Never share it with anyone.

[^3]: A tiny amount of XRP paid with every transaction. It is destroyed, not paid to anyone, which protects the network from spam.

[^4]: A setup where several keys must sign together before a transaction goes through.
