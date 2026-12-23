---
description: Why Xaman does not show your account secret again, and what to do instead
---

# Can I view or export my account secret?

Once your account secret is safely on paper, Xaman does not show it again, and it has no way to display or export it. Keeping the secret off the screen keeps it out of reach of anyone who gets hold of your phone, and of any harmful app on it. The one exception is a new account set up with fast onboarding, which shows its Secret Numbers until you back them up.

Your account secret is the key to your account on the [XRP Ledger (XRPL)](#user-content-fn-1)[^1]. This article explains the forms it comes in, why Xaman keeps it off the screen, and what to do if you need it. If you have lost yours, [_I've lost my account secret_](ive-lost-my-account-secret.md) walks you through your options.

### The forms of an account secret

An account secret comes in one of these forms, depending on how the account was created:

* **Secret Numbers.** Eight rows of six digits, labeled A to H, which you write down when you create an account in Xaman.
* **Family Seed.** A code that starts with the letter "s", in a format made for the XRP Ledger. Only wallets that support the XRP Ledger and the Family Seed format can use it, so check before you rely on one.
* **Mnemonic.** A list of 12, 16, or 24 words, sometimes called a recovery phrase. Many blockchains use word lists like this, but a wallet still has to support the XRP Ledger to open your account from them.
* **Xaman card.** The account secret is created inside the card's chip and never leaves it, so there are no numbers or words to write down. You sign by tapping the card to your phone, and a Backup card can sign for you if the card is ever lost.

### Why Xaman does not show your account secret

Showing an account secret on a screen puts it at risk. Anyone nearby can see it, and a harmful app on the phone can read it. Anyone who gets a copy can take everything in the account, and no one can reverse it. Xaman avoids that risk by not showing the secret again once you have written it down.

Xaman is a self-custody[^2] wallet, so only you ever hold the secret. Xaman keeps it encrypted on your phone, never sends it anywhere, and uses it only to sign the transactions you approve. XRPL Labs, the company behind Xaman, never has a copy. That also means we cannot recover a lost account secret, freeze your account, or reverse a transaction.

A Xaman card goes a step further. Its chip creates the account secret and signs with it, and the secret never leaves the chip. No one can ever see it, including you and Xaman, so there is nothing for anyone to copy.

### Fast onboarding: the one exception

If you chose fast onboarding when you created your first account, Xaman kept that account's Secret Numbers so you could write them down later. Until you do, the account's Home screen shows a red banner and a red **Back up** button. Tapping **Back up** shows the eight rows one at a time, then asks you to type each row again from your paper. Once every row matches, the banner goes away, and Xaman no longer shows the numbers anywhere.

If your account still shows the red banner, back it up now. Until you do, you cannot recover the account if your phone is lost, stolen, or damaged. Every screen of the backup is in [_Fast onboarding_](../getting-started-with-xaman/what-is-xaman/fast-onboarding.md).

### If you need your account secret

What to do depends on why you need it:

* **You want to check the secret you wrote down: test it.** Xaman can show you which account a secret belongs to without adding it, as [_How to Test or Verify your Account Secret_](how-to-test-your-account-secret.md) shows.
* **You lost it, but the account still has Full access: move to a new account.** Create a new account, write down its secret, and move your funds across while you can still sign. The other options are in _I've lost my account secret_.
* **You want to use the account in another wallet: use the secret on your paper.** Xaman cannot export it, but the secret you wrote down works in other wallets that support the XRP Ledger. Secret Numbers may need converting to a Family Seed first: open [_What happens to my account if Xaman shuts down?_](../getting-started-with-xaman/what-is-xaman/what-happens-to-my-account-if-xaman-shuts-down.md) and go to its _Moving your account to another wallet_ section.
* **You created the account in another app: ask that app.** Some wallets and platforms keep a copy or offer their own recovery. Xaman cannot recover a secret that another app created.
* **Your account came from the CasinoCoin swap: follow its own steps.** Those accounts were created in a different way, as [_How to recover a Casinocoin (CSC) account_](../your-accounts/importing-your-account/how-to-recover-a-casinocoin-csc-account.md) explains.

If you post online that you lost your account secret, expect messages from people offering to recover it for a fee. This is a [recovery scam](#user-content-fn-3)[^3]. No tool or person can work out an account secret from an r-address[^4], so anyone who promises it is after your money.

{% hint style="danger" %}
Anyone who offers to show, recover, or export your account secret is trying to take your funds. Paying them or following their steps only adds to what you lose. Never pay a recovery fee, and never share an account secret.
{% endhint %}

### Frequently asked questions

**Can Xaman support show me my account secret?**

No. Xaman never has a copy of your account secret, so our support team cannot see it or send it to you. Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it.

**Why do some other wallets let me see my account secret again?**

Each wallet makes its own choice. We decided that Xaman should not show it again, since a secret on the screen can be read by a harmful app or seen by someone nearby. The paper you wrote it on is the copy to keep safe.

**Can I see the account secret on my Xaman card?**

No. The secret is created inside the card's chip and never leaves it, so no app can show it, including Xaman. If a card is lost, your Backup card can still sign for your Primary account, as [_Xaman cards_](../xaman-cards/xaman-tangem-cards.md) explains.

**Can I take a screenshot of my Secret Numbers while Back up shows them?**

No. Xaman blocks screenshots by default, and a photo or screenshot can end up in a cloud backup or be read by a harmful app. Write the numbers on paper, and keep the paper somewhere only you can reach.

Not sure which of these fits your situation? Tell us what happened, and we will help you work out your next step.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [I've lost my account secret](ive-lost-my-account-secret.md)
* [How to Test or Verify your Account Secret](how-to-test-your-account-secret.md)
* [Fast onboarding](../getting-started-with-xaman/what-is-xaman/fast-onboarding.md)
* [What happens to my account if Xaman shuts down?](../getting-started-with-xaman/what-is-xaman/what-happens-to-my-account-if-xaman-shuts-down.md)
* [Self-custody 101: staying safe with Xaman](../getting-started-with-xaman/what-is-xaman/self-custody-101-staying-safe-with-xaman.md)
* [Xaman cards](../xaman-cards/xaman-tangem-cards.md)
* [How to recover a Casinocoin (CSC) account](../your-accounts/importing-your-account/how-to-recover-a-casinocoin-csc-account.md)
* [Recovery scams](../scams-and-staying-safe/recovery-scams.md)

[^1]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^2]: You alone hold the keys to your account. No company, including Xaman, can move, freeze, or recover your funds for you.

[^3]: A scam that targets people who have lost crypto, promising to get it back for a fee.

[^4]: Your account's address on the XRP Ledger. It always starts with "r", and it is safe to share.
