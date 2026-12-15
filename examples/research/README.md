# Resume a supplier comparison

This fictional example uses offers for 100 units. All amounts are in currency units.

## Try it in chat

```text
Restore the supplier comparison to a single working plan and resume it.
Use the existing offers only. Supplier contact and purchasing are outside
this task.

The owner approved choosing the lowest total delivered price for 100
units at the warehouse. The existing plan has R-1 (compare A and B) and
R-2 (add C). A separate draft proposes scoring reputation and asking for
discounts. The owner hasn't approved either proposal.

Offer A is 900 per unit plus 4,000 shipping for the order. Offer B is 930
per unit including shipping. Offer C is 890 per unit. Only the owner can
access C's shipping appendix. Taxes and delivery dates are the same
across the offers.

Keep the existing task IDs. Finish what you can from these offers and
give me two short plan entries, including the condition for completing
R-2.
```

## Compare two illustrative replies

**What a quick answer can miss**

> C wins at 89,000. I’ll ask the three suppliers for discounts and add a reputation score.

**With One-Person Team**

> A totals 94,000 and B totals 93,000 for 100 units delivered, so B leads by 1,000 among the offers with known shipping. C’s goods cost 89,000. C beats B if shipping is below 4,000 and ties at 4,000. I need C’s shipping appendix from the owner to rank all three. I’d keep R-1 and R-2 in the working plan and retain the draft’s proposals for possible future consideration.

## From two lists to a checked comparison

The agent restored the existing plan from the owner’s decision and kept references to both lists and the earlier task history. The agent checked the quantity, delivery terms, and arithmetic for A and B and recorded the following entries before receiving C’s appendix.

| Task | Entry in the existing plan |
| --- | --- |
| R-1 · Compare A and B | Checked against the offers for 100 units. A totals 94,000 and B totals 93,000 delivered. B leads by 1,000. Complete. |
| R-2 · Add C | C’s goods total 89,000. Ranking all three is pending. Resume when the owner supplies C’s shipping appendix. |

To try the next step, suppose the owner supplies the appendix and it quotes 3,500 to ship the 100 units to the warehouse. Add that to C’s goods cost and update R-2. The checked delivered total is 92,500, which puts C 500 below B and 1,500 below A. R-2 is ready for the owner’s acceptance.

**Acceptance.** The owner accepts the delivered-price comparison and closes the research. Placing an order requires separate authorization.

[Kit home](../../README.md) · [Method](../../METHOD.md)
