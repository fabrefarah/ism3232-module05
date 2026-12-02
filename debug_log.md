# debug_log.md
# Author: Farah

## Bug 1

**Error type**: `KeyError: 'amount'`

**File and line**: `week8_buggy.py`, line 13 (`total += rec['amount']`)

**What the error means**:Python tried to access the dictionary key `amount`, but the first record used `amout` instead. The key names did not match.

**How I fixed it:**I added a debug print statement inside `get_total()` to display each record. The output showed that Taylor's record contained `amout` instead of `amount`. I corrected the spelling and removed the debug print statement.
## Bug 2
**Error type**: TypeError
**File and line**: week8_buggy.py, line 16
**What the error means**: Python tried to compare an integer
with a string because '1000' was written with quotation marks
**How I fixed it**
I ran pytest -v tests/test_week8.py to check my functions. All five tests passed.
# After Fixing Both Bugs
test_get_total_correct — PASSED

test_is_over_limit_true — PASSED

test_is_over_limit_false — PASSED

test_is_over_limit_boundary — PASSED

test_format_summary — PASSED
**Did pytest pass?** YES

## AI Literacy Reflection
**Did I use AI?** YES
**What AI explained**: For the second bug I wasn't sure of what the error could be, so AI explainded the difference when a number has '  '.
**What I changed myself**: I found the first error in amount being spelled incorrectly.
**Can I explain every fixed line?** Yes

## What I Learned
I learned how to find bugs using these codes so I can better write better functions and codes and find the mistakes I might've made. I also am having a better understanding on these tests and how to better prepare for errors occuring.