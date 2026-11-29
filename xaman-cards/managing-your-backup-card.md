---
description: >-
  How to check, replace, or remove the Backup card linked to your Primary
  account
hidden: true
---

# Managing your Backup card

Your Backup card does its job quietly in the background, and most of the time you never need to think about it. There are a few times you might, though. Maybe you have a couple of cards in a drawer and cannot remember which one is linked, or your Backup card has gone missing, or you would simply rather use a different card. Xaman handles all of these from your Primary card's account, and this article walks you through each one.

All three options live in one place. Your Backup card signs for your Primary account through an XRP Ledger feature called a [regular key](#user-content-fn-1)[^1], and the link is managed from your Primary card's account. Its **Edit account** screen shows your Backup card's name next to **Back-up card**, with an **Update** button that opens the three options.

### Before you get started

* Your Primary card account in Xaman, with a Backup card already linked. If you have not linked one yet, see [Setting up a Backup card](setting-up-a-backup-card.md).
* An up-to-date version of Xaman, on a phone with NFC[^2] turned on.
* Your Primary card, and any card you plan to link or check.

### Open your Backup card options

Each option starts from the same menu.

1. Tap **Settings** > **Accounts**.
2. Tap **Edit** next to your Primary card account.
3. Tap **Update** next to **Back-up card**.

Three options appear: **Remove back-up card**, **Replace back-up card**, and **Identify back-up card**.

<figure><img src="../.gitbook/assets/xaman-backup-card-update-menu@2x.png" alt="The Update menu on the Edit account screen, with options to remove, replace, or identify the back-up card" width="375"><figcaption><p>Three ways to manage your Backup card</p></figcaption></figure>

### Check which card is linked

Cards look alike, and after a while it is easy to lose track of which one is your Backup card. Identifying it tells you for certain, without changing anything on your account.

1. Open your Backup card options.
2. Tap **Identify back-up card**. The **Identify card** screen opens, with your Backup card's account under **Selected account**.
3. Tap **Scan card**, and hold the card near the back of your phone when the scan prompt opens.

<figure><img src="../.gitbook/assets/xaman-backup-card-identify@2x.png" alt="The Identify card screen, showing the selected Backup card account and its card ID, with the Scan card button marked" width="375"><figcaption><p>Scan the card you want to check</p></figcaption></figure>

Xaman then shows one of three results:

* **Card matched:** the card you scanned is the one saved for that account, so it is your Backup card.
* **Different card:** the card belongs to another account in Xaman, and Xaman shows which one under **Scanned card**.
* **Unknown card:** the card has not been imported into Xaman yet. Xaman shows its address and card ID under **Scanned account**.

<figure><img src="../.gitbook/assets/xaman-backup-card-matched@2x.png" alt="The Card matched screen, confirming the scanned card is the one saved for the Backup card account" width="375"><figcaption><p>Card matched means this is your Backup card</p></figcaption></figure>

Tap **Scan another card** to check another one, or **Done** when you are finished. You can check any card account the same way: in **Settings** > **Accounts**, tap **Edit** next to the card account, then tap **Identify** under **Card ID**. Your Backup card's own **Edit account** screen also shows the link from the other side, with your Primary card's name and address under **Is back-up card for**.

### Replace your Backup card

Replacing your Backup card links a different card in its place. Use it when your Backup card is lost, stolen, or damaged and you have a spare, or when you would rather use another card. An account can have only one Backup card, so the new card takes over completely. Once the change is confirmed on the XRP Ledger, the old card can no longer sign for your Primary account, even if someone else has it.

1. Open your Backup card options.
2. Tap **Replace back-up card**. The **Back-up card** setup opens at **Step 1 of 3**, the same steps you followed to link your first Backup card.
3. Tap **Scan original card**, and hold your Primary card against your phone. Its card ID must match the one under **Card to back up**.
4. Tap **Scan back-up card**, and hold the new card against your phone until the scan finishes. It must be a different Xaman card. If the card is empty, Xaman creates an account on it and adds it to Xaman for you.
5. Finish the last step as you did the first time. [Setting up a Backup card](https://help.xaman.app/app/xaman-cards/setting-up-a-backup-card) walks you through it.

When it is done, the **Back-up card** line shows your new card's name. \[Inferred]

### Remove your Backup card

Removing your Backup card ends the link without adding a new one. Use it when your Backup card is lost or stolen and you have no spare to put in its place. If you do have a spare, replacing the card does the same job in one go and keeps your account protected.

{% hint style="warning" %}
Removing your Backup card leaves only your Primary card able to sign for your account. If you then lose your Primary card, the funds in that account can no longer be reached. Link a new Backup card as soon as you can.
{% endhint %}

1. Open your Backup card options.
2. Tap **Remove back-up card**.

Xaman warns that your account will no longer have a back-up card.

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** xaman-backup-card-remove-warning\_2x.png (made November 27, 2026), width 426: the Remove back-up card warning, with the standard arrow pointing at Remove. Upload to GitBook and replace this block
> * **Caption:** Xaman checks before it removes the link
> * **Alt text:** The Remove back-up card warning, with Cancel and Remove buttons and an arrow pointing at Remove

If you are sure, tap **Remove**. Xaman shows the account and the Backup card it is about to unlink, with the card's ID.

> **\[IMAGE PLACEHOLDER]**
>
> * **Description:** xaman-backup-card-remove-confirm\_2x.png (made November 27, 2026), width 375: the confirm screen with the Stargate and Asgard demo addresses and a placeholder card ID. No arrow, since this step is a check. Upload to GitBook and replace this block
> * **Caption:** Check the account and the card ID before you scan
> * **Alt text:** The Remove back-up card screen, showing the selected Primary card account and the back-up card with its card ID

Then confirm the removal with your Primary card:

1. Check that the account and the back-up card shown are the right ones, and tap **Scan original card**.
2. Hold your Primary card against your phone until the scan finishes.
3. When **Back-up card removed** appears, tap **Done**.

Once the link is removed, the line changes to **Has back-up card** and shows **Not set up yet** again, with a **Set up** button. When you have a new card, [Setting up a Backup card](https://help.xaman.app/app/xaman-cards/setting-up-a-backup-card) links it the same way as before.

Xaman is a self-custody[^3] wallet, so we cannot remove a link, recover a card, or reverse a transaction for you. Our support team will never ask for your account secret, or ask you to tap a card to fix your account. Anyone who asks is trying to take your funds.

### Frequently asked questions

**My Backup card's account says Not set up yet. Is my backup working?**

That line, **Has back-up card**, is about whether the Backup card's own account has a backup, not your Primary account, so it does not mean anything is wrong. The same screen shows what your Backup card does: **Is back-up card for** shows your Primary card's name and address when the link is in place. On your Primary card account's **Edit account** screen, the **Back-up card** line shows your Backup card's name. We do not recommend keeping funds on your Backup card's own account, but if you choose to, give that account a Backup card of its own too.

### See also

* [Setting up a Backup card](https://help.xaman.app/app/xaman-cards/setting-up-a-backup-card)
* [Lost or damaged cards](https://help.xaman.app/app/xaman-cards/lost-or-damaged-cards)
* [Xaman cards](https://help.xaman.app/app/xaman-cards/xaman-tangem-cards)
* [Best security practices for the Xaman cards](https://help.xaman.app/app/xaman-cards/best-security-practices-using-a-xaman-card)

[^1]: A second key that can sign for your account, such as a Backup card.

[^2]: The technology your phone uses for tap-to-pay. Xaman uses it to talk to your Xaman cards.

[^3]: You alone hold the keys to your account. No company, including Xaman, can move, freeze, or recover your funds for you.
