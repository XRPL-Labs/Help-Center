---
description: How to change your Extra security password, or reset one you have forgotten
---

# Changing or resetting your account password

When you add an account to Xaman, you choose a security level for it. With **Standard**, you sign transactions with your passcode[^1] or biometrics. With **Extra security**, you create a separate password for that one account, sometimes called the signing password, and Xaman asks for it every time you sign. Many people choose it for an account that holds long-term savings, since nobody can sign for that account with your passcode alone. The level stays fixed after that, so the account's settings cannot change it later.

The password locks the copy of your [account secret](#user-content-fn-2)[^2] that Xaman keeps on your phone. It never leaves your phone, and Xaman has no copy of it, so nobody can look it up or reset it for you, including our support team. That keeps it out of everyone else's reach, and it also means a forgotten password takes a few more steps to fix than a forgotten email password would.

If you know your password and want a new one, you can change it from the account's settings in about a minute. If you have forgotten it, the way back is to remove the account from Xaman and add it again with its account secret, choosing a new password as you go. Adding a password to an account set to **Standard** works the same way. Your account stays exactly as it is on the XRP Ledger (XRPL) the whole time. All of this works the same whether you use the account on the XRP Ledger or on Xahau.

### Before you get started

* An account with **Full access** in Xaman. **Read only** accounts cannot sign, so they have no password.
* To change your password, the current password.
* To reset a forgotten password, or to add a password to a **Standard** account, the account's Secret Numbers, Family Seed, or Mnemonic, and your Xaman passcode.

### When Xaman says your password is incorrect

When you sign with an Extra security account, Xaman asks for that account's password, naming the account so you know which one it wants. If the password you enter does not match, Xaman shows an **Incorrect password** message. It reminds you that this is the password you entered when you added the account to Xaman. Tap **Try again** to have another go.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FH1VB8jquVw9kUsz28FB3%2Fincorrect-password-dialog%402x.png?alt=media&#x26;token=24957a85-7e0e-4101-8ec3-e36aaf947763" alt="The Incorrect password message, with Troubleshoot and Try again buttons" width="369"><figcaption><p>The message Xaman shows after a password that does not match</p></figcaption></figure>

The password has to match exactly, including capital letters, spaces, and symbols. Tap the eye icon in the password field to see what you typed, which helps you spot a typo. It is worth trying any variations you might have used, such as a different number at the end. If none of them work, the _Reset a forgotten password_ section explains what to do next.

### Change your password

You can change the password whenever you know the current one. The **Change Password** option appears on the **Edit account** screen only for accounts whose **Security level** shows **Password**. An account set to **Standard** shows **Passcode** there, with no **Change Password** option.

1. Tap **Settings** > **Accounts**.
2. Tap **Edit** beside the account. The **Edit account** screen opens.
3. Tap **Change Password**.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FJqlbb1m4tmgl5rCHafZ8%2Fedit-account-change-password%402x.png?alt=media&#x26;token=85ccdf6f-bb9b-4c8f-a61a-e367b0463baf" alt="The Security panel of the Edit account screen, with Security level set to Password and the Change Password option below it" width="443"><figcaption><p>Change Password appears only for Extra security accounts</p></figcaption></figure>

4. Enter your current password in **Current password**.
5. Enter your new password in **New password** and in **Repeat password**.
6. Tap **Save**.

As you type the new password, a bar under it shows how strong it is, with a label that runs from **Pathetically weak** to **Unbelievably strong**. Xaman accepts the password only once it is strong enough, which usually means **Strong** or better. Length counts for the most, so a short sentence only you would think of, with a few numbers mixed in, is both stronger and easier to remember than a short password full of symbols.

When you tap **Save**, Xaman shows **Encrypting...** while it locks your account secret with the new password. Keep Xaman open and your phone unlocked until it finishes, as the screen asks. A short message then confirms the change, and from then on you sign with the new password. Keeping a copy of the password somewhere safe, away from your phone, means a forgotten password never turns into a problem.

### Add a password to a Standard account

The security level is set once, when you add an account to Xaman, and the **Edit account** screen has no way to change it later. To give a **Standard** account a password, you remove the account and add it again with its account secret, choosing **Extra security** this time. Nothing changes on the XRP Ledger. The account keeps its address, balance, and history, and only the way Xaman protects it on your phone is different.

The steps are the same as in the _Reset a forgotten password_ section, and so is its warning, since you need the account secret to add the account back. Test it first, then follow both steps there. In Step 2, select **Extra security** when Xaman asks you to choose a security level.

### Reset a forgotten password

Xaman cannot show or reset a forgotten password, since it never had a copy. Your account secret is what proves the account is yours, so it is also your way back in. When you remove the account and add it again, Xaman stores a fresh copy of the secret, locked with a new password. The account itself does not change, and the same r-address[^3], balance, tokens, and history are there when you return.

{% hint style="danger" %}
Removing an account from Xaman cannot be undone. Without its account secret, you cannot add the account back, and you lose access to its funds. Test your account secret first with [_How to Test or Verify your Account Secret_](how-to-test-your-account-secret.md).
{% endhint %}

#### Step 1: Remove the account from Xaman

Xaman asks for your passcode, not your account password, when you remove an account. A forgotten password does not stop you at this step. Removing the account takes it off this phone only, and the account stays on the XRP Ledger with everything in it.

1. Tap **Settings** > **Accounts**.
2. Tap **Edit** beside the account.
3. Scroll to the bottom and tap **Remove from Xaman**.
4. Tap **Yes, I'm sure**.
5. Enter your passcode.

The account disappears from the **Accounts** list. [_How to remove an account from Xaman_](../your-accounts/importing-your-account/how-to-remove-an-account-from-xaman.md) explains removal in more detail. If your passcode does not work either, the only way to reset it is to uninstall and reinstall Xaman, which removes every account from your phone. [_Changing or resetting your 6-digit passcode_](how-to-reset-the-6-digit-passcode.md) walks you through it. Have the account secret ready for each account you use in Xaman.

#### Step 2: Add the account again with a new password

You add the account back exactly as you did the first time. This time, you choose a new password when Xaman asks for a security level. If you want more detail, each secret type has its own walkthrough: [_How to import your Secret Numbers_](../your-accounts/importing-your-account/...with-secret-numbers.md), [_How to import your Family Seed_](../your-accounts/importing-your-account/...with-a-family-seed.md), and [_How to import your Mnemonic_](../your-accounts/importing-your-account/...with-a-mnemonic.md).

1. Tap **Settings** > **Accounts** > **+ Add account**.
2. Tap **Import an existing account**, then select **Full access**.
3. Select your secret type and enter your account secret.
4.  When Xaman asks you to choose a security level, select **Extra security**, then tap **Next**.<br>



    <figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FjbRrnBJh2pZ6W2OcL1Qc%2Fsecurity-level-extra-security%402x.png?alt=media&#x26;token=8d5ea7d1-0752-4a73-9410-7e6cc16ea620" alt="The security level screen, with the Standard and Extra security options" width="443"><figcaption><p>Choose Extra security to set a new password</p></figcaption></figure>
5. Enter your new password in **Enter password** and again in **Repeat password**.

<figure><img src="https://3221812686-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FMiHAzvIPISVuuzt0AeOR%2Fuploads%2FpV02eMxxDxUW0Zz9M40b%2Fnew-password-fields%402x.png?alt=media&#x26;token=8edea761-1ce0-48f1-bdbc-cc0298aa8077" alt="The Password screen, with the Enter password and Repeat password fields and the strength bar between them" width="424"><figcaption><p>The bar under the first field shows how strong the password is</p></figcaption></figure>

6. Tap **Next**, then follow the remaining screens to finish.

The strength bar under **Enter password** works the same way as in the _Change your password_ section, and **Next** stays dimmed until the password is strong enough. If the two entries do not match, Xaman tells you before it moves on. To check that it worked, find the account in the **Accounts** list with the same r-address as before. Tap **Edit** beside it, and **Security level** shows **Password**. If you would rather sign with your passcode from now on, choose **Standard** in step 4 instead.

### Frequently asked questions

**Can Xaman support reset my password for me?**

No. Xaman is a self-custody wallet, so only you hold your account secret and your password, and we cannot recover, reset, or get around either one. For the same reason, Xaman cannot freeze an account or reverse a transaction. Our support team will never ask for your account secret. Anyone who asks for it is trying to take your funds, so never share it. The [_Xaman Support_](../xapps/xaman-xapps/xaman-support.md) xApp is our only official support channel, and we do not offer support through social media.

**Can I stop using a password and go back to Standard?**

Yes, in the same way you add one. Remove the account and add it again with its account secret, then select **Standard** when Xaman asks you to choose a security level. From then on, you sign for that account with your passcode or biometrics.

**Is my account password the same as my passcode?**

No. Your passcode is the six-digit code that unlocks Xaman, and it also signs for accounts set to **Standard**. An account password belongs to one Extra security account, and Xaman asks for it instead of your passcode or biometrics whenever you sign with that account. If you have several Extra security accounts, each one can have its own password.

**What if I have forgotten my password and lost my account secret?**

Keep the account in Xaman, and do not remove it. As long as the account stays in Xaman, the password still works if you remember it later, so keep trying the variations you might have used. Without the password or the account secret, Xaman cannot sign for the account, and neither can we. [_I've lost my account secret_](ive-lost-my-account-secret.md) explains what options remain. Anyone who offers to crack your password or recover your account for a fee is trying to take your funds.

Still have questions about your password? Tell us what is going on, and we will help.

<p align="center"><a href="https://xaman.app/detect/xapp:xumm.support-md" class="button primary">Get help from Xaman Support</a></p>

### See also

* [How to remove an account from Xaman](../your-accounts/importing-your-account/how-to-remove-an-account-from-xaman.md)
* [Importing your account (XRPL)](../your-accounts/importing-your-account/)
* [How to Test or Verify your Account Secret](how-to-test-your-account-secret.md)
* [Changing or resetting your 6-digit passcode](how-to-reset-the-6-digit-passcode.md)
* [I've lost my account secret](ive-lost-my-account-secret.md)
* [Security in Xaman](security-in-xaman.md)





[^1]: The six-digit code that unlocks Xaman and approves transactions on your phone. It is not your account secret.

[^2]: The secret that controls your account, as Secret Numbers, a Family Seed, or a Mnemonic. Never share it with anyone.

[^3]: Your account's address on the XRP Ledger. It always starts with "r", and it is safe to share.
