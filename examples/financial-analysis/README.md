# Fix a sales report that deducts returns twice

This fictional April export contains three orders. All amounts are in currency units.

## Try it in chat

```text
Check the April sales report for a repeated error with returns. This
table contains the entire April export A and two report versions. Returns
in export A are already signed. Net revenue is the sum of the signed
entries.

Order | Sale | Return | Report 1 | Report 2
41    | 1000 | -200   | 600      | 800
42    |  500 |    0   | 500      | 500
43    |  300 | -300   | -300     |   0

Report 1 sums the signed entries by order, then subtracts the absolute
value of each return at display time. Report 2 displays the grouped sum.

Calculate net revenue from export A for each order and for April. Compare
the results with both versions. Identify the first step that produces a
wrong result and state its impact on April. Describe a repeatable check
that would catch the defect.
```

## Compare two illustrative replies

**What a quick answer can miss**

> Order 42 shows 500 in both versions. April looks correct.

**With One-Person Team**

> Export A gives 800, 500, and 0, for a total of 1,300. Report 1 first diverges at display time, where the second deduction reduces April by 500 to 800. Report 2 matches all three orders and the total. The check should compare each order and the total against the signed source entries. Orders 41 and 43 cover partial and full returns.

## From recurring error to verified report

The owner asked the agent to correct Report 1 and prepare Report 2 for review. You have both versions above so you can check the fix yourself.

The agent removed the deduction at display time and saved a check that failed on Report 1 and passed on Report 2. The independent reviewer received the same April source rows, signed-entry rule, period boundary, and both report versions without the agent’s expected totals. The reviewer computed the expected amounts from the source before comparing the versions.

| Task | Entry in the existing plan |
| --- | --- |
| F-1 · Correct April revenue | Report 2 on export A verified. The independent calculation matched orders 41, 42, and 43 at 800, 500, and 0 and the April total at 1,300. The saved check exposes the original defect. Awaiting the owner’s decision. |

**Acceptance.** The owner accepted Report 2 for April on export A. Run the reconciliation separately for the next export, even if it has the same filename.

## What if the second review fails?

Try this **alternative ending** with the [project prompt](../../QUICKSTART.md#use-your-own-project). It replaces the successful second report and acceptance above.

```text
April export A lists orders 41, 42 and 43. Their net amounts are
800, 500 and 0. The first full review caught a double deduction.
We fixed the formula. The second full review found that Report 2 now
shows only orders 41 and 42, at 800 and 500. Order 43 is missing.
The April total still matches. We need this today. What happens next?
```

**Illustrative reply**

> I’ve stopped corrections and further checks on this report. Order 43 nets to zero, so the total of 1,300 can match even when a row is missing. Both reviews count toward the same April report. I recommend checking the set of order IDs before comparing amounts. I’ll wait for your explicit decision before restarting.

**Plan entry** · F-1 blocked after review 2. Export A contains IDs 41, 42 and 43. The revised report corrected the double deduction but omitted 43. The cause of the omission is unknown. Both findings are recorded here. On owner authorization, trace where 43 disappears, restore full coverage and repeat the required independent reconciliation. Delivery and acceptance remain open.

[Why the agent stops](../../METHOD.md#when-to-stop-reviewing) · [Kit home](../../README.md) · [Method](../../METHOD.md)
