# Before a bot touches money

## Access

- [ ] The bot starts with read-only access or exported copies
- [ ] It has its own key, separate from other agents
- [ ] It can't place an order, send a refund or change a price without you. Open its account and check
- [ ] You removed customer data the task doesn't need

## Limits

- [ ] Budget per task, daily limit and retry limit are set in the account, not only in the prompt
- [ ] A missing number is marked `UNKNOWN`, never zero
- [ ] Every action is recorded

## Always needs your approval

- [ ] Payments and supplier orders
- [ ] Refunds and customer messages
- [ ] Prices, bids and ad budgets
- [ ] Anything that gets deleted

An approval covers one amount, quantity, destination and set of terms. A revised quote needs a new one.

## Test on 20 old cases

Include a missing order number, a duplicate request, a partial shipment and a case two people would handle differently. Run the bot next to your current process, without sending or changing anything.

Then compare the cost per correctly completed case:

```
(agent cost + your review time + time spent fixing mistakes) / cases done correctly
```

## Pilot sheet

```
Done when:   a record in the relevant system confirms the customer outcome.
Hand off:    when [specific exception] occurs. Route it to [person or queue].
Pause if:    a high-impact error occurs, like a duplicate refund.
Expand only: if cost per correct case drops without longer waits or more serious errors.
```
