---
description: Pay someone in their currency, using the XRP or tokens you already hold
---

# Path Finding

Path Finding lets you pay someone in a currency they hold, even when you do not hold it yourself. Say a friend wants to be paid in RLUSD, and all you have is XRP. Path Finding searches the XRP Ledger (XRPL) for a route that changes your XRP into RLUSD on the way, and shows you what the payment will cost before you sign anything. Your friend receives RLUSD, and you never need to hold it.

It works with XRP, the XRP Ledger's own coin, and with any token[^1] in your account that has a route to the currency you choose. You can also pay your own account, to change one currency you hold into another, although [Xaman Swap](https://xaman.app/detect/xapp:xaman.swapper) is built for that job, with a rate countdown and slippage settings. This article walks you through a payment screen by screen, and explains what to check before you slide to accept.

### Before you get started

To use Path Finding, you need:

* An activated XRP Ledger account with **Full access** in Xaman.
* Xaman version 2.2.5 or later.
* The XRP or tokens you want to pay with, in that account.
* A destination that can receive the currency you want to pay in. For a token, the destination needs a [trust line](#user-content-fn-2)[^2] for it.

### Open Path Finding

Tap **xApps** in the bottom navigation bar, then tap the search icon. Type Path Finding, and tap its card. You may also see it under **Popular** on the **Home** tab, although that list changes over time. The xApp opens with your account's r-address under **My account**. To pay from a different account, tap **Switch account**, and select it.

### Pay with Path Finding

The example in this section uses two of our test accounts, "Stargate" and "Atlantis". They are not real accounts. The example sends 5 RLUSD to the Atlantis account from the Stargate account, which holds XRP but no RLUSD. Your own payment follows the same four steps.

#### Step 1: Choose who receives the payment

Under **Destination:**, Path Finding starts with your own account, shown as **Me**. To pay someone else, tap the destination, and the **Destination** screen opens. Select one of your own accounts under **My accounts**, or type a name or an address in **Enter a name or an address**. You can also tap the scan button to scan an address from a QR code. Check the name and the full r-address before you go on. A payment on the XRP Ledger cannot be reversed, by Xaman or by anyone else, so the destination is the one detail you cannot fix afterwards.

<figure><img src="../../.gitbook/assets/path-finding-destination-v2@2x.png" alt="The Path Finding screen with Stargate as the paying account and Atlantis as the destination" width="375"><figcaption><p>Check the destination before you go on</p></figcaption></figure>

{% hint style="warning" %}
Path Finding has no field for a Destination Tag. A payment to an exchange without its tag may never reach your exchange account. Pay exchanges with **Send** on your Home screen instead, and add the tag there.
{% endhint %}

#### Step 2: Choose the currency they receive

Tap the currency button next to **Quantity**, which shows XRP to start. The **Select currency** list opens, with XRP first, then each currency the destination has a trust line for, with its issuer's name under it. Those are the only currencies the destination can receive. To find one quickly, type part of its name, or its issuer's, in **Filter tokens or issuers**. Tap the one the destination should get, such as RLUSD.

<figure><img src="../../.gitbook/assets/path-finding-select-currency-v2@2x.png" alt="The Select currency list in Path Finding, showing XRP and RLUSD from Ripple" width="375"><figcaption><p>Only currencies the destination can receive are listed</p></figcaption></figure>

If more than one issuer[^3] uses that currency name, the list shows how many under it, such as **2 issuers**. Tap it, and a list of those issuers opens, with **Please select an issuer** at the top. Pick the issuer the destination asked for, and if you are not sure, ask them before you pay.

The issuer matters, since any issuer can give a token any name. A token called RLUSD from an unknown issuer is not the RLUSD your friend expects. A token's issuer can also have powers XRP does not have, such as freezing its token or taking it back, depending on its settings. [Token vetting and the token warning](../../tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning.md) explains how to check an issuer.

#### Step 3: Enter the amount, and choose what you pay with

Under **Recipient will receive:**, enter the amount in the **Quantity** field. This is the amount the destination gets, in the currency you chose, not the amount you spend. Until you enter one, Path Finding shows **Set a value and currency above**. As you type, it searches the XRP Ledger for routes, and lists them under **Offers:**. Each offer shows one asset in your account you could pay with, such as XRP, and how much of it the payment would cost you.

<figure><img src="../../.gitbook/assets/path-finding-offers-v2@2x.png" alt="The Path Finding screen paying 5 RLUSD, with an offer to pay in XRP and its Pay now! button marked" width="375"><figcaption><p>Each offer shows what the payment costs you</p></figcaption></figure>

If more than one asset in your account can reach that currency, you see an offer for each. The offers follow the market, so the amounts can change a little while you look. When you have decided which asset to pay with, tap **Pay now!** next to it, and the **Review transaction** screen opens.

If no route can deliver the amount, you see **No Available Offers, reduce quantity or change currency** instead. See the _When Path Finding cannot make a payment_ section below for what to do.

#### Step 4: Check and sign the payment

On the **Review transaction** screen, check that **To** shows the account you chose, and check the amounts. See the _What the Review transaction screen shows_ section below for what each field means. When everything looks right, slide to accept, and enter your passcode or confirm with biometrics. Xaman shows **Verifying** while it sends your payment to the XRP Ledger, then **Submitted successfully**. Tap **Close**, and **Transaction details** opens.

<figure><img src="../../.gitbook/assets/path-finding-review@2x.png" alt="The Review transaction screen for a Payment from Stargate to Atlantis, showing the amount to receive, the Send Maximum amount, the issuer fee, and the flags" width="375"><figcaption><p>Check who receives the payment before you sign</p></figcaption></figure>

**Transaction details** is where you confirm the payment worked. Look for **Payment sent** with the **Success** label under it. The amount at the top is what actually left your account, which can be a little less than the Send Maximum amount, and **Description** shows the amount the payment was set to deliver. Tap the back arrow, and you are back in Path Finding, ready for another payment.

You can find the payment again later in **Events**, where it shows as **Payment sent** with the amount that left your account. **Events** does not mark it as a Path Finding payment, so it looks like any other payment you sent. The destination sees it as **Payment received**, with the currency they got.

### What the Review transaction screen shows

A Path Finding payment is an ordinary **Payment** from your account to the destination, and the top of the screen shows Path Finding with **Type** **Payment**. The difference is the route it takes: on the way, it changes from the asset you pay with to the currency the destination receives, through offers on the XRP Ledger's decentralized exchange (DEX). These are the fields to check:

* **To:** the name and r-address of the account receiving the payment.
* **Amount to receive:** what the destination receives, which is the amount you entered.
* **Send Maximum amount:** the most you will spend, in the asset you chose to pay with. It matches the offer you tapped, and **Available:** under it shows how much of that asset you can spend.
* **Issuer fee:** a fee some token issuers charge whenever their token moves. It is set by the issuer, not by Xaman.
* **Flags:** **tfPartialPayment** lets the payment go through even if prices move before it completes. The destination may then receive less than the amount you entered, and you never spend more than the Send Maximum amount.
* **Network & Service Fee:** the small XRP Ledger network fee, plus Xaman's service fee of 0.15 XRP. Tap the info icon next to it to see the two parts separately.

### What it costs

Every payment on the XRP Ledger pays a tiny network fee in XRP. In addition, Xaman charges a fixed service fee of 0.15 XRP for each Path Finding payment, since finding a route takes extra work. The fee applies even when you pay your own account. You see both fees together under **Network & Service Fee** on the **Review transaction** screen, before you slide to accept. [Understanding Xaman Service Fees](../../getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee.md) explains all of Xaman's fees.

### When Path Finding cannot make a payment

Path Finding tells you when it cannot help, and its message usually points to the fix. These are the situations you may meet:

* **No route for that amount: lower it, or choose another currency.** Path Finding shows **No Available Offers, reduce quantity or change currency** when there are not enough offers on the XRP Ledger to deliver that much, or when nothing in your account has a route to that currency.
* **Your account is not activated: activate it first.** Path Finding shows **Account is not active** when your own account has not received its first XRP, so it does not exist on the XRP Ledger yet. [Activating an account (XRPL)](../../getting-xrp-into-xaman/how-to-activate-a-new-xrpl-account/) explains how.
* **The destination is not activated: choose another destination.** An **Oops** message says the address "does not correspond to an account in the ledger". That account has never received its first XRP, so it cannot receive a payment yet.
* **Your account has 88 or more trust lines: use another account.** Path Finding shows **This account has 88 or more trustlines, please use a different account to use Path Finding.** Tap **Change Account**, and select an account with fewer trust lines.
* **Your version of Xaman is too old: update it.** Path Finding shows **Please update Xaman to at least version 2.2.5 to use this xApp**. Update Xaman from the App Store or Google Play.

If you see something else, or a payment did not do what you expected, we are glad to take a look.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### Frequently asked questions

**What is the difference between Path Finding and Xaman Swap?**

Both change one currency into another on the XRP Ledger. Xaman Swap always delivers to your own account, with a rate countdown, slippage settings, and a minimum you will receive. Path Finding can deliver to any account, which makes it the tool for paying someone in their own currency. The service fees differ too, as [Understanding Xaman Service Fees](../../getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee.md) explains.

**Why did the recipient get less than the amount I entered?**

Prices on the XRP Ledger move all the time, and the route Path Finding found can change between your quote and the moment the payment goes through. The **tfPartialPayment** flag lets the payment complete anyway, delivering as much as your Send Maximum amount can buy. You never spend more than that amount. If the exact amount matters, ask the recipient what arrived, and send the difference.

**Why is the currency I want missing from the list?**

The list shows only XRP and the tokens the destination has trust lines for, since those are the only currencies it can receive. If a currency is missing, the destination has no trust line for it yet. Ask them to add one, or pay them in a currency they already hold.

Crypto assets can change in value. This article explains how the feature works and is not financial advice.

### See also

* [Xaman Swap](xaman-swap.md)
* [Understanding Xaman Service Fees](../../getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee.md)
* [Trust lines on the XRP Ledger](../../tokens-trust-lines-and-nfts/trust-lines-on-the-xrp-ledger.md)
* [Token vetting and the token warning](../../tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning.md)
* [Destination tags](../../sending-receiving-and-cashing-out/destination-tags.md)
* [Sending XRP and tokens from Xaman](../../sending-receiving-and-cashing-out/sending-tokens-from-xaman.md)
* [Xaman xApps](./)
* [Xaman Support](xaman-support.md)

[^1]: A digital asset created on the XRP Ledger by an issuer. Unlike XRP, a token's value depends on whoever issued it.

[^2]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^3]: The account that creates a token. Anyone can be an issuer, and any issuer can give a token any name.
