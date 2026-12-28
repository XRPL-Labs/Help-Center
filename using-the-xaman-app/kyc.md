---
description: What KYC is, and why you might choose to verify your identity in Xaman
---

# How to verify your identity (KYC)

KYC stands for Know Your Customer: the checks a company runs to confirm who someone is. In Xaman, verifying your identity is optional. Xaman is a self-custody[^1] wallet, so you hold your own keys, and you can send, receive, and manage your assets without ever verifying who you are. Some people choose to verify anyway, and this article explains why, what you need, and how it works.

Banks, payment companies, and other regulated financial services must check who their customers are before they do business with them. These checks help keep fraud and crime out of the financial system. Many governments now apply the same rules to crypto, which is why most exchanges ask you to complete KYC when you sign up. Rules for self-custody wallets differ from country to country and are still changing, so you may meet identity checks more often in the future.

### Before you get started

You need these four things:

* A **Full access** account: its [account secret](#user-content-fn-2)[^2] is in Xaman, or the account is on your Xaman card.
* A valid government-issued ID document, such as a passport, driver's license, national ID card, or residence permit. Supported documents differ by country: see [Supported countries and documents (Veriff)](https://www.veriff.com/supported-countries).
* Enough RLUSD in the account you want to verify to pay the KYC fee of 15 RLUSD. The xApp shows the current fee before you sign. To hold RLUSD, the account needs an RLUSD [trust line](#user-content-fn-3)[^3], and [_How to create a RLUSD Trust Line_](../tokens-trust-lines-and-nfts/how-to-create-a-rlusd-trust-line.md) explains how.
* The phone where Xaman is installed, with a working camera for the photos.

### Why verify your identity

Verifying links your identity to an [XRP Ledger](#user-content-fn-4)[^4] account you own. People choose to do it for two reasons:

* **Trust from others.** A verified account shows that a real person is behind it, which many people value when they deal with someone financially. Some explorers[^5] show a badge on a verified account's page, so others can see it for themselves.
* **Access to services.** Some services and xApps[^6] only work with verified accounts, and they check an account's status with Xaman when you connect.

Xaman works with Veriff, a professional identity verification company, to check your document and your photo. Veriff sees your ID, never your keys. Verification works by signing a transaction from your account, and a signature proves the account is yours without revealing anything that controls it. That is also why the fee is paid from the account itself: the payment and the proof are the same transaction.

Your verified status stays on the account, even after the ID document you used expires. Verifying does not change how your account works, though. It is still a self-custody account, so Xaman cannot recover a lost account secret, freeze your account, or reverse a transaction.

### Which accounts you can verify

Verification works only for an account you can sign for, since your signature is what proves the account is yours.

* **A Full access account: yes.** Its account secret is in Xaman, so you can sign the KYC transaction from your phone.
* **An account on a Xaman card: yes.** A card account has **Full access**, so you sign the KYC transaction with your card, the same way you sign any other transaction.
* **A Read only account: no.** Anyone can add any XRP Ledger account to Xaman in **Read only** mode, so a Read only account does not prove that the account is yours. If the account is yours, [_How to convert a Read only account to Full access_](../your-accounts/importing-your-account/how-to-convert-a-read-only-account-to-full-access.md) explains how to change it.
* **A blackholed account: no.** No one can sign for a [blackholed account](#user-content-fn-7)[^7], so no one can prove they own it.

### Verify your identity

1. On the **Home** screen, select the account you want to verify.
2. Open the [Xaman KYC xApp](https://xaman.app/detect/xapp:xumm.kyc) on the phone where Xaman is installed.
3. Check that the account under **Your account** is the one you want to verify.
4. Tap **Continue: Verify account**.
5. Review the transaction. It pays the 15 RLUSD KYC fee and proves that the account is yours.
6. Sign[^8] the transaction.
7. Follow the steps in the xApp to verify your identity with Veriff. These usually include a photo of your ID document and one of yourself.

**\[Uncertain: how the reader knows verification worked, and how long it usually takes. Waiting on the KYC screenshots item in the to-do list.]**

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FV2qt7rxRNb3T1FbrljFU%2Fxaman-kyc-start.png?alt=media&#x26;token=bfd4a7e5-fabd-45c9-b5a9-44750d490cd6" alt="The Xaman KYC xApp, asking you to verify your account by signing a transaction and paying the 15 RLUSD KYC fee, with a Continue: Verify account button" width="297"><figcaption><p>Check the account under Your account before you continue</p></figcaption></figure>

{% hint style="danger" %}
Verification never needs your account secret. Anyone who asks for it during KYC can take control of your account and its funds. Share only your ID document and photos, and only inside the Xaman KYC xApp.
{% endhint %}

### Frequently asked questions

**Do I have to complete KYC to use Xaman?**

No. You can send, receive, and manage your assets in Xaman without verifying your identity. Verification matters only for the services and xApps that ask for a verified account.

**Will Xaman share my identity with anyone?**

Whether an account is verified is not private, since services, xApps, and some explorers can check it. Your personal details are a different matter, and we share them only as our [_Privacy Statement_](https://help.xaman.app/app/about-xaman/where-can-i-find-your-privacy-statement) sets out. That includes Veriff, which runs the identity check for us, and authorities when the law requires or allows it. We keep your KYC data for five years after your verification is complete.

**Can Xaman give me a written confirmation or certificate of my KYC?**

No. Xaman does not issue certificates or letters that confirm a completed KYC, so there is nothing to request from us. Your verification is tied to the account you verified, and the proof stays with that account rather than on paper. Services and xApps that need a verified account check its status with Xaman directly, and some explorers show it on the account's page. If someone asks you for proof, give them your account's r-address[^9] so they can check it themselves.

**Does Xaman issue an XLS-70 Credential for KYC-verified accounts?**

No, and there are no plans to. Credentials are an XRP Ledger feature, defined in a standard called XLS-70. They let one account record a claim about another account, such as a completed identity check. Xaman's KYC works differently: Xaman keeps your verified status, and services check it with us, so nothing about your identity is written to the XRP Ledger. Xaman does support Credentials themselves, so if another service issues you one, you can review and accept it in Xaman like any other transaction.

**I took part in Fractal ID's 11 XRP reward. Who can help me with it?**

Fractal ID ran that reward program with Ripple, and it ended on October 20, 2023. Xaman was never part of the program, so we have no records of who qualified or which rewards were paid. Fractal ID's own support team is the only one that can look into a missing reward, and you can reach them through Fractal ID's website. No one helping you ever needs your account secret, so never share it.

**Who can help if something goes wrong during verification?**

Our support team can, through the Xaman Support xApp. It is the only official way to contact Xaman support, and we do not offer support through social media. Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it.

Still have questions about verifying your account? Tell us what you need, and we will help.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Understanding self-custody](../getting-started-with-xaman/what-is-xaman/understanding-self-custody.md)
* [What do "Full" and "Read Only" mean in Xaman?](../getting-started-with-xaman/what-is-xaman/what-do-full-and-read-only-mean-in-xaman.md)
* [How to convert a Read only account to Full access](../your-accounts/importing-your-account/how-to-convert-a-read-only-account-to-full-access.md)
* [How to create a RLUSD Trust Line](https://help.xaman.app/app/tokens-trust-lines-and-nfts/how-to-create-a-rlusd-trust-line)
* [What is a blackholed account?](../xrp-ledger-basics/xrp-ledger-concepts/what-is-a-blackholed-account.md)





[^1]: You alone hold the keys to your account. No company, including Xaman, can move, freeze, or recover your funds for you.

[^2]: The secret that controls your account, as Secret Numbers, a Family Seed, or a Mnemonic. Never share it with anyone.

[^3]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^4]: A public network, run by independent computers around the world, that records who owns what. XRP is its native coin.

[^5]: A website that shows public XRP Ledger data, such as an account's balance, settings, and transaction history.

[^6]: A small app that runs inside Xaman, made by Xaman or by other developers.

[^7]: An account that has given up every way of signing, on purpose and for good. Many token issuers do this to fix their token's supply.

[^8]: Approving a transaction with your account's key. In Xaman, you slide to accept and confirm with your passcode or biometrics.

[^9]: Your account's address on the XRP Ledger. It always starts with "r", and it is safe to share.
