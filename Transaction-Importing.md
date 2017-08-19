This page details some of the functional requirements for handling imported transactions.

When we receive a webhook with transactions from Plaid, we should store each one as a `Plaid.Transaction` that belongs to the appropriate `Plaid.Account`. From there, we'll figure out which `Account` the `Plaid.Account` is linked to, and if there is one, we'd create a new `Transaction` with a foreign-key to that `Plaid.Transaction`.

Initially with this re-write I was planning on cloning `Plaid.Transaction` to `Transaction`, but we'd lose any future updates to that transaction (like when a restaurant pre-charge settles with the tip a few days later, Plaid will update the amount on that transaction).

Transaction importing from Plaid requires some processing. There's three layers of processing I think we want to start with:

1. Duplicate transaction detection

Sometimes Plaid will accidentally send duplicate transactions. We want to weed them out if the transaction has the exact same title, date, and amount. By "weed them out" I think we want to This will occasionally result in a few false-positive detections, but in my year of monitoring Plaid imports, I don't think it happened once for me. Since we're storing every `Plaid.Transaction` anyway, we could have an indicator in the transaction list / detail that there were "duplicates detected" but I'm not sure it happens enough for that to be valuable.

