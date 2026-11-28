# Cadence Glossary

The canonical language for money leaving and returning to Cadence: purchases, refunds, and what instructors earn. Every email, screen, and code comment uses these terms. `Code:` lines map a term to its identifier where one exists.

## Purchases

**Student**:
A user who buys or takes a course.
_Avoid_: Learner, buyer
_Code_: `UserRole.Student`

**Purchase**:
One payment by a **Student** for a course, covering one or more **Seats**.
_Avoid_: Order, sale (in student-facing copy)
_Code_: `purchases` table

**Seat**:
One person's access to a course, granted by a **Purchase**. A team **Purchase** holds several.
_Avoid_: Coupon, license, code
_Code_: `coupons` table

**Claimed seat**:
A **Seat** that a team member has redeemed. A **Claimed seat** blocks a **Refund request** on its **Purchase**.
_Avoid_: Redeemed coupon, used seat
_Code_: `coupons.redeemedByUserId` is set

## PPP

**PPP tier**:
One of four price bands (full price, 30%, 50%, 70% off) that a country falls into.
_Code_: `PPP_TIERS` in `app/lib/ppp.ts`

**PPP discount**:
The price reduction a **Purchase** gets from its **PPP tier**. A **PPP discount** ties the **Purchase** to the country it was made in.
_Avoid_: Parity discount, Purchasing Power Parity discount (spell out once at most)
_Code_: `pppEnabled`, `purchases.country`

## Refunds

**Refund request**:
A **Student**'s request for their money back on a whole **Purchase**, including all its **Seats**. Raising a **Refund request** changes nothing about the **Purchase** until it is **Resolved**.
_Avoid_: Reversal, chargeback, cancellation, "cancel my purchase"
_Code_: `refunds` table

**Requested**:
The state of a **Refund request** that has not been **Resolved**.
_Avoid_: Pending, open, raised, waiting on us, in progress
_Code_: `RefundStatus.Requested`

**Approved**:
The final state of a **Refund request** that an admin accepted. Approval issues the **Refund**, ends access to the course, and voids every unclaimed **Seat** on the **Purchase**.
_Avoid_: Done, processed, completed, reversed
_Code_: `RefundStatus.Approved`

**Declined**:
The final state of a **Refund request** that an admin rejected. A **Purchase** with a **Declined** request cannot have another **Refund request**.
_Avoid_: Rejected, denied, done
_Code_: `RefundStatus.Declined`

**Resolve**:
An admin's act of moving a **Refund request** from **Requested** to **Approved** or **Declined**. Only the `admin` role can resolve; instructors cannot.
_Avoid_: Process, handle, review (as the verb for the decision)
_Code_: `refunds.resolvedAt`, `refunds.resolvedByUserId`

**Refund**:
The money returned to the **Student** when a **Refund request** is **Approved**. A **Refund** exists only after approval; before that there is only a **Refund request**.
_Avoid_: Reversal, chargeback, credit

**Refund amount**:
The money a **Refund** returns, always the **Purchase**'s full amount paid across all its **Seats**.
_Avoid_: Refundable amount, "the amount you paid" when it is not that
_Code_: `purchases.amountPaid`; stored on approval as `refunds.amountRefunded`

**Refund window**:
The 14 calendar days from the **Purchase** date during which a **Refund request** can be raised.
_Avoid_: Cancel window, cancellation period
_Code_: `REFUND_WINDOW_DAYS`

**Refund eligibility**:
Whether a **Purchase** can receive a **Refund request**. Every rule must hold: inside the **Refund window**, no **Claimed seat**, under 2 hours watched, under 50% of lessons completed, and no earlier **Refund request** that is **Requested** or **Declined**.
_Avoid_: Cancellation offer, cancellable

## Earnings

**Gross revenue**:
What **Students** paid, minus the **Refund amount** of every **Approved** **Refund request**.
_Avoid_: Sales, total revenue

**Platform fee**:
Cadence's 20% share of **Gross revenue**. Because it is taken from **Gross revenue**, Cadence also gives back its share of each **Refund**.
_Avoid_: Commission, cut (in copy)
_Code_: `PLATFORM_FEE_RATE`

**Net earnings**:
What the instructor keeps: **Gross revenue** minus the **Platform fee**. **Requested** refund requests do not affect it, and instructors never see them; instructors see only **Approved** ones, as refunds.
_Avoid_: Payout, profit, pending earnings

## Out of scope

**Chargeback**:
A dispute a cardholder raises through their bank to force a payment back. Cadence does not model chargebacks. Never use this word for a **Refund request**.

**Reversal**:
Not a Cadence term. Use **Refund request** or **Refund**.
