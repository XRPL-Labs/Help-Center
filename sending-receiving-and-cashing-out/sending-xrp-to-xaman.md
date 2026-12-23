---
description: How to move XRP from an exchange or another wallet into your Xaman account
---

# Sending XRP to your Xaman account

Moving XRP into Xaman works the same way from almost anywhere. You give the sender your account's r-address[^1], and they send the XRP to it. The sender might be an exchange[^2] where you bought XRP, another wallet of yours, or a friend. Every exchange's screens look a little different, but they all ask for the same few things, and this article shows you what to enter and what to leave empty.

Once the sender sends it, XRP on the XRP Ledger (XRPL) arrives within seconds. Exchanges can take longer to send it, since they decide when a withdrawal goes out. If your account is new, the first XRP you send it also activates[^3] it, and that first payment needs to be large enough.

### Before you get started

Check that you have both of these in place:

* Your account in Xaman. You only need its r-address, which is safe to share with anyone.
* For a new account, enough XRP to cover the reserve[^4], plus any withdrawal fee the exchange charges. As of November 30, 2026, the base reserve is 1 XRP. [_Activating your XRP Ledger account_](../getting-xrp-into-xaman/how-to-activate-a-new-xrpl-account/) explains how activation works.

### Copy your r-address

1. In Xaman, select your account on the **Home** screen.
2. Tap **Receive**. The **Account info** screen opens. If your account is not activated yet, tap **Show account QR**, which opens the same screen.
3. Under **Address (hold to copy):**, tap **Copy**.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FTD2hudDtPQn90xKjTjnD%2Freceive-account-info-copy%402x.png?alt=media&#x26;token=2670bc72-0448-4593-a1f1-5e17854b0729" alt="The Account info screen showing the Stargate account&#x27;s r-address, with Share and Copy buttons" width="375"><figcaption><p>Copy your r-address to paste it into the exchange</p></figcaption></figure>

If the sender's app can scan a QR code, you can show them the QR code on the same screen instead.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FTD2hudDtPQn90xKjTjnD%2Freceive-account-info-copy%402x.png?alt=media&#x26;token=2670bc72-0448-4593-a1f1-5e17854b0729" alt="The Account info screen showing the Stargate account&#x27;s r-address, with Share and Copy buttons" width="375"><figcaption><p>Copy your r-address to paste it into the exchange</p></figcaption></figure>

### Send the XRP from the exchange or wallet

Every exchange names its buttons a little differently, so look for the closest match to each step.

1. In the exchange or wallet, open the option to withdraw or send XRP.
2. Paste your r-address into the address field. Check that its first and last few characters match.
3. If it asks for a network, choose the XRP Ledger. Some exchanges call it XRP, XRPL, or Ripple.
4. Leave the [Destination Tag](#user-content-fn-5)[^5] field empty. If there is an option such as "No tag" or "Tag not required", select it.
5. Enter the amount. For a new account, send at least the reserve, plus the exchange's withdrawal fee.
6. Confirm the withdrawal, and complete any security checks the exchange asks for.

{% hint style="warning" %}
Some exchanges offer XRP on other networks too, such as BNB Smart Chain. Your Xaman account only receives XRP sent on the XRP Ledger. Choose the XRP Ledger as the network, whatever name the exchange gives it.
{% endhint %}

If you have never withdrawn to this account before, you can send a small amount first and check that it arrives. Xaman is a self-custody wallet, and once the XRP Ledger confirms a payment, no one can reverse it, including us. A minute spent checking the r-address is always worth it.

### Check that it arrived

Once the XRP is sent, it shows on your account's **Home** screen within seconds. The **Events** screen lists the payment too, with its sender and amount. If nothing arrives after a few minutes, check the withdrawal's status on the exchange, where you can usually find its [transaction ID](#user-content-fn-6)[^6].

### Sending from a specific exchange

For step-by-step guides to popular exchanges, such as Coinbase, Kraken, and Binance, see [_Sending from an exchange_](../getting-xrp-into-xaman/how-to-activate-a-new-xrpl-account/sending-from-an-exchange/).

### Frequently asked questions

**The exchange asks for a Destination Tag. What do I enter?**

Nothing. A Destination Tag tells an exchange which of its customers a payment is for, and your Xaman account belongs only to you, so it does not need one. Look for an option such as "No tag" or "Tag not required". If the exchange will not let you continue without a tag, ask its support team how to withdraw to a personal wallet.

**How long does it take?**

On the XRP Ledger, a payment completes in a few seconds. Exchanges often hold a withdrawal for checks before they send it, sometimes for hours. If the exchange shows the withdrawal as complete but nothing has arrived, contact its support team with the transaction ID.

**I sent XRP to my new account, but it is still not activated. Where is my XRP?**

A first payment smaller than the reserve fails, since the XRP Ledger cannot create the account without it. The XRP stays with the sender, so check your balance on the exchange, and contact its support team if it is not there. Then send at least the reserve, plus the exchange's fee.

**Can I send XRP to Xaman from another wallet?**

Yes. The steps are the same: copy your r-address in Xaman, paste it into the other wallet, and leave the Destination Tag empty. You can also send XRP between your own accounts in Xaman, with [_Sending XRP and tokens from Xaman_](sending-tokens-from-xaman.md).

**Is it safe to share my r-address?**

Yes. Your r-address only lets people send to your account and see its balance. Never share your account secret, which is what controls your account.

Still stuck on a withdrawal? Tell us which exchange or wallet you are sending from, and we will help.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Activating your XRP Ledger account](../getting-xrp-into-xaman/how-to-activate-a-new-xrpl-account/)
* [Sending from an exchange](../getting-xrp-into-xaman/how-to-activate-a-new-xrpl-account/sending-from-an-exchange/)
* [Destination tags](destination-tags.md)
* [Sending XRP and tokens from Xaman](sending-tokens-from-xaman.md)
* [Reserves on the XRP Ledger](../xrp-ledger-basics/xrp-ledger-concepts/about-reserves.md)
* [Deposit to exchange did not arrive](deposit-to-exchange-didnt-arrive.md)

[^1]: Your account's address on the XRP Ledger. It always starts with "r", and it is safe to share.

[^2]: A company that holds crypto for its customers, the way a bank holds money. You do not hold the keys to funds kept there.

[^3]: Sending an account its first XRP, enough to cover its reserve. Until then, the account does not exist on the XRP Ledger.

[^4]: XRP that every active XRP Ledger account must keep and cannot spend. The network sets the amount, and it can change.

[^5]: A number that tells an exchange which customer a payment is for. Copy it exactly from the exchange's deposit page.

[^6]: A transaction's unique ID, also called a transaction hash. It helps you find the transaction in an explorer, or show support which one you mean.
