---
description: How to take an account off Xaman, and how to bring it back later
---

# Removing an account from Xaman

Removing an account from Xaman takes it off the app on your phone, and nothing more. The account itself lives on the [XRP Ledger (XRPL)](#user-content-fn-1)[^1], so its r-address[^2], balance, tokens, and history stay exactly where they are. People remove accounts they no longer use, tidy up a long list, or start over with a new password, as [_Changing or resetting your account password_](../../security/resetting-the-account-signing-password.md) explains. Whatever the reason, the account is waiting for you whenever you add it back.

What you need to add it back depends on how you added it in the first place. An account added with its [account secret](#user-content-fn-3)[^3] needs that secret again, a Xaman card account needs its card, and a **Read only** account needs only its r-address. Make sure you have the right one for the account first, since Xaman cannot give it back to you later. Removing an account works the same whether you use it on the XRP Ledger or on Xahau, since it only changes the app on your phone.

### Before you get started

* For an account you added with its account secret, its Secret Numbers, Family Seed, or Mnemonic, written down and tested.
* For a Xaman card account, the card. Have your Primary card ready, and your Backup card if you use one.
* For a **Full access** account, your Xaman passcode[^4].

{% hint style="danger" %}
Removing an account from Xaman cannot be undone. Without its account secret or Xaman card, you cannot add the account back, and you lose access to its funds. Test your account secret first with [_How to Test or Verify your Account Secret_](../../security/how-to-test-your-account-secret.md).
{% endhint %}

### Remove an account

Removing an account takes a few taps from its settings. Xaman asks you to confirm, and for a **Full access** account it asks for your passcode too, so nobody else can remove your accounts with your phone in their hand. Xaman does not offer biometrics at this step, so have your passcode ready.

1. Tap **Settings** > **Accounts**.
2. Tap **Edit** beside the account. The **Edit account** screen opens.
3. Scroll to the bottom and tap **Remove from Xaman**.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FB0DwtCNc4XzkZS0hfm8y%2Fedit-account-remove-from-xaman%402x.png?alt=media&#x26;token=da4d9dfd-c220-49ec-9357-98b1f21f1b1e" alt="The bottom of the Edit account screen, with the Transaction Push Notifications and Hidden switches and the Remove from Xaman button" width="443"><figcaption><p>Remove from Xaman sits at the bottom of Edit account</p></figcaption></figure>

4. Tap **Yes, I'm sure** on the warning.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FMzvFsvvweXHGNZFzPX8h%2Fremove-account-warning%402x.png?alt=media&#x26;token=cda37cda-1346-4cc0-9ba7-c338b0d7f859" alt="The Warning message saying the account will be removed from this device, with Cancel and Yes, I&#x27;m sure buttons" width="369"><figcaption><p>Xaman asks you to confirm before it removes an account</p></figcaption></figure>

5. For a **Full access** account, enter your passcode.

The warning reminds you that the account is removed from this device only, and that you can import it again at any time with its account secret. Once you confirm, the account disappears from the **Accounts** list, and a **Read only** account goes without asking for a passcode. If it was the account on your Home screen, Xaman switches to another one.

### Add a removed account back

The way back depends on the kind of account:

* **An account with an account secret: import it again.** Tap **Settings** > **Accounts** > **+ Add account**, then **Import an existing account** and **Full access**, and enter the secret. [_How to import your Secret Numbers_](...with-secret-numbers.md), [_How to import your Family Seed_](...with-a-family-seed.md), and [_How to import your Mnemonic_](...with-a-mnemonic.md) cover each format step by step. Xaman asks you to choose a security level again, so you can add or change a password at this point.
* **A Xaman card account: import the card again.** [_Importing your Xaman card_](../../xaman-cards/...a-xaman-tangem-card.md) shows how.
* **A Read only account: add its r-address.** [_How to import an account in Read Only mode_](...in-read-only-mode.md) shows how.

The account comes back with the same r-address, balance, and history as before. You may want to give it its name again, since the name you chose lived only in Xaman on this phone. If the r-address is not the one you expected, the secret you entered belongs to a different account. Your original account is still on the XRP Ledger, and it comes back when you enter its own secret.

### Removing an account compared with uninstalling Xaman

Uninstalling Xaman removes every account at once, along with a few things kept only in the app. This table shows the difference:

|                                  | Remove an account  | Uninstall Xaman           |
| -------------------------------- | ------------------ | ------------------------- |
| Accounts removed from the app    | The one you choose | All of them               |
| The accounts on the XRP Ledger   | Unchanged          | Unchanged                 |
| Address Book                     | Kept               | Cleared                   |
| Xaman Support tickets in the app | Kept               | No longer reachable       |
| Passcode                         | Unchanged          | Chosen again on reinstall |
| What you add back                | Only that account  | Every account             |

### Frequently asked questions

**Will I lose my funds?**

No. Your funds are on the XRP Ledger, not in the app, so removing an account from Xaman does not move or touch them. The account, its balance, and its transaction history all stay where they are. You cannot see or use them from Xaman until you add the account back.

**Can I undo a removal?**

No, there is no undo and no trash bin. The way back is to add the account again, as the _Add a removed account back_ section shows. Xaman is a self-custody[^5] wallet, so only you hold your account secret, and we cannot recover it, freeze an account, or reverse a transaction. Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it.

**Does removing a Xaman card account affect the card?**

No. The account secret stays on the card's chip, and the account stays on the XRP Ledger. Import the card again whenever you want the account back in Xaman.

**I removed an account and now I cannot find its address. Is it gone?**

No. The address is gone from Xaman on this phone, but the account still exists on the XRP Ledger. Add the account back with its secret or its card, and the address appears again with everything in it. A **Read only** account is the one exception, since you need its r-address to add it, so keep a note of that address somewhere.

**Can I hide an account instead of removing it?**

Yes. The **Edit account** screen has a **Hidden** switch, above **Remove from Xaman**. Turning it on keeps the account in Xaman but leaves it out of the lists you pick accounts from, such as when you switch accounts. Turn it off on the same screen to bring the account back into view, with no account secret needed.

Still have questions about removing an account? Tell us what is going on, and we will help.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Changing or resetting your account password](../../security/resetting-the-account-signing-password.md)
* [How to Test or Verify your Account Secret](../../security/how-to-test-your-account-secret.md)
* [Importing your account (XRPL)](./)
* [Importing your Xaman card](../../xaman-cards/...a-xaman-tangem-card.md)
* [Changing or resetting your 6-digit passcode](../../security/how-to-reset-the-6-digit-passcode.md)
* [I've lost my account secret](../../security/ive-lost-my-account-secret.md)

[^1]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^2]: Your account's address on the XRP Ledger. It always starts with "r", and it is safe to share.

[^3]: The secret that controls your account, as Secret Numbers, a Family Seed, or a Mnemonic. Never share it with anyone.

[^4]: The six-digit code that unlocks Xaman and approves transactions on your phone. It is not your account secret.

[^5]: You alone hold the keys to your account. No company, including Xaman, can move, freeze, or recover your funds for you.
