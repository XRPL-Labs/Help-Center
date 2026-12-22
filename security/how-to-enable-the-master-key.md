---
description: How to let your account secret sign again, using your regular key account
---

# Enabling your master key

Your master key is the key that comes from your [account secret](#user-content-fn-1)[^1]. While it is turned off, your account secret cannot sign anything, and your [regular key](#user-content-fn-2)[^2] account does all the signing for your account. Turning the master key back on lets your account secret sign again, alongside the regular key. Your XRP and tokens stay exactly where they are, and nothing else about your account changes.

People usually turn the master key back on for one of two reasons. Some want to remove their regular key, which the XRP Ledger does not allow while the regular key is the only way to sign. Others want to sign with their main account again, without using the second account each time. If you turned the master key off because your account secret leaked, read the _If your account secret has leaked_ section before you go any further.

### Before you get started

Check that you have these three things in place:

* Your regular key account in Xaman, with **Full access**. While the master key is off, it is the only account that can sign for your main account.
* Your main account in Xaman. While its master key is off, it still reads **Full access**, since your regular key account can sign for it.
* Enough XRP in your main account to pay the [network fee](#user-content-fn-3)[^3].

{% hint style="danger" %}
Turning the master key back on lets your account secret sign again. Anyone who has a copy of it can then move all of your funds. If your account secret may have leaked, leave the master key off, or move your funds to a new account instead.
{% endhint %}

### Turn the master key back on

Xaman has no button for this, just as it has none for setting a regular key or turning the master key off. You use XRP Ledger Services, the site Xaman has pointed people to for years, made by an independent XRP Ledger developer. It prepares the transaction and sends it to Xaman, where you check it and sign. The master key cannot sign while it is off, so Xaman signs this transaction with your regular key account for you.

You sign in to XRP Ledger Services first, so it knows which account to change. If you skip that, the site asks you to sign in when you send the request, and you then have to send it a second time. These steps use your phone, with XRP Ledger Services open in your phone's web browser.

#### Sign in to XRP Ledger Services

If XRP Ledger Services already shows **Logout**, you are signed in. Check that the r-address under it is your main account's, and if it is not, tap **Logout** and sign in again.

1. In your phone's web browser, go to [XRP Ledger Services](https://xrpl.services/).
2. Tap **Sign in with Xaman**. Xaman opens a **Sign In** request.
3. Under **Sign As**, select your main account, then use **Slide to accept**.
4. Enter your passcode or use biometrics if Xaman asks, then tap **Next**. XRP Ledger Services opens again.
5. Check that your main account's r-address shows under **Logout**.

#### Send and sign the change

1. Tap **Account Set** to open it. While the master key is off, **Disable Master Key** shows as ticked.
2. Clear the **Disable Master Key** checkbox. A red warning appears under it.
3. Tap **Send Account Settings to Xaman**.
4. Check that **SUMMARY** shows **Enable Master Key**, then tap **Sign with Xaman**. Xaman opens.
5. Enter your passcode or use biometrics if Xaman asks. The **Review transaction** screen opens.
6. Check that **Sign with** shows your main account, and **Clear Flag** shows **asfDisableMaster**.
7. Use **Slide to accept**.

> **\[IMAGE PLACEHOLDER]**
>
> * **File:** enable-review-transaction-clear-flag@2x.png (width 456)
> * **Description:** The Review transaction screen for turning the master key back on, from Sign with to Clear Flag, with Stargate signing. The standard arrow points right at asfDisableMaster
> * **Caption:** Clear Flag shows asfDisableMaster when you turn it back on
> * **Alt text:** The Review transaction screen with Stargate under Sign with and asfDisableMaster under Clear Flag

### Check that it worked

Xaman's **Accounts** screen cannot tell you, since your main account reads **Full access** whether the master key is on or off. Sign in to XRP Ledger Services as your main account again, and open **Account Set**. **Disable Master Key** now shows as cleared, and your account secret can sign again. Your regular key account keeps its **Regular key for** line, since it can still sign for your main account too.

### Your regular key keeps working

Turning the master key back on does not remove your regular key. From now on, either key can sign anything for your main account, so whoever holds either one has full control of it. When you sign for your main account, Xaman may ask which of the two accounts should sign. If you no longer need the regular key, you can remove it by opening [_Rekeying your XRP Ledger account_](https://help.xaman.app/app/security/how-to-rekey-your-account) and going to its _Change or remove a regular key_ section.

### If your account secret has leaked

Turning the master key back on gives your account secret its power back, wherever a copy of it is. Anyone else who has that secret can sign anything for your account the moment the master key works again. They could send your funds away, set a regular key of their own, and turn the master key off to lock you out. A transaction they sign cannot be reversed, by Xaman or by the XRP Ledger.

If your secret may have leaked, keep the master key off, or move your funds to a new account that only you control. You can compare both options in [_Account present on another device_](https://help.xaman.app/app/security/all-about-security/account-present-on-another-device). Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it. We only offer support through the Xaman Support xApp, never through social media.

### Frequently asked questions

**Can I turn the master key back on without my regular key account?**

No. While the master key is off, only your regular key can sign for your account, or a multi-signing[^4] setup if you have one. Xaman is a self-custody wallet, so only you hold your account secrets, and we cannot sign for you or recover a lost one. If the regular key account's secret is lost as well, no one can ever sign for your account again, including us.

**Why does my main account still say Full access while the master key is off?**

Your regular key account is in Xaman, and it can sign for your main account, so Xaman shows **Full access**. To see whether the master key is on or off, sign in to XRP Ledger Services as your main account and open **Account Set**. **Disable Master Key** is ticked while the master key is off.

**Will my old account secret work again?**

Yes. It is the same account secret you had before, so there is nothing new to write down. Keep it as safe as ever, since from now on it can sign for your account again.

**Does turning the master key back on remove my regular key?**

No. Both keys can sign until you remove one of them. The _Your regular key keeps working_ section explains how to remove the regular key if you no longer need it.

Still unsure whether to turn your master key back on? Tell us why you turned it off, and we will help you decide.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Disabling your master key](https://help.xaman.app/app/security/how-to-disable-the-master-key)
* [Rekeying your XRP Ledger account](https://help.xaman.app/app/security/how-to-rekey-your-account)
* [Account present on another device](https://help.xaman.app/app/security/all-about-security/account-present-on-another-device)
* [How to Test or Verify your Account Secret](https://help.xaman.app/app/security/how-to-test-your-account-secret)
* [Security in Xaman](https://help.xaman.app/app/security/security-in-xaman)

[^1]: The secret that controls your account, as Secret Numbers, a Family Seed, or a Mnemonic. Never share it with anyone.

[^2]: A second key that can sign for your account, such as a Backup card.

[^3]: A tiny amount of XRP paid with every transaction. It is destroyed, not paid to anyone, which protects the network from spam.

[^4]: A setup where several keys must sign together before a transaction goes through.
