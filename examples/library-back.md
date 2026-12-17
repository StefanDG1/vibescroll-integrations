# Regression test for Back in the Library

**Expected result** — the first frame after Back still shows the previous list, even if the network response is delayed.

## Reproduce the check

1. Open the Posts view in a test workspace with two synthetic posts, “First” and “Second”.
2. Confirm both appear. Delay the next navigation response using a test network fixture.
3. Go Home, then go Back while the response is pending.
4. Before releasing the response, check the first frame. Both titles should still be visible. A blank list, empty state or placeholder fails the check.
5. Release the response and verify the same two posts. Repeat with no delay as a control.

The public example describes the behavior of the automated regression test. The internal fixture and test runner stay private. Use synthetic data for recordings and reports.
