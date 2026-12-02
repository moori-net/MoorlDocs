---
description: "Offers the customer the option of saving their login for a set period of time. This means that the customer does not have to enter their access data again and again."
tags:
  - Remember login
  - Customer account
  - Storefront
  - Shopware 6.7
---

# Remember login

Offers the customer the option of saving their login for a set period of time. This means that the customer does not have to enter their access data again and again.

Customers can select **Remember my login** when signing in. The shop can sign them in automatically on a later visit while the saved login remains valid. Customers can review and revoke saved logins for individual browsers from their account.

**Important note:** You need the Foundation Plugin, which is available free of charge: [moori Foundation](../MoorlFoundation/index.md)


## Purchase the Plugin

This plugin can be purchased in the **Shopware Community Store**.

- [Shopware Community Store](https://store.shopware.com/en/search?search=MoorlCustomerSession)


## Installation and configuration

The extension requires Shopware **6.7** and Foundation from the **1.7** series. [MoorlFoundation](../MoorlFoundation/index.en.md)

1. Install and activate **Foundation**, if it is missing.
2. Install and activate **Remember login** under **Extensions → My extensions**.
3. Open **Configuration** from the extension's menu.
4. Select **All sales channels** or a specific sales channel. Check **Enable**, the validity period, and the cookie category.
5. Save and open that sales channel's sign-in page in a private browser window. This lets you check the form without a prior sign-in or cookie choice.

Use **All sales channels** for the global values. Individual sales channels can override inherited values. The cookie provider reads the cookie category globally, so configure **Cookie type** under **All sales channels**. The cleanup retention period is also global.

![Shopware Administration showing the general Remember login settings](images/remember-login-admin-configuration.png)

### General settings

| Setting | Default | What it does |
| --- | --- | --- |
| Enable | On | Enables the feature for the sales channel. |
| Maximum validity of the session (days) | 7 | Sets how long a new saved login is valid. **0** uses the default of 7 days. |
| Automatically extend session | On | Resets the expiry to the configured duration after a successful automatic login. When off, the existing expiry is kept. |
| User agent validation | On | Requires the browser's user agent to match the saved value. A browser update can require a new sign-in with a password. |
| IP address validation | 50% | Sets the required similarity between the saved and current IP addresses as text. **Disabled** turns the check off. **100%** requires a complete match. |
| Delete expired or terminated sessions after … (days) | 7 | Sets how long expired or revoked records remain in the database. **0** uses the default of 7 days. |
| Cookie type | Optional (comfort feature) | Places the feature in the comfort or technically required cookie group. |

### Troubleshooting settings

| Setting | Default | What it does |
| --- | --- | --- |
| Disable redirect after auto login | Off | When enabled, skips the additional page request after automatic login. Navigate to another page or refresh if the page that was already rendered still shows the guest view. |
| Set timeout for redirects (seconds) | 3 | Sets how long the server waits before starting the additional page request while redirects are enabled. |

![Shopware Administration showing cookie type, cleanup and redirect settings](images/remember-login-admin-troubleshooting.png)

## Stay signed in on the storefront

1. Open **My account** and go to the sign-in form.
2. With **Optional (comfort feature)**, allow the **Remember my login** cookie feature. Use the notice on the sign-in form or Shopware's cookie settings.
3. Enter your credentials and select **Remember my login**.
4. Sign in. After a successful sign-in with the box selected, the extension saves the login for this browser.

![Storefront sign-in form with the notice to allow the optional Remember login feature](images/remember-login-storefront-consent.png)

With **Required (technically necessary)**, the checkbox is visible without a separate comfort-cookie choice. In both categories, the customer decides whether to save the login in the browser. The Remember Me cookie is set after a successful sign-in with the option selected.

![Storefront sign-in form with the Remember my login option visible](images/remember-login-storefront-login.png)

### Automatic login and expiry

When the regular Shopware session has expired, a browser with a valid saved login can be signed in again on its next visit. Shopware checks the customer account. The extension also checks the token, its expiry, and the enabled browser and IP checks.

After a successful automatic login, the browser receives a new token. The previous token expires immediately. **Automatically extend session** separately determines whether the expiry date moves. With a seven-day duration and extension enabled, a successful automatic login renews the login for up to another seven days. With extension disabled, the previous expiry still applies.

The cookie is specific to the browser in which the login was saved. Other browser profiles or devices can save their own logins.

## Manage saved logins

Open **My account → Overview → My sessions** and expand the list. The overview lists up to 20 saved logins, ordered by expiry. Each entry shows the user agent, IP address, and validity date.

- **Log out** ends the regular login in the current browser and revokes its valid Remember Me token.
- **Remove** revokes the saved login for the selected other session on your account. Shopware manages any regular session already running in that browser.
- Inactive entries are marked **Expired**. Cleanup removes them after the configured retention period.

![Account overview showing current and other saved logins and their available actions](images/remember-login-storefront-sessions.png)

## Change or reset your password

### Change the password in your account profile

**Revoke all saved logins** is selected by default in the account profile. After a successful password change, this revokes every saved Remember Me login on the account. Clear the checkbox before saving to keep the saved logins valid.

![Account profile with the default-checked option to revoke all saved logins](images/remember-login-storefront-password-change.png)

### Reset the password using a recovery link

**Revoke saved logins on other devices** is selected by default on the recovery form. After a successful reset, the extension keeps the current browser's saved login if its Remember Me cookie matches this account. With the box selected and no matching cookie, all saved logins on the account are revoked. Clear the checkbox to keep the saved logins valid.

![Password reset form with the option to revoke saved logins on other devices](images/remember-login-storefront-password-reset.png)

Deactivating a customer account revokes its saved logins. Its previous tokens stay revoked if the account is reactivated later. Password changes in the Administration also revoke saved logins. Shopware manages regular sign-in sessions independently.

## Cookies and operations

| Cookie | Purpose |
| --- | --- |
| `moorl-customer-session` | Stores the comfort-cookie choice and controls when the checkbox appears in the optional category. |
| `moorl-customer-session-token` | Holds the automatic login token after a successful sign-in with the checkbox selected. |

The browser carries a randomly generated login token. The database stores its SHA-256 hash along with a customer reference, user agent, IP address, and expiry. The token cookie uses **HttpOnly** and **SameSite=Lax**. It also uses **Secure** when Shopware detects HTTPS. Use HTTPS for the production storefront and check that Shopware recognises secure requests when a reverse proxy terminates TLS.

The validity of a saved login and the retention period for its record are separate settings. An expired or revoked record cannot be used for automatic login. Cleanup later removes that record from the database.

The technical extension name is `MoorlCustomerSession`, and the Composer package is `moorl/customer-session`. The update migrations replace existing stored tokens with their hashes and revoke saved logins for customer accounts that are already deactivated.

The `moorl_customer_session.clean_up` scheduled task is set to run every ten minutes by default. Shopware's scheduler and task-message processing must be running for automatic cleanup. You can also run cleanup from the Shopware project.

```bash
php bin/console moorl-customer-session:clean-up
```

## Common questions

| What do you see? | What should you check? |
| --- | --- |
| **Remember my login** is missing. | Check **Enable** for the current sales channel and the choice for comfort cookies. With a customised theme, check that the Shopware login block and the storefront JavaScript are loaded. |
| The browser asks for the password again. | Check the expiry, cookie storage, whether the login was revoked, and any change to the browser user agent or IP address. A deactivated customer account also prevents automatic login. |
| A device still appears signed in after its saved login was removed. | Removal prevents the next automatic login. Any regular Shopware session already running follows its normal lifecycle. |
| Expired logins still appear in **My sessions**. | Check the global cleanup retention period and whether the scheduled task has run. |
| The guest view remains after an automatic login. | Check the setting for the additional redirect. If it is disabled, open another page or refresh the current page. |
