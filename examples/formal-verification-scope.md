# Worked example: a finite certificate is not an asymptotic theorem

This is a fully synthetic example. No proof-assistant execution is claimed.

**Manuscript claim.** The error obeys `e(n) ≤ 1/n` for every integer resolution `n ≥ 1`.

**Illustrative certificate statement.** The displayed theorem only asserts `e(n) ≤ 1/n` for `1 ≤ n ≤ 100`. The example defines `e(n) = max(1/(2n), 1/100)` for all positive integers `n`.

**Independent check.** For `n ≤ 100`, each term in the maximum is at most `1/n`. For `n = 101`, the error is at least `1/100 > 1/101`. In fact, the error tends to `1/100`, not zero.

**Finding and resolution.** The finite certificate could be entirely correct while the headline conclusion is false. Preserve the verified finite-range inequality. If the manuscript keeps an asymptotic result, it must state that the error saturates and update the interpretation. No further finite sweep can validate the original universal bound.
