# 0036. Editing, deleting and hiding transactions

Date: 2026-11-29 · Status: Accepted · Amends [0018](0018-double-entry-journal.md) and [0016](0016-spaces-kept-apart.md)

The owner approved the proposal and its screens on 29 November 2026, with the decisions listed under Owner's decisions.

## Context

0018 and 0016 say transactions are never edited: a change is a recategorisation, a move to another space, or a reversal in the journal. That rule protects what messages and statements say. It also left people stuck with their own mistakes: a cash payment typed as 5,000 for 500 could only be balanced out with a correction, and a team dinner the office paid back, read from M-Pesa, counted as the person's own spending in every total.

Two kinds of row need different answers:

- **Rows the person typed in.** Nothing else says what they were. The person is the source, so the person can change or remove them.
- **Rows read from a message or a statement.** The message is the source document. Its amount and date are what the bank or M-Pesa says, and they stay. What the person can say is that the money is not theirs to count: it still moved through their account.

About fifteen places in the app store a row as typed in (`manual`), and most of them are the app writing a side or a record of something else: the cash side of an agent withdrawal, the side written on cash for money the person said went there, a savings app's or a SACCO's mirror of a payment, a balance correction, money between spaces, and a business's sale or record. Those must stay out of reach, or the other side would no longer match.

## Decision

**A transaction typed in by hand can be edited and deleted. One read from a message or a statement keeps its amount and date, and can be hidden from totals.** One rule decides which a row is, from columns it already has.

1. **Typed in by hand**: from Activity's +, or Add what's missing on a balance gap (a Fuliza repayment added there included), also when matched as an own transfer. Its sheet says "Added by hand" and has Edit and Delete under the amount. Edit opens the add form filled in ("Edit transaction", Save changes). Delete asks with the app's delete dialog ("Delete Mama Mboga?", Keep / Delete), names a loan made from it, then shows "Deleted Mama Mboga." with Undo for 10 seconds.
2. **Read from a message or a statement**: the inbox scan, iPhone Shortcuts, pasted messages, statement imports, and messages the person checked in the Review inbox. The sheet says "From M-Pesa's message, so its amount and date stay as the message says." (or the statement), and offers **Hide from totals**. Category, payee and tags stay editable as before; Remove the copy for a double stays.
3. **Hidden from totals**: the row stays in Activity as "Hidden from totals · M-Pesa", its amount in the grey own transfers use; Activity's type menu gains "Hidden from totals"; its sheet says "Hidden from totals. It still counts in M-Pesa's balance, as the message says." and offers **Count in totals again**. A note with Undo follows hiding and counting again.
4. **Neither, changed through what they follow**: the cash side of an agent withdrawal or deposit, the side written on cash (or another account that gets no messages) for money the person said moved there, savings-app and SACCO entries and interest, balance corrections (Undo this correction stays), money between spaces (switching back stays), and a business's entries (Sell, invoices, Bought, Got paid, Paid, Close the day), whose sheet says they change through their sale or record. Editing business entries comes later.

### The rule

`rowOrigin` decides from existing columns, in this order: a correction; one side of money between spaces (a link, another space, or an account that holds another space's money); on a savings app or a SACCO, or an entry on one; behind a sale, a quick record or Close the day; a side written on an account that gets no messages; the cash side of an agent withdrawal or deposit; in a shared space, someone else's row that the space's rule keeps from this member; otherwise a message, a statement, or typed in by hand. A test runs it against every writer that stores a row as typed in.

### How the books stay right

- **The journal still never edits.** An edited or deleted row marks its account, as every change does; the journal posts a reversal and, for an edit, a new entry. Debits still equal credits.
- **Own transfers.** Delete leaves the other side on its own, as Remove the copy does. An edit to the amount, date, account or direction unmatches it (without declining the pair) and runs matching again. A savings-app or SACCO mirror, and a side written on cash, follow through the existing link functions, and go with a deleted row. All in the same database transaction as the edit.
- **Lending and debts.** A loan made with I lent this, or a family debt, copied the row's amount and date: an edit updates what still matches, a delete takes it back as Unlink does, and the delete dialog names it.
- **Tags** stay on edit, go on delete and come back with Undo. **Categories**: renaming a hand row clears its predicted category so it is predicted again; a category the person set stays. **Firefly III**: the existing triggers queue the update or the delete. **Exports** show the row as it is now.
- **Hidden from totals.** The row stays in its account's balance. In the journal its other side moves from its category to a new **Left out of totals** account, as a balance correction posts to Balance corrections. It is left out of Home, Activity's week, Insights, Plan's actuals and paid lines, budget alerts, Ask, tax and business reports, the income pattern and subscription suggestions, its fee too; it still counts in balances, net worth, On hand, the balance check and Firefly III's balances. It is done once, in the role rules every total reads. Hiding is not offered on own transfers or on rows linked to a loan, debt or goal. Hiding counts as one of the person's own changes, so reading messages again leaves the row alone, and the row keeps its message hash so a scan adds nothing. Exports keep hidden rows, with a "Hidden from totals" column.
- **Deleted hand rows** have no message, so nothing brings them back by itself. Restoring one from Recently deleted puts back the same id, tags and links.
- **Shared spaces.** Edits and deletes already sync as field changes and removals, with approval lines and Space history. The row's source and hidden mark sync too, so the rule gives the same answer on every phone.

## Owner's decisions (2026-11-29)

1. Rows checked in the Review inbox are locked like messages: hide only.
2. A deleted row gets the Undo note (10 seconds, set explicitly) and also 30 days in **Recently deleted**, next to the Recently deleted for spaces in Profile › Spaces.
3. A hidden row stays in the account's balance and in the balance check against the bank's messages.
4. Hiding a shared row hides it for everyone, under the space's existing "Someone else's transactions" rule.
5. Rows in a closed month can be edited; that month's frozen plan numbers stay as they were.

## Consequences

- 0018's "Append-only" still holds for the journal; what changes is the sentence that "transactions are never edited": a row typed in by hand can be. 0016's sentence on transactions reads the same way.
- The product spec says what can be edited, deleted and hidden.
- A new column marks a hidden row, with a schema change and its migration; a new journal account, Left out of totals; a new table keeps deleted rows for 30 days.
- Members of a shared space on an older version do not know the hidden mark or the source. Until they update, a hidden row counts in their totals, and another member's message reads as typed in on their phone. This is a stated risk, not a block.
- Editing a business's sales and records is left for later; their sheets say where they change.

## Alternatives considered

1. **Keep the rule and offer only corrections.** Leaves a typo in the totals as two rows, a wrong one and its correction, and gives nothing for money that was not the person's.
2. **Let every row be edited.** A message's amount and date would no longer match the message, the balance check would fail, and reading messages again would bring the original back.
3. **Delete rows read from messages.** The account's balance would no longer add up, and the next scan would add the row again. Hiding keeps both right.
