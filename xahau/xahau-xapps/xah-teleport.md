---
description: How to move XAH between your XRP Ledger and Xahau accounts, and its limits
---

# XAH Teleport

XAH[^1] comes in two forms, and XAH Teleport moves it from one to the other. On Xahau[^2], XAH is the network's own coin. On the XRP Ledger (XRPL), XAH is a token[^3] issued by GateHub, and each one stands for a XAH coin that GateHub holds on Xahau. XAH Teleport turns one form into the other, so you can move XAH from your XRP Ledger account to the same account on Xahau, or back again.

This article covers XAH Teleport for your Xahau account. It walks you through a teleport in either direction, and explains how much you can teleport in a day. It also covers what happens when a teleport goes over that limit, since the answer surprises a lot of people: the XAH comes back to you, and nothing reaches the other network.

### Before you get started

* **The same account in Xaman on both networks, with Full access.** XAH Teleport only moves XAH between the two sides of one r-address, so you need to be able to sign for that account.
* **An activated Xahau account.** If your account is not active on Xahau yet, [_Activating a Xahau account_](../../getting-started-with-xumm/activating-a-xahau-account/) shows you the ways to do it.
* **To teleport from the XRP Ledger: XAH tokens from GateHub.** Your XRP Ledger account holds them through a [trust line](#user-content-fn-4)[^4] for GateHub's XAH token. If you do not have one yet, [_How to create a XAH Trust Line in your XRPL account_](../how-to-create-a-xah-trust-line-in-your-xrpl-account.md) walks you through it.
* **At least 0.5 XAH to teleport.** XAH Teleport does not move smaller amounts.
* **To teleport to Xahau: no Hooks on your Xahau account.** XAH Teleport does not send XAH into a Xahau account that has Hooks installed. The _Frequently asked questions_ section explains why, and what you can do.
* **A little XRP or XAH for the network fee.** You pay a small fee on the network you send from: XRP on the XRP Ledger, or XAH on Xahau.

### Open XAH Teleport

A teleport always starts on the network your XAH is on now, since XAH Teleport opens ready to send from the network Xaman is set to. To send XAH from the XRP Ledger to Xahau, set Xaman to the XRP Ledger first. To send it back, set Xaman to Xahau. If you are reading this on your phone, you can also open the xApp straight away with this link: [XAH Teleport](https://xaman.app/detect/xapp:xahau.teleport). On a computer, the same link shows a QR code to scan with Xaman.

1. On the **Home** screen, tap **XRPL** or **XAHAU** to choose the network you are sending from.
2. Select the account you want to teleport from.
3. Tap **xApps** in the bottom navigation bar.
4. Tap the search icon, and enter "teleport".
5. Tap **XAH Teleport** in the search results. The xApp opens.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2F2wipEHjyeBLCIKwSzeq0%2Fxah-teleport-invert-direction%402x.png?alt=media&#x26;token=07a7c0c6-6138-4b96-8686-4dacf94becd8" alt="XAH Teleport sending from the XRP Ledger to Xahau, with the Invert direction button, three Teleport amounts, and the daily limit" width="382"><figcaption><p>From network at the top, To network at the bottom</p></figcaption></figure>

On Xahau, there is a quicker way in. On the **Home** screen, tap **Teleport** next to XAH, and XAH Teleport opens ready to send from Xahau. On the XRP Ledger, the XAH token has no **Teleport** button, so open XAH Teleport from the **xApps** screen.

### Teleport XAH

The XAH Teleport screen shows the network your XAH leaves from at the top, under **From network**, and the network it goes to at the bottom, under **To network**, each with its balance. In between, **Press to Teleport:** offers three set amounts, worked out from your balance: a small amount, about half your balance, and all of it. Under them, XAH Teleport shows your daily limit for that direction, and how much of it you can still use.

1. Check **From network** and **To network**. The XAH moves from the top network to the bottom one.
2. To change the direction, tap **Invert direction**.
3. Check the line under the amounts, which shows how much you can still teleport.
4. Tap the **Teleport:** amount you want. The **Review transaction** screen opens.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FbzgMkwHKzj3mmyXFNC3i%2Fxah-teleport-amounts%402x.png?alt=media&#x26;token=e246748d-149b-40db-8416-cea6ca60e70d" alt="Three Teleport buttons with different amounts of XAH, and the daily limit with the amount still available" width="461"><figcaption><p>The limit line shows how much you can still teleport</p></figcaption></figure>

On the XRP Ledger, a teleport is a payment of GateHub's XAH tokens to the XAH Teleport account, with a Destination Tag that tells it where to deliver your XAH. XAH Teleport fills all of this in for you, so always start a teleport from the xApp rather than sending XAH yourself. Take a moment to check the details before you sign.

1. Check that **To** shows **XAH Teleport**, and that **Amount** shows the amount you chose.
2. On the XRP Ledger, check that **Issuer** shows **GateHub**.
3. Slide **Slide to accept** to the right.
4. Enter your passcode. Xaman sends the teleport.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2F0eJ2zhjLUzqpnyfRg12g%2Fxah-teleport-review-transaction%402x.png?alt=media&#x26;token=4457c062-f527-4152-a33a-9717f5090b0c" alt="The Review transaction screen for a payment of 10 XAH to XAH Teleport, issued by GateHub" width="381"><figcaption><p>Check To, Amount, and Issuer before you sign</p></figcaption></figure>

To check that your teleport arrived, switch Xaman to the other network, select the same account, and look at its XAH balance. On the XRP Ledger, the XAH shows in your token list as **XAH (Xahau)**, with GateHub XAH under it. On Xahau, it adds to your XAH coin balance.

Xaman is a self-custody[^5] wallet, so a teleport is a transaction you sign yourself, on the network you send from. Once that transaction is validated, neither Xaman nor the network can reverse it. If you change your mind, you can teleport the XAH back the other way, within the limits in the _How much you can teleport_ section.

### How much you can teleport

XAH Teleport limits how much XAH each account can move in any 24 hours, and the limit is different for each direction. The 24 hours are rolling: every new teleport counts together with your teleports from the 24 hours before it. Room frees up gradually as your earlier teleports pass the 24-hour mark, rather than all at once at midnight.

| Direction               | Limit per rolling 24 hours (as of December 2026) |
| ----------------------- | ------------------------------------------------ |
| XRP Ledger to Xahau     | 100,000 XAH                                      |
| Xahau to the XRP Ledger | 20,000 XAH                                       |

You do not have to keep track yourself. Under the amounts, XAH Teleport shows the limit for the direction you chose and how much you can still teleport, so check that line before a large teleport. Your Xahau account shares its limit with the account that activated it, so teleports from both accounts add up to one total. The limits can change, and the screen always shows the current ones.

A teleport that would take you over the limit is sent back. The XAH returns to the account you sent it from, with a memo[^6] that says why, and nothing is sent to the other network. The full amount comes back, usually within a minute or two, and XAH Teleport pays the fee for the refund itself. The only cost to you is the small network fee you paid to send the teleport.

{% hint style="info" %}
Plan a large move over more than one day. Teleport up to the amount the screen says you can still teleport, wait for the 24 hours to roll on, and then teleport the rest.
{% endhint %}

### A note on GateHub's XAH token

On the XRP Ledger, XAH is GateHub's token, backed by XAH coins that GateHub holds on Xahau. Like any issuer[^7], GateHub may have powers over its token that XAH coins on Xahau do not have, depending on its settings, such as freezing it. Anyone can also issue a token and call it XAH, so check that a XAH token comes from GateHub before you rely on it. [_Token freezes and clawback_](../../tokens-trust-lines-and-nfts/token-freezes-and-clawback.md) explains what those powers mean for you.

### Frequently asked questions

**Why did my teleport come back as a refund?**

The teleport would have taken your account over its 24-hour limit, so the XAH came back to you and nothing reached the other network. The refund carries a memo that explains this and gives the current limits. Remember that the limit counts teleports from the account that activated yours too, which is often the reason a smaller teleport still comes back. Wait for your earlier teleports to pass the 24-hour mark, or teleport a smaller amount.

**Why does XAH Teleport say "Sorry, a minimum of 0.5 XAH can be Teleported"?**

The account holds less than 0.5 XAH on the network you are sending from, so there is nothing XAH Teleport can move yet. Check the balance next to **From network**. If your XAH is on the other network, tap **Invert direction**, or switch Xaman to that network and open XAH Teleport again.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FN3mpUOmjslfst3DHdkDt%2Fxah-teleport-minimum%402x.png?alt=media&#x26;token=2366fb89-4a9c-4550-b660-d626a02b6d76" alt="The XAH Teleport notice saying a minimum of 0.5 XAH can be teleported" width="236"><figcaption><p>Shown when there is less than 0.5 XAH to send</p></figcaption></figure>

**Why will XAH Teleport not send XAH into my Xahau account?**

If your Xahau account has Hooks installed, XAH Teleport does not start a teleport into it, and nothing reaches the network. A Hook is a small program attached to a Xahau account, which runs automatically when transactions involve that account. XAH Teleport cannot be sure what a Hook would do with an incoming teleport, so it does not send one. To teleport into that account, its Hooks have to be removed first. If you are not sure how to remove them, contact us through the Xaman Support xApp, and we will help.

**Can I teleport XAH to a different account?**

No. XAH Teleport only moves XAH between the two sides of the same r-address. If you teleport from your account on the XRP Ledger, the XAH arrives in your account on Xahau. To get XAH into another account, teleport it to your own account first, then send it from there.

**What does "This payload is not available on the network you are connected with" mean?**

Xaman is set to one network, while XAH Teleport is set to send from the other one. It usually happens after you tap **Invert direction** without switching Xaman too: for example, Xaman is on Xahau, but the teleport starts on the XRP Ledger. The message tells you which network you need, such as "Please switch to XRP Ledger and try again".

Tap **Switch network**, then tap **SWITCH** to confirm. Xaman moves to that network and opens the **Review transaction** screen, so you can check the teleport and sign it as usual. The confirmation warns that you may be unable to use your account or view its history, a note Xaman shows whenever you change networks. For a teleport, you are switching to the network where your XAH is now, so your account is there.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2Fv8dXTaD2EorF296luHxn%2Fxah-teleport-wrong-network%402x.png?alt=media&#x26;token=af26e6ba-642e-4a9f-9411-077f3fb20b47" alt="Xaman&#x27;s message that the payload is not available on the network you are connected with, with a Switch network button" width="380"><figcaption><p>The message names the network to switch to</p></figcaption></figure>

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FQAFMQ0wrzlDSwcktrU9k%2Fxah-teleport-switch-network-dialog%402x.png?alt=media&#x26;token=799e70dc-739a-4c88-a33b-92e9c9e8ea82" alt="The Switch network confirmation, switching from Xahau to the XRP Ledger, with CANCEL and SWITCH buttons" width="364"><figcaption><p>Tap SWITCH to move to the network you need</p></figcaption></figure>

**Can I use XAH Teleport to activate my Xahau account?**

No. Your Xahau account has to be active before you use XAH Teleport. If it is not active yet, [_Activating a Xahau account_](../../getting-started-with-xumm/activating-a-xahau-account/) explains the ways to activate one.



Crypto assets can change in value. This article explains how the feature works and is not financial advice.

Still not sure about a teleport? Tell us what you are trying to move, and we will help.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [Activating a Xahau account](../../getting-started-with-xumm/activating-a-xahau-account/)
* [Understanding the XAH token on the XRP Ledger](../understanding-the-xah-token-on-the-xrp-ledger.md)
* [How to create a XAH Trust Line in your XRPL account](../how-to-create-a-xah-trust-line-in-your-xrpl-account.md)
* [Understanding Reserves on Xahau](../understanding-reserves-on-xahau.md)
* [Token freezes and clawback](../../tokens-trust-lines-and-nfts/token-freezes-and-clawback.md)

[^1]: The native coin of Xahau.

[^2]: A separate network, related to the XRP Ledger, with its own accounts and its own coin, XAH.

[^3]: A digital asset created on the XRP Ledger by an issuer. Unlike XRP, a token's value depends on whoever issued it.

[^4]: Your account's permission to hold a specific token from a specific issuer. Each one adds to your reserve while it exists.

[^5]: You alone hold the keys to your account. No company, including Xaman, can move, freeze, or recover your funds for you.

[^6]: An optional note attached to a payment. It is not the same as a Destination Tag.

[^7]: The account that creates a token. Anyone can be an issuer, and any issuer can give a token any name.
