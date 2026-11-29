---
description: How to swap one token for another, and what to check before you sign
hidden: true
---

# Xaman Swap

Xaman Swap lets you trade one token for another in a single step, such as XRP for RLUSD. It looks for the best rate across the XRP Ledger (XRPL), shows you what you can expect to receive, and sends the result straight back to your own account. You see every detail before you sign, and nothing happens until you slide to accept.

This article walks you through a swap screen by screen, and explains the numbers along the way: the rate, slippage, and the minimum you will receive. Those numbers are what protect you when prices move, so they are worth a minute of your attention.

### Before you get started

* An XRP Ledger account with **Full access** in Xaman.
* The token[^1] or XRP you want to sell, in that account.
* A [trust line](#user-content-fn-2)[^2] for the token you want to receive. If you do not have one yet, Xaman Swap offers to create it for you.

### Open Xaman Swap

The quickest way in is the **Swap** button on your Home screen. The first time you tap it, Xaman shows a short notice about how swaps work. Tap **I understand**, and Xaman asks you to choose your swap provider. Xaman Swap is listed under **Preferred (Best rates)**, and a few other XRP Ledger swap services are listed under **Ecosystem**. Select **Xaman Swap**, and tap **Save & Start**.

Xaman remembers your choice, so from then on **Swap** opens Xaman Swap straight away. If you ever want to change your provider, tap the settings icon in the top right corner of the Swap screen. You can also open Xaman Swap directly: tap **xApps** in the bottom navigation bar and find it under **Our suggestions**, or tap the Xaman button in the middle of the bottom navigation bar, where it sits under **Our suggestions** too.

### Swap a token

#### Step 1: Choose what to sell

Under **Selling**, tap the token, and select the one you want to sell. You can search for it by name. Then enter the amount to sell, or tap **MAX** to sell your whole balance.

#### Step 2: Choose what to receive

Under **Receiving**, tap the token. The **Receiving** list opens, with the tokens already in your account and their balances. To find a different token, type its name in **Search tokens...**. Check the issuer shown under each token name, and tap the one you want to receive.

<figure><img src="../../.gitbook/assets/xaman-swap-receiving-search@2x.png" alt="The Receiving list in Xaman Swap, showing search results for a token name with the issuer under each result" width="375"><figcaption><p>Check the issuer under each token name</p></figcaption></figure>

A red warning triangle in place of a token's logo means Xaman has flagged that token as suspicious or a scam. Never choose a token marked this way, whatever its name says.

#### Step 3: Create a trust line, if you need one

If you do not have a trust line for that token yet, Xaman Swap tells you, and shows the balance limit it will set for you. Tap **Create Trustline**, and the **Review transaction** screen opens for the trust line. If you already have one, skip to Step 4.

<figure><img src="../../.gitbook/assets/xaman-swap-create-trustline@2x.png" alt="The trust line prompt in Xaman Swap, with the Create Trustline button marked" width="375"><figcaption><p>Xaman Swap offers to create the trust line for you</p></figcaption></figure>

This screen shows **Token Updated (TrustLine)** as the type, since you are adding the token to your account, not swapping yet. Under **Issuer**, check that the name and address belong to the issuer you expect. **Balance limit** is the most of this token your account can hold, and Xaman Swap sets it for you. **Flags** shows **tfSetNoRipple**, a standard setting that keeps other people's payments from passing through your trust line.

<figure><img src="../../.gitbook/assets/xaman-swap-trustline-review@2x.png" alt="The Review transaction screen for a trust line, showing the issuer, the token, the balance limit, and the flags" width="375"><figcaption><p>Check the issuer of a new trust line</p></figcaption></figure>

When everything looks right, slide to accept, and confirm with your passcode or biometrics. Xaman Swap brings you back to the swap screen, with the prompt gone.

#### Step 4: Check the quote, and tap Swap

Check the amount under **Receiving**, and the **Rate**. The quote updates on its own while you look, as "How the rate and the quote work" explains. When you are happy with it, tap **Swap**, and the **Review transaction** screen opens.

<figure><img src="../../.gitbook/assets/xaman-swap-screen@2x.png" alt="The Xaman Swap screen selling XRP for RLUSD, with the Swap button marked" width="375"><figcaption><p>Check what you will receive and the rate first</p></figcaption></figure>

#### Step 5: Check and sign the swap

On the **Review transaction** screen, check **Amount to receive**, **Send Maximum amount**, and **Deliver Minimum amount**. "What the Review transaction screen shows" explains each one. When they look right, slide to accept, and confirm with your passcode or biometrics.

When **Swap Successful!** appears, check the amount under **You received**. From there, **Transaction Details** opens the swap in Xaman, **View on Explorer** opens it on a public XRP Ledger explorer, and **New Swap** starts another one. Your swap also shows in **Events**, with the two tokens as its title, such as XRP / RLUSD, and **Swapped tokens** underneath.

<figure><img src="../../.gitbook/assets/xaman-swap-successful@2x.png" alt="The Swap Successful screen, showing the amount received and the buttons for the next step" width="375"><figcaption><p>You received shows what arrived in your account</p></figcaption></figure>

### How the rate and the quote work

Prices on the XRP Ledger move all the time, so the rate you see is a quote, not a promise. Under the **Rate**, a countdown shows when the quote updates next. When it reaches zero, Xaman Swap checks the current rate again, and updates the amounts if the rate has changed.

Tap **Swap Details** to see how your swap is worked out:

<figure><img src="../../.gitbook/assets/xaman-swap-details@2x.png" alt="Swap Details, showing the exchange rate, price impact, slippage, minimum receive, and estimated outcome" width="375"><figcaption><p>Minimum receive is the least you will get</p></figcaption></figure>

* **Exchange Rate:** how much of one token you get for the other at the current quote.
* **Price impact:** how much your own swap moves the price. Small swaps barely move it, while a large one can push the rate against you.
* **Smart Slippage:** how far the rate is allowed to move before you sign and the swap completes.
* **Minimum receive:** the least you will receive. If the rate moves further than your slippage allows, the swap does not go through, so you never get less than this.
* **Estimated Outcome:** what you will most likely receive at the current rate.

### Choose your slippage

Slippage is the room you give the rate to move between your quote and the moment your swap completes. A little room helps your swap go through when prices are busy, and too much room lets it complete at a rate you would not have chosen.

To change it, tap the round settings icon just above **Selling**. It opens your swap options: **Theme** and **Slippage**. If you opened Xaman Swap with the **Swap** button on your Home screen, the top bar has a second settings icon, which changes your swap provider instead. Under **Slippage**, **Smart** lets Xaman Swap set it for you, based on how much is available to trade. **Manual** lets you pick **0.5%**, **1%**, **2.5%**, **5%**, **10%**, or **Custom**. For most swaps, **Smart** is the best choice.

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** The Xaman Swap options panel with Theme and Slippage, Smart selected, with no arrow
> * **Caption:** Smart slippage suits most swaps
> * **Alt text:** The Xaman Swap options, with Smart slippage selected and the Manual percentages below

{% hint style="warning" %}
A high slippage setting lets a swap complete at a much worse rate than the quote. You could receive far less than the estimate. Keep Smart slippage unless your swaps keep failing, and check Minimum receive before you sign.
{% endhint %}

### What the Review transaction screen shows

The **Review transaction** screen can look surprising at first: it shows a **Payment** from your account to your own account. That is how a swap works on the XRP Ledger. You pay yourself, and the payment converts from one token to the other on the way.

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** The Review transaction screen for a swap, cropped from the top down to Flags, with the Stargate demo name and address in Sign with and To, and no arrow
> * **Caption:** A swap is a Payment to your own account
> * **Alt text:** The Review transaction screen, showing a Payment from Stargate to Stargate with the amounts to send and receive

* **Amount to receive:** what the swap aims to deliver.
* **Send Maximum amount:** the most you will spend, which is the amount you entered.
* **Deliver Minimum amount:** the least you will receive, from your slippage setting.
* **Issuer fee:** a fee some token issuers[^3] charge whenever their token moves. It is set by the issuer, not by Xaman.
* **Flags:** **tfPartialPayment** lets the swap deliver anything between the minimum and the full amount, depending on the rate when it completes.
* **Network & Service Fee:** the small XRP Ledger network fee, plus Xaman's 0.8% service fee when the swap moves value. This is where you see exactly what the swap costs before you sign. Tap the info button next to it to see the two fees separately on the **Fees** sheet. There you can also choose a **Low**, **Medium**, or **High** network fee, and tap **Apply**.

### What a swap costs

Xaman charges a 0.8% service fee on token swaps, and only when the swap actually moves value. A swap that does nothing costs no service fee. Every swap also pays the small XRP Ledger network fee, and some tokens carry an issuer fee too. You can see the network fee and the service fee together under **Network & Service Fee** on the **Review transaction** screen, before you slide to accept. [Understanding Xaman Service Fees](https://help.xaman.app/app/getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee) explains the fees in full.

### Before you swap into a token

Any issuer can create a token and give it any name, so the name alone does not tell you who stands behind it. A token's issuer may also have powers XRP does not have: depending on its settings, an issuer can freeze its token or claw it back. Check who issued a token you do not know, every time, before you swap into it. [Token vetting and the token warning](https://help.xaman.app/app/tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning) \[VERIFY LINK] explains how.

If a swap does not work the way you expect, **Get help** at the bottom of Xaman Swap opens the Xaman Support xApp.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### Frequently asked questions

**Why does the rate change while I am looking at it?**

The rate comes from live XRP Ledger markets, which move all the time. Xaman Swap rechecks it each time the countdown reaches zero, and updates the amounts if the rate has changed. What you sign is always the latest quote.

**Why does the transaction say Payment to my own account?**

That is how a swap works on the XRP Ledger. Your account pays itself, and the payment converts from one token to the other on the way. Nothing leaves your account except the amount you chose to sell.

**Why did I receive a little less than the estimate?**

The rate moved slightly between your quote and the moment your swap completed. You will never receive less than the **Minimum receive** amount shown in **Swap Details**.

Crypto assets can change in value. This article explains how the feature works and is not financial advice.

### See also

* [Understanding Xaman Service Fees](https://help.xaman.app/app/getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee)
* [Trust Lines on the XRP Ledger](https://help.xaman.app/app/tokens-trust-lines-and-nfts/trust-lines-on-the-xrp-ledger) \[VERIFY LINK]
* [Token vetting and the token warning](https://help.xaman.app/app/tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning) \[VERIFY LINK]
* [Xaman xApps](https://help.xaman.app/app/xapps/xaman-xapps)
* [Xaman Support](https://help.xaman.app/app/xapps/xaman-xapps/xaman-support)



Xaman Swap lets you trade one token for another in a single step, such as XRP for RLUSD. It looks for the best rate across the XRP Ledger (XRPL), shows you what you can expect to receive, and sends the result straight back to your own account. You see every detail before you sign, and nothing happens until you slide to accept.

This article walks you through a swap screen by screen, and explains the numbers along the way: the rate, slippage, and the minimum you will receive. Those numbers are what protect you when prices move, so they are worth a minute of your attention.

### Before you get started

* An XRP Ledger account with **Full access** in Xaman.
* The token[^1] or XRP you want to sell, in that account.
* A [trust line](#user-content-fn-2)[^2] for the token you want to receive. If you do not have one yet, Xaman Swap offers to create it for you.

### Open Xaman Swap

The quickest way in is the **Swap** button on your Home screen. The first time you tap it, Xaman shows a short notice about how swaps work. Tap **I understand**, and Xaman asks you to choose your swap provider. Xaman Swap is listed under **Preferred (Best rates)**, and a few other XRP Ledger swap services are listed under **Ecosystem**. Select **Xaman Swap**, and tap **Save & Start**.

Xaman remembers your choice, so from then on **Swap** opens Xaman Swap straight away. If you ever want to change your provider, tap the settings icon in the top right corner of the Swap screen. You can also open Xaman Swap directly: tap **xApps** in the bottom navigation bar and find it under **Our suggestions**, or tap the Xaman button in the middle of the bottom navigation bar, where it sits under **Our suggestions** too.

### Swap a token

1. Under **Selling**, tap the token, and select the one you want to sell. You can search for it by name.
2. Enter the amount to sell, or tap **MAX** to sell your whole balance.
3. Under **Receiving**, tap the token. The **Receiving** list opens, with the tokens already in your account and their balances.
4. To find a different token, type its name in **Search tokens...**. Check the issuer shown under each token name, and tap the one you want to receive. A red warning triangle in place of a token's logo means Xaman has flagged that token as suspicious or a scam, so never choose it.

<figure><img src="../../.gitbook/assets/xaman-swap-receiving-search@2x.png" alt="The Receiving list in Xaman Swap, showing search results for a token name with the issuer under each result" width="375"><figcaption><p>Check the issuer under each token name</p></figcaption></figure>

5. If you do not have a trust line for that token yet, Xaman Swap tells you, and shows the balance limit it will set for you. Tap **Create Trustline**. The **Review transaction** screen opens for the trust line.

<figure><img src="../../.gitbook/assets/xaman-swap-create-trustline@2x.png" alt="The trust line prompt in Xaman Swap, with the Create Trustline button marked" width="375"><figcaption><p>Xaman Swap offers to create the trust line for you</p></figcaption></figure>

1.  Check the issuer and the token, slide to accept, and confirm with your passcode or biometrics.

    This screen shows **Token Updated (TrustLine)** as the type, since you are adding the token to your account, not swapping yet. Under **Issuer**, check that the name and address belong to the issuer you expect. **Balance limit** is the most of this token your account can hold, and Xaman Swap sets it for you. **Flags** shows **tfSetNoRipple**, a standard setting that keeps other people's payments from passing through your trust line.

    > **\[IMAGE PLACEHOLDER]**
    >
    > * **Description:** The Review transaction screen for the trust line, cropped from the top down to Flags, with the Stargate demo name and address in Sign with, and no arrow
    > * **Caption:** Check the issuer of a new trust line
    > * **Alt text:** The Review transaction screen for a trust line, showing the issuer, the token, the balance limit, and the flags
2. If you created a trust line, Xaman Swap brings you back to the swap screen, with the prompt gone. Check the amount under **Receiving**, and the **Rate**.
3.  Tap **Swap**. The **Review transaction** screen opens.

    > **\[IMAGE PLACEHOLDER]**
    >
    > * **Description:** The Xaman Swap screen selling 1 XRP for RLUSD, with the amount under Receiving and the Rate showing, and the standard red arrow pointing at **Swap**
    > * **Caption:** Check what you will receive and the rate first
    > * **Alt text:** The Xaman Swap screen selling XRP for RLUSD, with the Swap button marked
4. Check **Amount to receive**, **Send Maximum amount**, and **Deliver Minimum amount**.
5. Slide to accept, and confirm with your passcode or biometrics.
6. When **Swap Successful!** appears, check the amount under **You received**.

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** The Swap Successful! screen, full height, with no arrow
> * **Caption:** You received shows what arrived in your account
> * **Alt text:** The Swap Successful screen, showing the amount received and the buttons for the next step

From there, **Transaction Details** opens the swap in Xaman, **View on Explorer** opens it on a public XRP Ledger explorer, and **New Swap** starts another one. Your swap also shows in **Events**, with the two tokens as its title, such as XRP / RLUSD, and **Swapped tokens** underneath.

### How the rate and the quote work

Prices on the XRP Ledger move all the time, so the rate you see is a quote, not a promise. Under the **Rate**, a countdown shows when the quote updates next. When it reaches zero, Xaman Swap checks the current rate again, and updates the amounts if the rate has changed.

Tap **Swap Details** to see how your swap is worked out:

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** Xaman Swap with Swap Details opened, cropped from the Rate down to Estimated Outcome, with no arrow
> * **Caption:** Minimum receive is the least you will get
> * **Alt text:** Swap Details, showing the exchange rate, price impact, slippage, minimum receive, and estimated outcome

* **Exchange Rate:** how much of one token you get for the other at the current quote.
* **Price impact:** how much your own swap moves the price. Small swaps barely move it, while a large one can push the rate against you.
* **Smart Slippage:** how far the rate is allowed to move before you sign and the swap completes.
* **Minimum receive:** the least you will receive. If the rate moves further than your slippage allows, the swap does not go through, so you never get less than this.
* **Estimated Outcome:** what you will most likely receive at the current rate.

### Choose your slippage

Slippage is the room you give the rate to move between your quote and the moment your swap completes. A little room helps your swap go through when prices are busy, and too much room lets it complete at a rate you would not have chosen.

To change it, tap the round settings icon just above **Selling**. It opens your swap options: **Theme** and **Slippage**. If you opened Xaman Swap with the **Swap** button on your Home screen, the top bar has a second settings icon, which changes your swap provider instead. Under **Slippage**, **Smart** lets Xaman Swap set it for you, based on how much is available to trade. **Manual** lets you pick **0.5%**, **1%**, **2.5%**, **5%**, **10%**, or **Custom**. For most swaps, **Smart** is the best choice.

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** The Xaman Swap options panel with Theme and Slippage, Smart selected, with no arrow
> * **Caption:** Smart slippage suits most swaps
> * **Alt text:** The Xaman Swap options, with Smart slippage selected and the Manual percentages below

{% hint style="warning" %}
A high slippage setting lets a swap complete at a much worse rate than the quote. You could receive far less than the estimate. Keep Smart slippage unless your swaps keep failing, and check Minimum receive before you sign.
{% endhint %}

### What the Review transaction screen shows

The **Review transaction** screen can look surprising at first: it shows a **Payment** from your account to your own account. That is how a swap works on the XRP Ledger. You pay yourself, and the payment converts from one token to the other on the way.

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** The Review transaction screen for a swap, cropped from the top down to Flags, with the Stargate demo name and address in Sign with and To, and no arrow
> * **Caption:** A swap is a Payment to your own account
> * **Alt text:** The Review transaction screen, showing a Payment from Stargate to Stargate with the amounts to send and receive

* **Amount to receive:** what the swap aims to deliver.
* **Send Maximum amount:** the most you will spend, which is the amount you entered.
* **Deliver Minimum amount:** the least you will receive, from your slippage setting.
* **Issuer fee:** a fee some token issuers[^3] charge whenever their token moves. It is set by the issuer, not by Xaman.
* **Flags:** **tfPartialPayment** lets the swap deliver anything between the minimum and the full amount, depending on the rate when it completes.
* **Network & Service Fee:** the small XRP Ledger network fee, plus Xaman's 0.8% service fee when the swap moves value. This is where you see exactly what the swap costs before you sign. Tap the info button next to it to see the two fees separately on the **Fees** sheet. There you can also choose a **Low**, **Medium**, or **High** network fee, and tap **Apply**.

### What a swap costs

Xaman charges a 0.8% service fee on token swaps, and only when the swap actually moves value. A swap that does nothing costs no service fee. Every swap also pays the small XRP Ledger network fee, and some tokens carry an issuer fee too. You can see the network fee and the service fee together under **Network & Service Fee** on the **Review transaction** screen, before you slide to accept. [Understanding Xaman Service Fees](https://help.xaman.app/app/getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee) explains the fees in full.

### Before you swap into a token

Any issuer can create a token and give it any name, so the name alone does not tell you who stands behind it. A token's issuer may also have powers XRP does not have: depending on its settings, an issuer can freeze its token or claw it back. Check who issued a token you do not know, every time, before you swap into it. [Token vetting and the token warning](https://help.xaman.app/app/tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning) \[VERIFY LINK] explains how.

If a swap does not work the way you expect, **Get help** at the bottom of Xaman Swap opens the Xaman Support xApp.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### Frequently asked questions

**Why does the rate change while I am looking at it?**

The rate comes from live XRP Ledger markets, which move all the time. Xaman Swap rechecks it each time the countdown reaches zero, and updates the amounts if the rate has changed. What you sign is always the latest quote.

**Why does the transaction say Payment to my own account?**

That is how a swap works on the XRP Ledger. Your account pays itself, and the payment converts from one token to the other on the way. Nothing leaves your account except the amount you chose to sell.

**Why did I receive a little less than the estimate?**

The rate moved slightly between your quote and the moment your swap completed. You will never receive less than the **Minimum receive** amount shown in **Swap Details**.

Crypto assets can change in value. This article explains how the feature works and is not financial advice.

### See also

* [Understanding Xaman Service Fees](https://help.xaman.app/app/getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee)
* [Trust Lines on the XRP Ledger](https://help.xaman.app/app/tokens-trust-lines-and-nfts/trust-lines-on-the-xrp-ledger) \[VERIFY LINK]
* [Token vetting and the token warning](https://help.xaman.app/app/tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning) \[VERIFY LINK]
* [Xaman xApps](https://help.xaman.app/app/xapps/xaman-xapps)
* [Xaman Support](https://help.xaman.app/app/xapps/xaman-xapps/xaman-support)





Xaman Swap lets you trade one token for another in a single step, such as XRP for RLUSD. It looks for the best rate across the XRP Ledger (XRPL), shows you what you can expect to receive, and sends the result straight back to your own account. You see every detail before you sign, and nothing happens until you slide to accept.

This article walks you through a swap screen by screen, and explains the numbers along the way: the rate, slippage, and the minimum you will receive. Those numbers are what protect you when prices move, so they are worth a minute of your attention.

### Before you get started

* An XRP Ledger account with **Full access** in Xaman.
* The token[^1] or XRP you want to sell, in that account.
* A [trust line](#user-content-fn-2)[^2] for the token you want to receive. If you do not have one yet, Xaman Swap offers to create it for you.

### Open Xaman Swap

The quickest way in is the **Swap** button on your Home screen. The first time you tap it, Xaman shows a short notice about how swaps work. Tap **I understand**, and Xaman asks you to choose your swap provider. Xaman Swap is listed under **Preferred (Best rates)**, and a few other XRP Ledger swap services are listed under **Ecosystem**. Select **Xaman Swap**, and tap **Save & Start**.

Xaman remembers your choice, so from then on **Swap** opens Xaman Swap straight away. If you ever want to change your provider, tap the settings icon in the top right corner of the Swap screen. You can also open Xaman Swap directly: tap **xApps** in the bottom navigation bar and find it under **Our suggestions**, or tap the Xaman button in the middle of the bottom navigation bar, where it sits under **Our suggestions** too.

### Swap a token

1. Under **Selling**, tap the token, and select the one you want to sell. You can search for it by name.
2. Enter the amount to sell, or tap **MAX** to sell your whole balance.
3. Under **Receiving**, tap the token. The **Receiving** list opens, with the tokens already in your account and their balances.
4.  To find a different token, type its name in **Search tokens...**. Check the issuer shown under each token name, and tap the one you want to receive.

    > **\[IMAGE PLACEHOLDER]**
    >
    > * **Description:** The Receiving list after a search, cropped to the search box and the first three results, with the standard red arrow pointing at the token to tap
    > * **Caption:** Check the issuer under each token name
    > * **Alt text:** The Receiving list in Xaman Swap, showing search results for a token name with the issuer under each result
5.  If you do not have a trust line for that token yet, Xaman Swap tells you, and shows the balance limit it will set for you. Tap **Create Trustline**. The **Review transaction** screen opens for the trust line.

    > **\[IMAGE PLACEHOLDER]**
    >
    > * **Description:** The trust line prompt in Xaman Swap, cropped to the Receiving card and the prompt, with the standard red arrow pointing at **Create Trustline**
    > * **Caption:** Xaman Swap offers to create the trust line for you
    > * **Alt text:** The trust line prompt in Xaman Swap, with the Create Trustline button marked
6.  Check the issuer and the token, slide to accept, and confirm with your passcode or biometrics.

    This screen shows **Token Updated (TrustLine)** as the type, since you are adding the token to your account, not swapping yet. Under **Issuer**, check that the name and address belong to the issuer you expect. **Balance limit** is the most of this token your account can hold, and Xaman Swap sets it for you. **Flags** shows **tfSetNoRipple**, a standard setting that keeps other people's payments from passing through your trust line.

    > **\[IMAGE PLACEHOLDER]**
    >
    > * **Description:** The Review transaction screen for the trust line, cropped from the top down to Flags, with the Stargate demo name and address in Sign with, and no arrow
    > * **Caption:** Check the issuer of a new trust line
    > * **Alt text:** The Review transaction screen for a trust line, showing the issuer, the token, the balance limit, and the flags
7. Check the amount under **Receiving**, and the **Rate**.
8.  Tap **Swap**. The **Review transaction** screen opens.

    > **\[IMAGE PLACEHOLDER]**
    >
    > * **Description:** The Xaman Swap screen selling 1 XRP for RLUSD, with the amount under Receiving and the Rate showing, and the standard red arrow pointing at **Swap**
    > * **Caption:** Check what you will receive and the rate first
    > * **Alt text:** The Xaman Swap screen selling XRP for RLUSD, with the Swap button marked
9. Check **Amount to receive**, **Send Maximum amount**, and **Deliver Minimum amount**.
10. Slide to accept, and confirm with your passcode or biometrics.
11. When **Swap Successful!** appears, check the amount under **You received**.

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** The Swap Successful! screen, full height, with no arrow
> * **Caption:** You received shows what arrived in your account
> * **Alt text:** The Swap Successful screen, showing the amount received and the buttons for the next step

From there, **Transaction Details** opens the swap in Xaman, **View on Explorer** opens it on a public XRP Ledger explorer, and **New Swap** starts another one. Your swap also shows in **Events** as "Swapped tokens".

### How the rate and the quote work

Prices on the XRP Ledger move all the time, so the rate you see is a quote, not a promise. Under the **Rate**, a countdown shows when the quote updates next. When it reaches zero, Xaman Swap checks the current rate again, and updates the amounts if the rate has changed.

Tap **Swap Details** to see how your swap is worked out:

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** Xaman Swap with Swap Details opened, cropped from the Rate down to Estimated Outcome, with no arrow
> * **Caption:** Minimum receive is the least you will get
> * **Alt text:** Swap Details, showing the exchange rate, price impact, slippage, minimum receive, and estimated outcome

* **Exchange Rate:** how much of one token you get for the other at the current quote.
* **Price impact:** how much your own swap moves the price. Small swaps barely move it, while a large one can push the rate against you.
* **Smart Slippage:** how far the rate is allowed to move before you sign and the swap completes.
* **Minimum receive:** the least you will receive. If the rate moves further than your slippage allows, the swap does not go through, so you never get less than this.
* **Estimated Outcome:** what you will most likely receive at the current rate.

### Choose your slippage

Slippage is the room you give the rate to move between your quote and the moment your swap completes. A little room helps your swap go through when prices are busy, and too much room lets it complete at a rate you would not have chosen.

To change it, tap the round settings icon just above **Selling**. It opens your swap options: **Theme** and **Slippage**. If you opened Xaman Swap with the **Swap** button on your Home screen, the top bar has a second settings icon, which changes your swap provider instead. Under **Slippage**, **Smart** lets Xaman Swap set it for you, based on how much is available to trade. **Manual** lets you pick **0.5%**, **1%**, **2.5%**, **5%**, **10%**, or **Custom**. For most swaps, **Smart** is the best choice.

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** The Xaman Swap options panel with Theme and Slippage, Smart selected, with no arrow
> * **Caption:** Smart slippage suits most swaps
> * **Alt text:** The Xaman Swap options, with Smart slippage selected and the Manual percentages below

{% hint style="warning" %}
A high slippage setting lets a swap complete at a much worse rate than the quote. You could receive far less than the estimate. Keep Smart slippage unless your swaps keep failing, and check Minimum receive before you sign.
{% endhint %}

### What the Review transaction screen shows

The **Review transaction** screen can look surprising at first: it shows a **Payment** from your account to your own account. That is how a swap works on the XRP Ledger. You pay yourself, and the payment converts from one token to the other on the way.

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** The Review transaction screen for a swap, cropped from the top down to Flags, with the Stargate demo name and address in Sign with and To, and no arrow
> * **Caption:** A swap is a Payment to your own account
> * **Alt text:** The Review transaction screen, showing a Payment from Stargate to Stargate with the amounts to send and receive

* **Amount to receive:** what the swap aims to deliver.
* **Send Maximum amount:** the most you will spend, which is the amount you entered.
* **Deliver Minimum amount:** the least you will receive, from your slippage setting.
* **Issuer fee:** a fee some token issuers[^3] charge whenever their token moves. It is set by the issuer, not by Xaman.
* **Flags:** **tfPartialPayment** lets the swap deliver anything between the minimum and the full amount, depending on the rate when it completes.
* **Network & Service Fee:** the small XRP Ledger network fee, plus Xaman's 0.8% service fee when the swap moves value. This is where you see exactly what the swap costs before you sign. Tap the info button next to it to see the two fees separately on the **Fees** sheet. There you can also choose a **Low**, **Medium**, or **High** network fee, and tap **Apply**.

### What a swap costs

Xaman charges a 0.8% service fee on token swaps, and only when the swap actually moves value. A swap that does nothing costs no service fee. Every swap also pays the small XRP Ledger network fee, and some tokens carry an issuer fee too. You can see the network fee and the service fee together under **Network & Service Fee** on the **Review transaction** screen, before you slide to accept. [Understanding Xaman Service Fees](https://help.xaman.app/app/getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee) explains the fees in full.

### Before you swap into a token

Any issuer can create a token and give it any name, so the name alone does not tell you who stands behind it. A token's issuer may also have powers XRP does not have: depending on its settings, an issuer can freeze its token or claw it back. Check who issued a token you do not know, every time, before you swap into it. [Token vetting and the token warning](https://help.xaman.app/app/tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning) \[VERIFY LINK] explains how.

If a swap does not work the way you expect, **Get help** at the bottom of Xaman Swap opens the Xaman Support xApp.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### Frequently asked questions

**Why does the rate change while I am looking at it?**

The rate comes from live XRP Ledger markets, which move all the time. Xaman Swap rechecks it each time the countdown reaches zero, and updates the amounts if the rate has changed. What you sign is always the latest quote.

**Why does the transaction say Payment to my own account?**

That is how a swap works on the XRP Ledger. Your account pays itself, and the payment converts from one token to the other on the way. Nothing leaves your account except the amount you chose to sell.

**Why did I receive a little less than the estimate?**

The rate moved slightly between your quote and the moment your swap completed. You will never receive less than the **Minimum receive** amount shown in **Swap Details**.

Crypto assets can change in value. This article explains how the feature works and is not financial advice.

### See also

* [Understanding Xaman Service Fees](https://help.xaman.app/app/getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee)
* [Trust Lines on the XRP Ledger](https://help.xaman.app/app/tokens-trust-lines-and-nfts/trust-lines-on-the-xrp-ledger) \[VERIFY LINK]
* [Token vetting and the token warning](https://help.xaman.app/app/tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning) \[VERIFY LINK]
* [Xaman xApps](https://help.xaman.app/app/xapps/xaman-xapps)
* [Xaman Support](https://help.xaman.app/app/xapps/xaman-xapps/xaman-support)





Xaman Swap lets you trade one token for another in a single step, such as XRP for RLUSD. It looks for the best rate across the XRP Ledger (XRPL), shows you what you can expect to receive, and sends the result straight back to your own account. You see every detail before you sign, and nothing happens until you slide to accept.

This article walks you through a swap screen by screen, and explains the numbers along the way: the rate, slippage, and the minimum you will receive. Those numbers are what protect you when prices move, so they are worth a minute of your attention.

### Before you get started

* An XRP Ledger account with **Full access** in Xaman.
* The token[^1] or XRP you want to sell, in that account.
* A [trust line](#user-content-fn-2)[^2] for the token you want to receive. If you do not have one yet, Xaman Swap offers to create it for you.

### Open Xaman Swap

The quickest way in is the **Swap** button on your Home screen. The first time you tap it, Xaman shows a short notice about how swaps work. Tap **I understand**, and Xaman asks you to choose your swap provider. Xaman Swap is listed under **Preferred (Best rates)**, and a few other XRP Ledger swap services are listed under **Ecosystem**. Select **Xaman Swap**, and tap **Save & Start**.

Xaman remembers your choice, so from then on **Swap** opens Xaman Swap straight away. If you ever want to change your provider, tap the settings icon in the top right corner of the Swap screen. You can also open Xaman Swap directly: tap **xApps** in the bottom navigation bar and find it under **Our suggestions**, or tap the Xaman button in the middle of the bottom navigation bar, where it sits under **Our suggestions** too.

### Swap a token

1. Under **Selling**, tap the token, and select the one you want to sell. You can search for it by name.
2. Enter the amount to sell, or tap **MAX** to sell your whole balance.
3. Under **Receiving**, tap the token, and select the one you want to receive.
4.  If Xaman Swap says you need a trust line, tap **Create Trustline**, and sign it.

    > **\[IMAGE PLACEHOLDER]**
    >
    > * **Description:** The trust line prompt in Xaman Swap, cropped to the Receiving card and the prompt, with the standard red arrow pointing at **Create Trustline**
    > * **Caption:** Xaman Swap offers to create the trust line for you
    > * **Alt text:** The trust line prompt in Xaman Swap, with the Create Trustline button marked
5. Check the amount under **Receiving**, and the **Rate**.
6. Tap **Swap**. The **Review transaction** screen opens.

<figure><img src="../../.gitbook/assets/xaman-swap-screen-2x.png" alt="The Xaman Swap screen selling XRP for RLUSD, with the Swap button marked" width="375"><figcaption><p>Check what you will receive and the rate first</p></figcaption></figure>

1. Check **Amount to receive**, **Send Maximum amount**, and **Deliver Minimum amount**.
2. Slide to accept, and confirm with your passcode or biometrics.
3.  When **Swap Successful!** appears, check the amount under **You received**.

    > **\[IMAGE PLACEHOLDER]**
    >
    > * **Description:** The Swap Successful! screen, full height, with no arrow
    > * **Caption:** You received shows what arrived in your account
    > * **Alt text:** The Swap Successful screen, showing the amount received and the buttons for the next step

From there, **Transaction Details** opens the swap in Xaman, **View on Explorer** opens it on a public XRP Ledger explorer, and **New Swap** starts another one. Your swap also shows in **Events** as "Swapped tokens".

### How the rate and the quote work

Prices on the XRP Ledger move all the time, so the rate you see is a quote, not a promise. Under the **Rate**, a countdown shows when the quote updates next. When it reaches zero, Xaman Swap checks the current rate again, and updates the amounts if the rate has changed.

Tap **Swap Details** to see how your swap is worked out:

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** Xaman Swap with Swap Details opened, cropped from the Rate down to Estimated Outcome, with no arrow
> * **Caption:** Minimum receive is the least you will get
> * **Alt text:** Swap Details, showing the exchange rate, price impact, slippage, minimum receive, and estimated outcome

* **Exchange Rate:** how much of one token you get for the other at the current quote.
* **Price impact:** how much your own swap moves the price. Small swaps barely move it, while a large one can push the rate against you.
* **Smart Slippage:** how far the rate is allowed to move before you sign and the swap completes.
* **Minimum receive:** the least you will receive. If the rate moves further than your slippage allows, the swap does not go through, so you never get less than this.
* **Estimated Outcome:** what you will most likely receive at the current rate.

### Choose your slippage

Slippage is the room you give the rate to move between your quote and the moment your swap completes. A little room helps your swap go through when prices are busy, and too much room lets it complete at a rate you would not have chosen.

To change it, tap the round settings icon just above **Selling**. It opens your swap options: **Theme** and **Slippage**. If you opened Xaman Swap with the **Swap** button on your Home screen, the top bar has a second settings icon, which changes your swap provider instead. Under **Slippage**, **Smart** lets Xaman Swap set it for you, based on how much is available to trade. **Manual** lets you pick **0.5%**, **1%**, **2.5%**, **5%**, **10%**, or **Custom**. For most swaps, **Smart** is the best choice.

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** The Xaman Swap options panel with Theme and Slippage, Smart selected, with no arrow
> * **Caption:** Smart slippage suits most swaps
> * **Alt text:** The Xaman Swap options, with Smart slippage selected and the Manual percentages below

{% hint style="warning" %}
A high slippage setting lets a swap complete at a much worse rate than the quote. You could receive far less than the estimate. Keep Smart slippage unless your swaps keep failing, and check Minimum receive before you sign.
{% endhint %}

### What the Review transaction screen shows

The **Review transaction** screen can look surprising at first: it shows a **Payment** from your account to your own account. That is how a swap works on the XRP Ledger. You pay yourself, and the payment converts from one token to the other on the way.

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** The Review transaction screen for a swap, cropped from the top down to Flags, with the Stargate demo name and address in Sign with and To, and no arrow
> * **Caption:** A swap is a Payment to your own account
> * **Alt text:** The Review transaction screen, showing a Payment from Stargate to Stargate with the amounts to send and receive

* **Amount to receive:** what the swap aims to deliver.
* **Send Maximum amount:** the most you will spend, which is the amount you entered.
* **Deliver Minimum amount:** the least you will receive, from your slippage setting.
* **Issuer fee:** a fee some token issuers[^3] charge whenever their token moves. It is set by the issuer, not by Xaman.
* **Flags:** **tfPartialPayment** lets the swap deliver anything between the minimum and the full amount, depending on the rate when it completes.
* **Network & Service Fee:** the small XRP Ledger network fee, plus Xaman's 0.8% service fee when the swap moves value. This is where you see exactly what the swap costs before you sign. Tap the info button next to it to see the two fees separately on the **Fees** sheet. There you can also choose a **Low**, **Medium**, or **High** network fee, and tap **Apply**.

### What a swap costs

Xaman charges a 0.8% service fee on token swaps, and only when the swap actually moves value. A swap that does nothing costs no service fee. Every swap also pays the small XRP Ledger network fee, and some tokens carry an issuer fee too. You can see the network fee and the service fee together under **Network & Service Fee** on the **Review transaction** screen, before you slide to accept. [Understanding Xaman Service Fees](https://help.xaman.app/app/getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee) explains the fees in full.

### Before you swap into a token

Any issuer can create a token and give it any name, so the name alone does not tell you who stands behind it. A token's issuer may also have powers XRP does not have: depending on its settings, an issuer can freeze its token or claw it back. Check who issued a token you do not know, every time, before you swap into it. [Token vetting and the token warning](https://help.xaman.app/app/tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning) \[VERIFY LINK] explains how.

If a swap does not work the way you expect, **Get help** at the bottom of Xaman Swap opens the Xaman Support xApp.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### Frequently asked questions

**Why does the rate change while I am looking at it?**

The rate comes from live XRP Ledger markets, which move all the time. Xaman Swap rechecks it each time the countdown reaches zero, and updates the amounts if the rate has changed. What you sign is always the latest quote.

**Why does the transaction say Payment to my own account?**

That is how a swap works on the XRP Ledger. Your account pays itself, and the payment converts from one token to the other on the way. Nothing leaves your account except the amount you chose to sell.

**Why did I receive a little less than the estimate?**

The rate moved slightly between your quote and the moment your swap completed. You will never receive less than the **Minimum receive** amount shown in **Swap Details**.

Crypto assets can change in value. This article explains how the feature works and is not financial advice.

### See also

* [Understanding Xaman Service Fees](https://help.xaman.app/app/getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee)
* [Trust Lines on the XRP Ledger](https://help.xaman.app/app/tokens-trust-lines-and-nfts/trust-lines-on-the-xrp-ledger) \[VERIFY LINK]
* [Token vetting and the token warning](https://help.xaman.app/app/tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning) \[VERIFY LINK]
* [Xaman xApps](https://help.xaman.app/app/xapps/xaman-xapps)
* [Xaman Support](https://help.xaman.app/app/xapps/xaman-xapps/xaman-support)



Xaman Swap lets you trade one token for another in a single step, such as XRP for RLUSD. It looks for the best rate across the XRP Ledger (XRPL), shows you what you can expect to receive, and sends the result straight back to your own account. You see every detail before you sign, and nothing happens until you slide to accept.

This article walks you through a swap screen by screen, and explains the numbers along the way: the rate, slippage, and the minimum you will receive. Those numbers are what protect you when prices move, so they are worth a minute of your attention.

### Before you get started

* An XRP Ledger account with **Full access** in Xaman.
* The token[^1] or XRP you want to sell, in that account.
* A [trust line](#user-content-fn-2)[^2] for the token you want to receive. If you do not have one yet, Xaman Swap offers to create it for you.

### Open Xaman Swap

The quickest way in is the **Swap** button on your Home screen. The first time you tap it, Xaman asks you to choose your swap provider. Xaman Swap is listed under **Preferred (Best rates)**, and a few other XRP Ledger swap services are listed under **Ecosystem**. Select **Xaman Swap**, and tap **Save & Start**.

Xaman remembers your choice, so from then on **Swap** opens Xaman Swap straight away. If you ever want to change your provider, tap the settings icon in the top right corner of the Swap screen. You can also open Xaman Swap directly: tap **xApps** in the bottom navigation bar and find it under **Our suggestions**, or tap the Xaman button in the middle of the bottom navigation bar, where it sits under **Our suggestions** too.

### Swap a token

1. Under **Selling**, tap the token, and select the one you want to sell. You can search for it by name.
2. Enter the amount to sell, or tap **MAX** to sell your whole balance.
3. Under **Receiving**, tap the token, and select the one you want to receive.
4. If Xaman Swap says you need a trust line, tap **Create Trustline**, and sign it.
5. Check the amount under **Receiving**, and the **Rate**.
6. Tap **Swap**. The **Review transaction** screen opens.
7. Check **Amount to receive**, **Send Maximum amount**, and **Deliver Minimum amount**.
8. Slide to accept, and confirm with your passcode or biometrics.
9. When **Swap Successful!** appears, check the amount under **You received**.

From there, **Transaction Details** opens the swap in Xaman, **View on Explorer** opens it on a public XRP Ledger explorer, and **New Swap** starts another one. Your swap also shows in **Events** as "Swapped tokens".

### How the rate and the quote work

Prices on the XRP Ledger move all the time, so the rate you see is a quote, not a promise. Under the **Rate**, a countdown shows when the quote updates next. When it reaches zero, Xaman Swap checks the current rate again, and updates the amounts if the rate has changed.

Tap **Swap Details** to see how your swap is worked out:

* **Exchange Rate:** how much of one token you get for the other at the current quote.
* **Price impact:** how much your own swap moves the price. Small swaps barely move it, while a large one can push the rate against you.
* **Smart Slippage:** how far the rate is allowed to move before you sign and the swap completes.
* **Minimum receive:** the least you will receive. If the rate moves further than your slippage allows, the swap does not go through, so you never get less than this.
* **Estimated Outcome:** what you will most likely receive at the current rate.

### Choose your slippage

Slippage is the room you give the rate to move between your quote and the moment your swap completes. A little room helps your swap go through when prices are busy, and too much room lets it complete at a rate you would not have chosen.

To change it, tap the round settings icon just above **Selling**. The settings icon in the top bar is a different one, which changes your swap provider. Under **Slippage**, **Smart** lets Xaman Swap set it for you, based on how much is available to trade. **Manual** lets you pick **0.5%**, **1%**, **2.5%**, **5%**, **10%**, or **Custom**. For most swaps, **Smart** is the best choice.

{% hint style="warning" %}
A high slippage setting lets a swap complete at a much worse rate than the quote. You could receive far less than the estimate. Keep Smart slippage unless your swaps keep failing, and check Minimum receive before you sign.
{% endhint %}

### What the Review transaction screen shows

The **Review transaction** screen can look surprising at first: it shows a **Payment** from your account to your own account. That is how a swap works on the XRP Ledger. You pay yourself, and the payment converts from one token to the other on the way.

* **Amount to receive:** what the swap aims to deliver.
* **Send Maximum amount:** the most you will spend, which is the amount you entered.
* **Deliver Minimum amount:** the least you will receive, from your slippage setting.
* **Issuer fee:** a fee some token issuers[^3] charge whenever their token moves. It is set by the issuer, not by Xaman.
* **Flags:** **tfPartialPayment** lets the swap deliver anything between the minimum and the full amount, depending on the rate when it completes.
* **Network & Service Fee:** the small XRP Ledger network fee, plus Xaman's 0.8% service fee when the swap moves value. This is where you see exactly what the swap costs before you sign.

### What a swap costs

Xaman charges a 0.8% service fee on token swaps, and only when the swap actually moves value. A swap that does nothing costs no service fee. Every swap also pays the small XRP Ledger network fee, and some tokens carry an issuer fee too. You can see the network fee and the service fee together under **Network & Service Fee** on the **Review transaction** screen, before you slide to accept. [Understanding Xaman Service Fees](https://help.xaman.app/app/getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee) explains the fees in full.

### Before you swap into a token

Any issuer can create a token and give it any name, so the name alone does not tell you who stands behind it. A token's issuer may also have powers XRP does not have: depending on its settings, an issuer can freeze its token or claw it back. Before you swap into a token you do not know, check who issued it. [Token vetting and the token warning](https://help.xaman.app/app/tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning) \[VERIFY LINK] explains how.

If a swap does not work the way you expect, **Get help** at the bottom of Xaman Swap opens the Xaman Support xApp.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### Frequently asked questions

**Why does the rate change while I am looking at it?**

The rate comes from live XRP Ledger markets, which move all the time. Xaman Swap rechecks it each time the countdown reaches zero, and updates the amounts if the rate has changed. What you sign is always the latest quote.

**Why does the transaction say Payment to my own account?**

That is how a swap works on the XRP Ledger. Your account pays itself, and the payment converts from one token to the other on the way. Nothing leaves your account except the amount you chose to sell.

**Why did I receive a little less than the estimate?**

The rate moved slightly between your quote and the moment your swap completed. You will never receive less than the **Minimum receive** amount shown in **Swap Details**.

Crypto assets can change in value. This article explains how the feature works and is not financial advice.

### See also

* [Understanding Xaman Service Fees](https://help.xaman.app/app/getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee)
* [Trust Lines on the XRP Ledger](https://help.xaman.app/app/tokens-trust-lines-and-nfts/trust-lines-on-the-xrp-ledger) \[VERIFY LINK]
* [Token vetting and the token warning](https://help.xaman.app/app/tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning) \[VERIFY LINK]
* [Xaman xApps](https://help.xaman.app/app/xapps/xaman-xapps)
* [Xaman Support](https://help.xaman.app/app/xapps/xaman-xapps/xaman-support)



Xaman Swap lets you trade one token for another in a single step, such as XRP for RLUSD. It looks for the best rate across the XRP Ledger (XRPL), shows you what you can expect to receive, and sends the result straight back to your own account. You see every detail before you sign, and nothing happens until you slide to accept.

This article walks you through a swap screen by screen, and explains the numbers along the way: the rate, slippage, and the minimum you will receive. Those numbers are what protect you when prices move, so they are worth a minute of your attention.

### Before you get started

* An XRP Ledger account with **Full access** in Xaman.
* The token[^1] or XRP you want to sell, in that account.
* A [trust line](#user-content-fn-2)[^2] for the token you want to receive. If you do not have one yet, Xaman Swap offers to create it for you.

### Open Xaman Swap

Tap **xApps** in the bottom navigation bar, then tap **Xaman Swap** under **Our suggestions**. You can also tap the Xaman button in the middle of the bottom navigation bar, where Xaman Swap is under **Our suggestions** too.

### Swap a token

1. Under **Selling**, tap the token, and select the one you want to sell. You can search for it by name.
2. Enter the amount to sell, or tap **MAX** to sell your whole balance.
3. Under **Receiving**, tap the token, and select the one you want to receive.
4. If Xaman Swap says you need a trust line, tap **Create Trustline**, and sign it.
5. Check the amount under **Receiving**, and the **Rate**.
6. Tap **Swap**. The **Review transaction** screen opens.
7. Check **Amount to receive**, **Send Maximum amount**, and **Deliver Minimum amount**.
8. Slide to accept, and confirm with your passcode or biometrics.
9. When **Swap Successful!** appears, check the amount under **You received**.

From there, **Transaction Details** opens the swap in Xaman, **View on Explorer** opens it on a public XRP Ledger explorer, and **New Swap** starts another one. Your swap also shows in **Events** as "Swapped tokens".

### How the rate and the quote work

Prices on the XRP Ledger move all the time, so the rate you see is a quote, not a promise. Under the **Rate**, a countdown shows when the quote updates next. When it reaches zero, Xaman Swap checks the current rate again, and updates the amounts if the rate has changed.

Tap **Swap Details** to see how your swap is worked out:

* **Exchange Rate:** how much of one token you get for the other at the current quote.
* **Price impact:** how much your own swap moves the price. Small swaps barely move it, while a large one can push the rate against you.
* **Smart Slippage:** how far the rate is allowed to move before you sign and the swap completes.
* **Minimum receive:** the least you will receive. If the rate moves further than your slippage allows, the swap does not go through, so you never get less than this.
* **Estimated Outcome:** what you will most likely receive at the current rate.

### Choose your slippage

Slippage is the room you give the rate to move between your quote and the moment your swap completes. A little room helps your swap go through when prices are busy, and too much room lets it complete at a rate you would not have chosen.

To change it, tap the settings icon at the top of Xaman Swap. Under **Slippage**, **Smart** lets Xaman Swap set it for you, based on how much is available to trade. **Manual** lets you pick **0.5%**, **1%**, **2.5%**, **5%**, **10%**, or **Custom**. For most swaps, **Smart** is the best choice.

{% hint style="warning" %}
A high slippage setting lets a swap complete at a much worse rate than the quote. You could receive far less than the estimate. Keep Smart slippage unless your swaps keep failing, and check Minimum receive before you sign.
{% endhint %}

### What the Review transaction screen shows

The **Review transaction** screen can look surprising at first: it shows a **Payment** from your account to your own account. That is how a swap works on the XRP Ledger. You pay yourself, and the payment converts from one token to the other on the way.

* **Amount to receive:** what the swap aims to deliver.
* **Send Maximum amount:** the most you will spend, which is the amount you entered.
* **Deliver Minimum amount:** the least you will receive, from your slippage setting.
* **Issuer fee:** a fee some token issuers[^3] charge whenever their token moves. It is set by the issuer, not by Xaman.
* **Flags:** **tfPartialPayment** lets the swap deliver anything between the minimum and the full amount, depending on the rate when it completes.
* **Network & Service Fee:** the fees for this transaction. \[Uncertain: where the 0.8% service fee appears for a swap]

### What a swap costs

Xaman charges a 0.8% service fee on token swaps, and only when the swap actually moves value. A swap that does nothing costs no service fee. Every swap also pays the small XRP Ledger network fee, and some tokens carry an issuer fee too. [Understanding Xaman Service Fees](https://help.xaman.app/app/getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee) explains the fees in full.

### Before you swap into a token

Any issuer can create a token and give it any name, so the name alone does not tell you who stands behind it. A token's issuer may also have powers XRP does not have: depending on its settings, an issuer can freeze its token or claw it back. Before you swap into a token you do not know, check who issued it. [Token vetting and the token warning](https://help.xaman.app/app/tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning) \[VERIFY LINK] explains how.

If a swap does not work the way you expect, **Get help** at the bottom of Xaman Swap opens the Xaman Support xApp.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### Frequently asked questions

**Why does the rate change while I am looking at it?**

The rate comes from live XRP Ledger markets, which move all the time. Xaman Swap rechecks it each time the countdown reaches zero, and updates the amounts if the rate has changed. What you sign is always the latest quote.

**Why does the transaction say Payment to my own account?**

That is how a swap works on the XRP Ledger. Your account pays itself, and the payment converts from one token to the other on the way. Nothing leaves your account except the amount you chose to sell.

**Why did I receive a little less than the estimate?**

The rate moved slightly between your quote and the moment your swap completed. You will never receive less than the **Minimum receive** amount shown in **Swap Details**.

Crypto assets can change in value. This article explains how the feature works and is not financial advice.

### See also

* [Understanding Xaman Service Fees](https://help.xaman.app/app/getting-started-with-xaman/what-is-xaman/understanding-the-xaman-service-fee)
* [Trust Lines on the XRP Ledger](https://help.xaman.app/app/tokens-trust-lines-and-nfts/trust-lines-on-the-xrp-ledger) \[VERIFY LINK]
* [Token vetting and the token warning](https://help.xaman.app/app/tokens-trust-lines-and-nfts/token-vetting-and-the-token-warning) \[VERIFY LINK]
* [Xaman xApps](https://help.xaman.app/app/xapps/xaman-xapps)
* [Xaman Support](https://help.xaman.app/app/xapps/xaman-xapps/xaman-support)

[^1]: A digital asset created on the XRP Ledger by an issuer. Unlike XRP, a token's value depends on whoever issued it.

[^2]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^3]: The account that creates a token. Anyone can be an issuer, and any issuer can give a token any name.
