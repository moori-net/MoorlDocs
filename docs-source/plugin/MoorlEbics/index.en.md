# Bank reconciliation with EBICS and FinTS 2.7.0

Install on a clean Shopware 6.7.15+ system with MoorlFoundation 1.7.117+. There is no upgrade or data import from earlier releases. Keep separate backups. Build Administration and Storefront and run scheduled tasks and queue workers. Keep `var/moorl-ebics-private` private, persistent, shared between workers and backed up with the database.

1. Open **Orders → Bank reconciliation**. Create a bank account and enter the currency, IBAN and holder. For direct debits also enter BIC and creditor ID. Only grant access to users responsible for all channels on the account. Configuration access covers all accounts.
2. Add one or both connections. Use HTTPS bank endpoints and restrict outbound traffic to your banks. For EBICS 3.0 create keys, send INI and HIA, submit the bank letter, retrieve HPB and independently verify both SHA-256 fingerprints before requesting permissions. For FinTS enter a registered product ID, bank code, credentials, TAN mode and optional medium. The bank must support HKCAZ.
3. Create a feed with an explicit start date. The first is primary, additional feeds provide comparison evidence. Fetch the first statement and review Imports for errors or TAN prompts. For app approvals leave the TAN empty. Each run covers at most 31 days. Repeat until current. Enable hourly retrieval only after verification.
4. Connect a sales channel and payment method to the account in Routing. Test the flows before using the connection in production.

Partial payments accumulate. A manual assignment requires preview, a reason and explicit confirmation. Assignments are permanent and entries cannot be deleted. Review possible returned direct debits and unresolved entries in Cases. Unrelated entries may be marked manually, by account IBAN rules or after a configurable number of days since import. Zero disables expiry.

Excess payments generate repayment suggestions. You can also propose purchase refunds for assigned credits. **Make every repayment in your bank yourself** using the indicated RP reference and verified recipient. Only matching booked debits settle the balance. Excess repayments leave a paid purchase paid.

Enable collection explicitly for a supported connection and use a dedicated payment method. The limit is exclusive, zero means unlimited. Use a new one-off CORE mandate at checkout. Notify the payer yourself of the exact amount and due date and record proof at least 14 days in advance. The collection task submits automatically three banking days before the due date between 08:00 and 12:00 local account time. Verify the bank's deadlines and approve challenges in Direct debits. A changed amount requires a new notice. An uncertain submission remains blocked. Only booked credit confirms collection.
