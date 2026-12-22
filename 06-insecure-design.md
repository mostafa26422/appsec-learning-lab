# A06:2025 Insecure Design

[Back to the index](README.md) | [OWASP reference](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/)

## What it is

The feature works as designed, and the design is the problem. No missing line of code would fix it,
because the flaw is in the flow: a checkout that trusts the price the client sends, a coupon that
can be reused, a refund that does not check whether the order was ever paid, a password reset that
lets you reset someone else's account because the security question is public.

This is the category that shows why security is not a scanning job. Tools find injection. Nobody
scans for "the business rule was never enforced".

## Where to practise it

- **Juice Shop**: the basket and checkout flow. Try a negative quantity. Look at what the client
  sends about price and what the server accepts.
- **DVWA**: not useful here. It is a set of single-module demos.

## Exercise

1. Start the lab and register an account.
2. Add a product to the basket. In DevTools, change the quantity to a negative number and send the
   request. Watch what the total does.
3. Try the same idea on price: if the request carries a price, change it and see whether the server
   trusts it.
4. Look at the coupon or discount flow. Can the same code be applied twice? Is the discount
   calculated on the server?
5. For each behaviour you find, write the business rule that should have been enforced, and where
   in the flow it should be checked.
6. Write a short threat model for the checkout: who wants to abuse it, and what would they try.

## What the fix looks like

- Enforce every business rule on the server, and never trust a value the client can set: price,
  quantity, discount, owner, role.
- Recalculate totals server side from stored product data.
- Make state transitions explicit: an order goes from created to paid to fulfilled, and a refund is
  only valid from paid.
- Rate limit and validate at the boundary, then model abuse cases as tests.
- Threat modelling at design time, before the code exists.

## What I actually did

Not run yet. This section will hold the manipulated request, the resulting total, and the rule that
was missing.
