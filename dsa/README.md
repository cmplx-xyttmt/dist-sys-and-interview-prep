# DSA notes

One file per problem, named by LeetCode slug (matches `DSA_GROUPS` in
`roadmap.html`). Each note is terse: problem, pattern, the missed insight,
whether a re-solve is owed and its focus. Update the row here and the note after every re-solve.

Before the 1-D Dynamic Programming group, read
[Arithmetic Slices](./arithmetic-slices.md): counting by where a thing *ends* rather than
where it starts, and the charging argument for an amortized O(n) scan.

Before the Binary Search group, read
[Kth Smallest Element in a Sorted Matrix](./kth-smallest-element-in-a-sorted-matrix.md):
it holds the monotone-predicate template (F...FT...T, two known sentinels, pick which
end you return) rather than the find-the-element form.

| Problem | Pattern | Solved | Re-solve |
|---|---|---|---|
| [Group Anagrams](./group-anagrams.md) | canonical key | 2026-09-05 | owed (code), paused |
| [Top K Frequent Elements](./top-k-frequent-elements.md) | count, then select | 2026-09-05 | with the Heap / Priority Queue group |
| [Encode and Decode Strings](./encode-and-decode-strings.md) | length-prefix framing | 2026-09-06 | owed (talk-through), paused |
| [Product of Array Except Self](./product-of-array-except-self.md) | prefix/suffix | 2026-09-06 | owed (code), paused |
| [Valid Sudoku](./valid-sudoku.md) | hash sets per constraint | 2026-09-08 | dropped |
| [Longest Consecutive Sequence](./longest-consecutive-sequence.md) | set + start-of-run test | 2026-09-08 | owed (code), paused |
| [Valid Palindrome](./valid-palindrome.md) | two pointers | 2026-09-09 | owed (talk-through), paused |
| [Two Sum II](./two-sum-ii-input-array-is-sorted.md) | two pointers, sorted | 2026-09-10 | owed (talk-through), paused |
| [3Sum](./3sum.md) | sort + fix one + two pointers | 2026-09-11 | owed (code), paused |
| [Container With Most Water](./container-with-most-water.md) | two pointers, elimination | 2026-09-11 | owed (code) |
| [Trapping Rain Water](./trapping-rain-water.md) | prefix/suffix max, two pointers | 2026-09-13, re-solved 2026-09-23 | owed (code) |
| [Best Time to Buy and Sell Stock](./best-time-to-buy-and-sell-stock.md) | running min | 2026-09-13 | dropped |
| [Longest Substring Without Repeating Characters](./longest-substring-without-repeating-characters.md) | sliding window + set | 2026-09-15 | owed (talk-through), paused |
| [Longest Repeating Character Replacement](./longest-repeating-character-replacement.md) | sliding window + 26 counts | 2026-09-20 | owed (code) |
| [Permutation in String](./permutation-in-string.md) | fixed-size sliding window + 26 counts | 2026-09-21 | owed (talk-through), paused |
| [Minimum Window Substring](./minimum-window-substring.md) | sliding window, shrink while valid | 2026-09-25 | owed (code) |
| [Sliding Window Maximum](./sliding-window-maximum.md) | fixed window max, monotonic deque | 2026-09-26, re-solved 2026-10-09 | owed (code, index-based) |
| [Valid Parentheses](./valid-parentheses.md) | stack of unmatched openers | 2026-10-09 | none (clean) |
| [Min Stack](./min-stack.md) | second stack of running minimums | 2026-10-10 | none (clean) |
| [Evaluate Reverse Polish Notation](./evaluate-reverse-polish-notation.md) | operand stack | 2026-10-11 | none (clean) |
| [Generate Parentheses](./generate-parentheses.md) | backtracking, two counts (pending; passed by enumerate-and-filter) | 2026-10-13 | owed (code) |
| [Daily Temperatures](./daily-temperatures.md) | monotonic stack | 2026-10-14 | none (clean) |
| [Car Fleet](./car-fleet.md) | sort by position, sweep with the fleet leader | 2026-10-17 | none (clean) |
| [Largest Rectangle in Histogram](./largest-rectangle-in-histogram.md) | nearest shorter bar each side, monotonic stack | 2026-10-24, second submission | owed (code, one-pass) |
| [Binary Search](./binary-search.md) | boundary template, sentinels at -1 and n | 2026-10-25 | none (clean) |
| [Search a 2D Matrix](./search-a-2d-matrix.md) | flatten row-major, boundary template | 2026-10-26, second version | none |
| [Koko Eating Bananas](./koko-eating-bananas.md) | binary search on the answer, monotone predicate | 2026-10-28 | none (clean) |
| [Find Minimum in Rotated Sorted Array](./find-minimum-in-rotated-sorted-array.md) | boundary template, compare with a fixed end | 2026-11-26, one hint, re-solved 2026-12-02 | none (re-solve passed cold) |
| [Search in Rotated Sorted Array](./search-in-rotated-sorted-array.md) | find min, pick the run, second boundary search | 2026-11-30 | none (clean); single-search version optional |
| [Time Based Key-Value Store](./time-based-key-value-store.md) | per-key sorted versions, last `<= t` | 2026-12-02 | none (clean) |
| [Kth Smallest Element in a Sorted Matrix](./kth-smallest-element-in-a-sorted-matrix.md) (extra, from Repovive) | binary search on the answer + count predicate | 2026-09-24, with hints | owed (O(n) staircase count required), paused |
| [Arithmetic Slices](./arithmetic-slices.md) (extra, from Repovive) | cached maximal run; per-end counting | 2026-10-22, unaided | none (clean); holds the charging-argument frame |
| [Sum of Square Numbers](./sum-of-square-numbers.md) (extra) | two pointers over pairs of squares; Fermat's two-square theorem | 2026-10-22, unaided | owed (code, all three versions) |

**Re-solves have no dates (2026-10-25, Isaac's call).** The dates kept passing unmet, so
the table now says only whether a re-solve is owed and what it should focus on. Something else
should schedule them, maybe acu-primer or the acu2brain tracker; that's an open question
logged in `~/Projects/WEEK.md` (Acubrain entry, Oct 25). Until that
exists, an owed re-solve is done whenever there's room, and each note's "Next re-solve"
line keeps its focus. The two policy paragraphs below are history.

**Re-solves paused (2026-10-09, Isaac's call).** They were taking the DSA slot away from new
problems. Everything is "paused" except the five that needed a hint or more than one attempt
on the first solve (Container With Most Water, Trapping Rain Water, Character Replacement,
Minimum Window Substring, Sliding Window Maximum); those keep their dates. The rest come back
later, ideally surfaced by the acu2brain tracker on a spaced cadence rather than by this table.

**Re-solve policy (set 2026-09-26, Isaac's call).** The full list was overdue and
would have blocked new problems for a week, so it is split three ways. **Code** a
re-solve again only when a hint was needed, it took more than one attempt, or the
missed insight was in the algorithm; one a day next to the new problem; spacing one
week, then three, then done unless it fails. **Talk-through** (no code, ~5 min: say
the pattern, the invariant, the complexity, tick it) when the miss was narration, an
API detail, or cleanliness; the five booked for 2026-09-27 clear in one sitting.
**Dropped** when the first solve was clean with nothing to learn. Top K Frequent
Elements waits for the Heap / Priority Queue group, since the gap was the heap and
bucket versions. Long-term home for this schedule: the spaced-repetition side of
acu-2brain-cc, which is why the notes keep their fields (date, result, focus).

**Re-read, 2026-09-26 (rested):** the "Missed insight" section of [Minimum Window Substring](./minimum-window-substring.md), the rule for which pointer leads a sliding window. Then say it back in one sentence before the Longest Substring talk-through on 2026-09-27.
