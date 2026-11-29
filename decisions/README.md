# Decisions

Architecture decision records (ADRs): one short file per decision that is expensive to reverse. Copy [0000-template.md](0000-template.md), take the next number, and open a pull request. Superseded records stay, marked with the record that replaced them.

| # | Decision | Status |
| --- | --- | --- |
| [0001](0001-flutter-for-the-app.md) | Flutter for the mobile app | Accepted |
| [0002](0002-licence-per-repository.md) | One repository per licence boundary | Accepted |
| [0003](0003-parsers-as-a-separate-package.md) | Parser packs as a separate Dart package | Accepted |
| [0004](0004-eu-hosting-and-email-sign-in.md) | EU hosting and email sign-in | Accepted |
| [0005](0005-pin-certificate-authorities.md) | Pin certificate authorities, not keys | Accepted |
| [0006](0006-fdroid-build-without-prebuilt-libraries.md) | F-Droid build without prebuilt libraries | Accepted |
| [0007](0007-statement-engine-in-dart.md) | Statement engine in Dart | Accepted |
| [0008](0008-dev-branch-and-release-please.md) | dev branch and release-please | Accepted |
| [0009](0009-base-currency.md) | Base currency, converted on read | Accepted; rates by day in 0014 |
| [0010](0010-dates-in-the-users-timezone.md) | Dates in the user's timezone | Accepted |
| [0011](0011-iphone-app.md) | The iPhone app | Accepted |
| [0012](0012-message-reader.md) | A message reader for unmatched messages | Accepted |
| [0013](0013-review-only-accounts.md) | Review-only accounts | Accepted |
| [0014](0014-rates-of-the-day.md) | Each amount at the rates of its day | Accepted |
| [0015](0015-gifts-not-a-paywall.md) | Gifts, not a paywall | Accepted |
| [0016](0016-spaces-kept-apart.md) | Spaces are kept apart, and people control them | Accepted; editing transactions amended by 0036 |
| [0017](0017-ask-on-the-phone.md) | Ask: questions answered on the phone by two tiny models | Accepted |
| [0018](0018-double-entry-journal.md) | A double-entry journal is the source of truth for money | Accepted; amended by 0036 |
| [0019](0019-on-device-ml-without-google.md) | On-device ML without Google: one runtime for Play and F-Droid | Accepted |
| [0020](0020-rayo-our-own-inference-engine.md) | rayo: our own inference engine in C89 replaces TFLite | Accepted |
| [0021](0021-small-language-models-on-rayo.md) | Small language models on rayo, on the CPU | Proposed |
| [0022](0022-own-ask-language-model.md) | Our own language model for Ask: queries, not amounts | Proposed |
| [0023](0023-ml-on-pytorch.md) | pesaclarity-ml on PyTorch, without TensorFlow | Accepted |
| [0024](0024-counting-installs-and-crash-reports.md) | Counting installs and crash reports without tracking | Accepted; admin sign-in amended by 0025 |
| [0025](0025-admin-sign-in-password-and-second-factor.md) | Admin sign-in: a password and a second factor | Accepted |
| [0026](0026-mpesa-family-of-accounts.md) | M-Pesa as a family of accounts | Accepted |
| [0027](0027-money-between-spaces.md) | Money on one account that belongs to another space | Accepted |
| [0028](0028-savings-apps.md) | Savings apps such as Chumz | Accepted |
| [0029](0029-firefly-iii-sync.md) | Sending transactions to the person's own Firefly III | Accepted |
| [0030](0030-one-rule-against-double-entries.md) | One rule that stops double entries for every account | Accepted |
| [0031](0031-group-budgets.md) | Group budgets: one Household space on several phones | Accepted |
| [0032](0032-annual-licence.md) | Premium features with an annual licence | Proposed |
| [0033](0033-group-sync-server-on-celld.md) | Group sync server on celld | Accepted; hosting replaced by 0035 |
| [0034](0034-privacy-first-web-statement-analyser.md) | Privacy-first web statement analyser | Accepted |
| [0035](0035-group-sync-through-the-backend.md) | Group sync through the backend, not a separate server | Accepted; what the server sees amended by 0037 |
| [0036](0036-edit-delete-and-hide-transactions.md) | Editing, deleting and hiding transactions | Accepted |
| [0037](0037-group-sync-batches-sealed-whole.md) | Group sync batches sealed whole: no size or header for the server | Accepted |
| [0038](0038-group-sync-quotas.md) | Quotas for group sync: spaces per licence, what a space stores, members who never pull | Accepted |
