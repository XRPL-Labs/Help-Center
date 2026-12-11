---
description: How to change your passcode, and what to do if it no longer works
---

# Changing or resetting your 6-digit passcode

Your passcode is the 6-digit code you chose when you first set up Xaman. Xaman asks for it, or for your biometrics[^1], when you open the app and when you sign a transaction. If you chose a separate signing password for an account, that password approves the account's transactions instead. A passcode nobody can guess means that someone who picks up your phone still cannot open Xaman or move your funds.

Your passcode is not your [account secret](#user-content-fn-2)[^2]. The passcode protects Xaman on this one phone, while the account secret is what controls your account on the [XRP Ledger (XRPL)](#user-content-fn-3)[^3]. Forgetting your passcode therefore does not cost you your accounts, as long as you still have the account secret for each one. The passcode protects the app itself, so everything here works the same for your accounts on the XRP Ledger and on Xahau[^4].

What to do next depends on whether Xaman still accepts your passcode:

* **It still works, and you want a new one: change it in Settings.** Your accounts stay exactly as they are, and it takes about a minute. The _Change your passcode_ section shows how.
* **It no longer works: reinstall Xaman.** Xaman has no way to reset a passcode, so you remove the app, install it again, and add your accounts back. The _Reset a passcode that no longer works_ section walks you through it safely.

### Before you get started

* To change your passcode, you need your current passcode.
* To reset a passcode that no longer works, you need the account secret for each account you want back, or the [Xaman card](#user-content-fn-5)[^5] for a card account.

### Change your passcode

If you can still open Xaman, you can change your passcode from the **Security** screen. Nothing else changes: your accounts, contacts, and settings all stay where they are.

1. Tap **Settings** > **Security**.
2.  Tap **Change passcode**.

    <figure><img src="../.gitbook/assets/security-change-passcode@2x.png" alt="The Xaman Security screen, with an arrow pointing to the Change passcode option" width="375"><figcaption><p>Change passcode on the Security screen</p></figcaption></figure>
3. Enter your current passcode.
4. Enter your new passcode.
5. Enter your new passcode again to confirm it. Xaman shows **Encrypting** for a moment, then returns to the **Security** screen.

The next time Xaman asks for your passcode, your new one opens it.

Pick a passcode that someone who knows you could not guess. Repeated or sequential digits, such as 111111 or 123456, are the first ones anyone tries, and so are birthdays and other dates that mean something to you. Anyone who has your phone and your passcode can open Xaman, and can sign for every account that does not use a separate signing password. Treat your passcode the way you would treat the key to your front door.

### Reset a passcode that no longer works

Your passcode never leaves your phone, so nobody at XRPL Labs, including our support team, can look it up or reset it. The only way to set a new passcode without the old one is to delete Xaman, install it again, and add your accounts back. Deleting the app removes everything Xaman kept on this phone. Your accounts themselves are on the XRP Ledger, though, and deleting an app cannot touch them. When you add an account back with its account secret, you get the very same account, with the same r-address[^6], balance, and tokens.

#### Stop guessing if Erase data might be on

Xaman has an option called **Erase data** on the **Security** screen. When it is on, Xaman erases all of its account data after 10 failed passcode attempts and starts over like a fresh install. That ends in the same place as a reinstall, only it can happen before you have your account secrets ready. **Erase data** is off unless you turned it on yourself.

{% hint style="warning" %}
With **Erase data** on, 10 wrong passcodes remove every account from Xaman. An account whose secret you have not found yet could then be out of reach. Stop guessing until you have the account secret for every account.
{% endhint %}

#### Find what each account needs

Each kind of account comes back in its own way, so go through your accounts one at a time:

* **An account you created or imported with an account secret: its secret.** That is its Secret Numbers, Family Seed, or Mnemonic. You enter it again to bring the account back.
* **A Xaman card account: the card.** The account secret never leaves the card's chip, so you bring the account back by importing the card again. Have your Primary card ready, and your Backup card if you use one.
* **A** [**Read only**](#user-content-fn-7)[^7] **account: its r-address.** Xaman never held a secret for this account, so its address is all you need to add it again.

If Xaman still opens with your face or fingerprint, take a few minutes for one useful check first. Write down the r-address of each account you see, so you have a list of exactly what you are bringing back. Then test each account secret you wrote down against that list, as [_How to Test or Verify your Account Secret_](how-to-test-your-account-secret.md) explains. When every secret opens the account you expect, you can reinstall knowing each account will come back.

{% hint style="danger" %}
Deleting Xaman removes every account from the app. An account whose secret or Xaman card you do not have cannot be added back, and its funds stay out of your reach. Find the secret or card for each account first.
{% endhint %}

If a secret is missing, keep Xaman installed and read [_I've lost my account secret_](ive-lost-my-account-secret.md) first. Xaman is a self-custody[^8] wallet: only you hold your account secrets, so we cannot recover one, freeze an account, or reverse a transaction. Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it. We offer support only through the Xaman Support xApp, never on social media.

#### Reinstall Xaman and add your accounts back

Once you have a secret or card for every account, the reinstall itself takes a few minutes.

1. Delete Xaman from your phone.
2. Install Xaman again from the App Store or Google Play.
3. Open Xaman and follow the setup screens.
4. When Xaman asks for a passcode, enter a new one that nobody could guess.

[_Installing Xaman_](../getting-started-with-xaman/what-is-xaman/installing-xaman.md) has the full install steps if you need them. Then add each account back, in the way that fits it:

* **An account with an account secret:** tap **Settings** > **Accounts** > **+ Add account**, then **Import an existing account**. [_How to import your Secret Numbers_](../your-accounts/importing-your-account/...with-secret-numbers.md), [_How to import your Family Seed_](https://help.xaman.app/app/your-accounts/importing-your-account/...with-a-family-seed), and [_How to import your Mnemonic_](https://help.xaman.app/app/your-accounts/importing-your-account/...with-a-mnemonic) cover each format step by step.
* **A Xaman card account:** import the card again, as [_Importing your Xaman card_](../xaman-cards/...a-xaman-tangem-card.md) describes.
* **A Read only account:** add it with its r-address, as [_How to import an account in Read Only mode_](../your-accounts/importing-your-account/...in-read-only-mode.md) describes.

Each account you add back appears with its usual r-address and balance. If an r-address is not the one you expected, the secret you entered belongs to a different account. Your original account is still on the XRP Ledger, and it comes back when you enter its own secret.

#### What a reinstall does not bring back

A fresh install starts with a clean slate, so a few things that lived only in the app on this phone do not return:

* **Your Address Book: cleared.** Add your saved contacts again as you need them.
* **Your Xaman Support tickets: no longer reachable from the app.** Open a new ticket if you still need help.
* **Your app settings and account names: back to their defaults.** Set them again in **Settings** > **General**.
* **Separate signing passwords: chosen again.** If an account had its own signing password, you choose one again when you import it.

Your balances, tokens, NFTs, and transaction history all return, since they are on the XRP Ledger rather than in the app.

### Frequently asked questions

**Where can I find my account secret in Xaman?**

Xaman shows the Secret Numbers for a new account only once, while you create it, and asks you to write them down. After that, Xaman has no way to show them again, and neither do we. If you imported an account with a Family Seed or a Mnemonic, the secret is wherever you kept it when you imported it. [_Can I view/export my account secret?_](can-i-view-export-my-account-secret.md) explains why Xaman works this way.

**I've lost my account secret. What should I do?**

Keep Xaman installed, and do not reset your passcode yet. While the account is still in Xaman on this phone, the app may be the only way left to sign for it. [_I've lost my account secret_](ive-lost-my-account-secret.md) explains the options you still have, and which one fits your situation.

**How can my passcode work one minute and stop working the next?**

Xaman does not change your passcode by itself. If Xaman keeps rejecting a passcode you are sure of, the _Reset a passcode that no longer works_ section is the way forward, and your accounts are waiting for you on the XRP Ledger.

Still have questions about your passcode? Tell us what is going on, and we will help.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Security screen](../using-the-xaman-app/understanding-the-settings-options/security-screen.md)
* [How to configure biometrics](how-to-configure-biometrics.md)
* [How to Test or Verify your Account Secret](how-to-test-your-account-secret.md)
* [I've lost my account secret](ive-lost-my-account-secret.md)
* [Changing or resetting your account password](resetting-the-account-signing-password.md)
* [Got a new phone?](../your-accounts/importing-your-account/migrate-to-a-new-phone.md)

[^1]: Unlocking Xaman with your face or fingerprint instead of typing your passcode.

[^2]: The secret that controls your account, as Secret Numbers, a Family Seed, or a Mnemonic. Never share it with anyone.

[^3]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^4]: A separate network, related to the XRP Ledger, with its own accounts and its own coin, XAH.

[^5]: A physical card with a secure chip that creates and keeps an account secret. The secret never leaves the card.

[^6]: Your account's address on the XRP Ledger. It always starts with "r", and it is safe to share.

[^7]: An account you can view in Xaman but cannot sign transactions for.

[^8]: You alone hold the keys to your account. No company, including Xaman, can move, freeze, or recover your funds for you.
