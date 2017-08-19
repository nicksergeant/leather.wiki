This page details some of the functional requirements for handling imported transactions.

Transaction importing from Plaid requires some processing. There's three layers of processing I think we want to start with:

1. Duplicate transaction detection

Sometimes Plaid will accidentally send duplicate transactions. We want to weed them out if the transaction has the exact same title, date, and amount. This will occasionally result in a few false-positive detections, but in my year of monitoring Plaid imports, I don't think it happened once for me. Since we're storing every `Plaid.Transaction` anyway, we could have an indicator in the transaction list / detail that there were "duplicates detected" but I'm not sure it happens enough for that to be valuable.

