---
description: How to stop your account secret from signing, once a regular key is in place
---

# Disabling your master key

Your master key is the key that comes from your [account secret](#user-content-fn-1)[^1]. Until you change something, it is the only thing that can sign for your account. Once you have set a [regular key](#user-content-fn-2)[^2], you can turn the master key off, so the regular key becomes the only way to sign. People do this when they want their account secret to stop working, for example because they think it has leaked, or because they want all signing to happen from one account they keep somewhere safer.

It is a powerful change, so it pays to slow down. After this, your account depends entirely on the regular key account, so the steps below start by making sure that account is ready. The change is not permanent, since your regular key account can turn the master key back on later.

### Before you get started

Check that you have all four of these in place:

* A regular key already set on your account, belonging to another account you hold with **Full access** in Xaman. To set one, follow [_Rekeying your XRP Ledger account_](how-to-rekey-your-account.md).
* Your main account in Xaman, with **Full access**.
* Enough XRP in your main account to pay the [network fee](#user-content-fn-3)[^3].
* The regular key account's secret written down and tested, with [_How to Test or Verify your Account Secret_](how-to-test-your-account-secret.md).

{% hint style="danger" %}
Once the master key is off, only your regular key account can sign for your account. If you lose that account's secret too, no one can ever sign for your account again, including us. Test the regular key account's secret before you start.
{% endhint %}

### Disable the master key

Xaman has no button for this on purpose, just like setting a regular key. You use XRP Ledger Services, the site Xaman has pointed people to for years, made by an independent XRP Ledger developer. It prepares the transaction and sends it to Xaman, where you check it and sign.

You sign in to XRP Ledger Services first, so it knows which account to change. If you skip that, the site asks you to sign in when you send the request, and you then have to send it a second time. These steps use your phone, with XRP Ledger Services open in your phone's web browser.

#### Sign in to XRP Ledger Services

If XRP Ledger Services already shows **Logout**, you are signed in. Check that the r-address under it is your main account's, and if it is not, tap **Logout** and sign in again.

1. In your phone's web browser, go to [XRP Ledger Services](https://xrpl.services/).
2. Tap **Sign in with Xaman**. Xaman opens a **Sign In** request.
3. Under **Sign As**, select your main account, then use **Slide to accept**.
4. Enter your passcode or use biometrics if Xaman asks, then tap **Next**. XRP Ledger Services opens again.
5. Check that your main account's r-address shows under **Logout**.

#### Send and sign the change

1. Tap **Account Set** to open it.
2. Select the **Disable Master Key** checkbox. A red warning appears under it.
3. Tap **Send Account Settings to Xaman**.
4. Check that **SUMMARY** shows **Disable Master Key**, then tap **Sign with Xaman**. Xaman opens.
5. Enter your passcode or use biometrics if Xaman asks. The **Review transaction** screen opens.
6. Check that **Sign with** shows your main account, and **Set Flag** shows **asfDisableMaster**.
7. Read the **WARNING** and **DANGER** notes under **Memo**, then use **Slide to accept**.
8. Read Xaman's warning, then tap **Continue**.
9. Under **Signing**, keep your main account selected, then tap **Sign**.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FUUlK2ek26maECZlNBpPu%2Fdisable-review-transaction-set-flag%402x.png?alt=media&#x26;token=05f877ed-1d6b-4c97-9a76-d4268cf18b28" alt="The Review transaction screen with Stargate under Sign with and asfDisableMaster under Set Flag" width="457"><figcaption><p>Set Flag shows asfDisableMaster when you turn it off</p></figcaption></figure>

### Check that it worked

Xaman's **Accounts** screen cannot tell you, since your main account still reads **Full access** while your regular key account is in Xaman. Sign in to XRP Ledger Services as your main account again, and open **Account Set**. **Disable Master Key** now shows as ticked, and your account secret can no longer sign. From now on, your regular key account signs for your main account.

### Turn the master key back on

If you change your mind, your regular key account can turn the master key back on, since the master key cannot sign while it is off. Your account secret then works again, exactly as before. To do it, follow [_Enabling your master key_](how-to-enable-the-master-key.md).

### If your account secret has leaked

Disabling the master key only protects you if you get there first. Anyone who has your account secret can set their own regular key, or turn the master key off themselves, and lock you out. If you think someone is already using your secret, moving your funds to a new account is often the safest choice, since it does not depend on winning that race. You can compare both options in [_Account present on another device_](all-about-security/account-present-on-another-device.md).

Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it. We only offer support through the Xaman Support xApp, never through social media.

### Frequently asked questions

**Should I still keep my account secret after disabling the master key?**

Yes. It no longer signs while the master key is off, but it works again the moment the master key is turned back on. Keep it as safe as before.

**Why does my main account still say Full access after I turned off the master key?**

Your regular key account is in Xaman, and it can sign for your main account, so Xaman shows **Full access**. To see whether the master key is on or off, sign in to XRP Ledger Services as your main account and open **Account Set**. **Disable Master Key** is ticked while the master key is off.

**What happens if I lose the regular key account too?**

Your account would be locked for good, with your funds still in it. Xaman is a self-custody wallet, so we cannot recover a lost account secret or sign for you. No one can sign for your account again, including us, which is why testing the regular key account's secret comes first.

**Can I disable the master key without a regular key?**

No. The XRP Ledger refuses, since it would leave the account with no way to sign. You need a regular key, or a multi-signing[^4] setup, in place first. These are rules of the XRP Ledger itself, not of Xaman.

Not sure whether to turn your master key off? Tell us what you are trying to do, and we will help you decide.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Rekeying your XRP Ledger account](how-to-rekey-your-account.md)
* [Enabling your master key](how-to-enable-the-master-key.md)
* [How to Test or Verify your Account Secret](how-to-test-your-account-secret.md)
* [Account present on another device](all-about-security/account-present-on-another-device.md)
*   [Security in Xaman](security-in-xaman.md)



[^1]: The secret that controls your account, as Secret Numbers, a Family Seed, or a Mnemonic. Never share it with anyone.

[^2]: A second key that can sign for your account, such as a Backup card.

[^3]: A tiny amount of XRP paid with every transaction. It is destroyed, not paid to anyone, which protects the network from spam.

[^4]: A setup where several keys must sign together before a transaction goes through.
