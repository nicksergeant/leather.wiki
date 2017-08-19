This document details the ideas I've had for how a new account could be created.

When a user creates a new "Account" after creating a Leather login, I've been imagining three paths for creating that account:

1. Manual account
2. Plaid-linked account with full transaction history
3. Plaid-linked account with only future imported transactions

For a manual account, the user simply gives the account a `name`, `starting_balance`, and `type` (checking, savings, etc -- though we should keep these the same as account types from Plaid).