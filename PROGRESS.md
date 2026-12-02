# Progress Log

> Two logs, matching the two queues (ROADMAP §5): a one-line **DSA session log** per daily slot, and a **Sunday review** per half-day session headed by its queue position (S1, S2, …). Honest > pretty. After each *real* interview round, add a retro entry immediately.

## Scoreboard

| Metric | Target | Current |
|---|---|---|
| DSA problems solved (Python, timed) | 130+ | 2 (untimed so far) |
| DDIA chapters done (with note) | all | 0 |
| Written system designs | 10+ | 0 |
| Design mocks (verbal, timed) | 6+ | 0 |
| Glomers done — Python | 1–6 | – |
| Glomers done — Go | 1–3 + one of 4/5/6 | – |
| STAR stories drilled | 8 | 0 |
| Kaggle agents course (days done) | 5 | 0 |
| Explorations published | 3+ | 0 |
| Applications out | 15+ | 0 |
| Sunday queue position | S24 (proj. Feb 28, 2027) | next: S0 — Sun Sep 6, 2026 |

## Application pipeline

| Company | Role | Tier (warm-up/target/FAANG) | Stage | Last update | Notes |
|---|---|---|---|---|---|
| | | | | | |

## DSA session log

_One line per daily slot. Time is minutes to a passing solution (or "DNF"). Failed → re-solve date in `dsa/`._

| Date | Problems (pattern) | Time | Result | Re-solve due |
|---|---|---|---|---|
| 2026-09-05 | Group Anagrams (arrays/hashing: canonical key) · Top K Frequent Elements (arrays/hashing: count then select) | untimed | both solved; complexity narration wrong on both (per-word sort is m·n log n; sort is over d distinct, not n); heaps rusty — didn't know the heap or bucket versions | 2026-09-12 |
| 2026-09-06 | Encode and Decode Strings (arrays/hashing: length-prefix framing) | untimed | solved, correct incl. empty-string edge; shadowed builtin `str`; decoder indexing clunky (use `s.index(",", i)` + two named positions) | 2026-09-13 |
| 2026-09-06 | Product of Array Except Self (arrays/hashing: prefix/suffix) | untimed, "a few minutes" to find the idea | solved, O(n) extra; suffix array built reversed so combine indexing got confused; O(1)-extra version done after a hint, with off-by-one offsets (fix: use-then-update ordering) | 2026-09-13 |
| 2026-09-08 | Valid Sudoku (arrays/hashing: sets per constraint) | untimed | solved first try; box key written as corner coords instead of `// 3`; redundant `int()` | 2026-09-22 |
| 2026-09-08 | Longest Consecutive Sequence (arrays/hashing: set + start test) | untimed | solved via reinvented union-find w/ path compression (correct, O(n log n) amortized bound); then a memoized set-walk (O(n), TLE first w/o seen-set); didn't use the start test even after the hint | 2026-09-15 |
| 2026-09-09 | Valid Palindrome (two pointers) | untimed | solved; WA first (`isalpha` vs `isalnum`); loop stop `i == j` lets pointers cross on even lengths (2× comparisons); debug print left in; O(n) extra, in-place version pending | 2026-09-16 |
| 2026-09-10 | Two Sum II (two pointers, sorted) | untimed | solved, O(n) nested-loop variant; `i < j` guard on wrong loop (IndexError without guaranteed solution); first idea was both pointers from 0; wants practice stating invariants in plain English | 2026-09-17 |
| 2026-09-11 | 3Sum (two pointers: sort + fix one) | untimed | solved, O(n²) but i from 0 (every triplet found 3×, deduped via set of tuples + seen_targets); TLE on all zeros first; chased a linear solution first; break-at-first-match bug | 2026-09-18 |
| 2026-09-11 | Container With Most Water (two pointers) | untimed | solved via sort-by-height dominance walk, O(n log n); correct; linear two-pointer version done after a hint (couldn't find the move condition unaided); shadowed `height` param | 2026-09-18 |
| 2026-09-13 | Trapping Rain Water (two pointers / prefix-suffix) | ~1h+ | prefix/suffix version passed; an hour lost on a segment-scan attempt built on the wrong formula (nearest taller vs highest); two-pointer version done after a hint (wouldn't have found it unaided); account-then-move shape forced a `left == right` special case | 2026-09-20 |
| 2026-09-13 | Best Time to Buy and Sell Stock (sliding window: running min) | untimed | solved clean first try; asked what "sliding window" means | 2026-09-27 |
| 2026-09-15 | Longest Substring Without Repeating Characters (sliding window + set) | untimed | solved first try, left-driven window, O(n); used defaultdict(bool) for a set; right-driven shape and last-index jump to learn | 2026-09-22 |
| 2026-09-20 | Longest Repeating Character Replacement (sliding window + 26 counts) | untimed | hint needed to see the window and the 26-slot max; then solved first try, left-driven with add-check-undo; print left in | 2026-09-27 |
| 2026-09-20 | RE-SOLVE Trapping Rain Water (two pointers) | DNF | picked the side by comparing heights instead of running maxes; late-night attempt; self-diagnosed | 2026-09-24 |
| 2026-09-21 | Permutation in String (fixed-size sliding window + 26 counts) | untimed | solved unaided, right-driven with no undo; tracked a left pointer by hand and shrank with `j - i + 2 > n`, a disguised "window is full"; missed that a fixed-size window needs no left pointer | 2026-09-28 |
| 2026-09-23 | RE-SOLVE Trapping Rain Water (two pointers) | untimed | passed unaided, first try; compared running maxes to pick the side (the 09-20 miss); redundant `min` inside the branch whose condition already fixes it | 2026-10-07 |
| 2026-09-25 | Minimum Window Substring (sliding window, shrink while valid) | untimed, 3 attempts | attempt 1 greedy from both ends (paper trace kills it); attempt 2 left-driven, `right` bookkeeping unmanageable, print left in; attempt 3 right-driven passed. Latent bug in all three: `ord(c) - ord('a')` wraps uppercase onto `u..z` slots | 2026-10-02 |
| 2026-09-26 | Sliding Window Maximum (fixed window max, heap + lazy deletion) | untimed | heap + lazy deletion passed unaided, O(n log n), two structures kept in step by hand; then the O(n) monotonic deque after one leading question ("smaller and older elements are dead"), value-based front pop, correct but subtle | 2026-10-03 |
| 2026-10-09 | RE-SOLVE Sliding Window Maximum (monotonic deque) | untimed | passed unaided, first try, from cold; value-based front pop again (index form still untried), left pointer tracked by hand for a fixed-size window | 2026-10-23 |
| 2026-10-09 | Valid Parentheses (stack of unmatched openers) | untimed | clean first try; `not bool(stack)` is `not stack`. Re-solves paused from today except first-fail problems (Isaac's call) | none |
| 2026-10-10 | Min Stack (second stack of running minimums) | untimed | clean first try, sparse form, `>=` on push handles duplicates | none |
| 2026-10-11 | Evaluate Reverse Polish Notation (operand stack) | untimed | clean first try; truncating division done with a ceil/floor branch where `int(a / b)` does it in one | none |
| 2026-10-13 | Generate Parentheses (backtracking) | untimed, 3 attempts | attempt 1 built n from n-1 with three rules, misses `(())(())` at n=4; attempts 2–3 enumerate 4^n masks and filter with a counter, passed (beats 5%); backtracking version pending | 2026-10-27 |
| 2026-10-14 | Daily Temperatures (monotonic stack) | untimed | clean first try, right-to-left scan, unaided; third sighting of the monotonic idea | none |
| 2026-10-17 | Car Fleet (sort by position, sweep with the fleet leader) | untimed | clean first try, unaided; cross-multiplied the time comparison to avoid floats; saw that the stack is one variable | none |
| 2026-10-22 | Arithmetic Slices (cached maximal run; per-end counting) — extra, from Repovive, not the NeetCode queue | untimed | passed unaided, first try, correct on 20k random arrays. Shape was heavier than the problem needs: a cached maximal run per start index with an inner rescan, so the running time needed an amortized argument. He had that argument in words ("those intermediate values won't enter that branch until the end") and asked how to state it formally, which is the gap: index the expensive iterations, bound the gap between consecutive ones, telescope. Cleanups: a local declared as if it were carried state, `end_idx = 0` as a sentinel that is also a real index, the same addition in both branches, a loop bound written as an `if`. Read the Repovive solution for the per-run closed form before finding it himself | none (paused); if resumed, the per-run closed form from scratch |
| 2026-10-22 | Sum of Square Numbers (two pointers over pairs of squares) — extra, not the NeetCode queue | untimed | passed unaided, first try. Scanned a and hand-wrote a binary search for the integer square root of c - a², reusing the boundary template from the kth-smallest note, which is the first time that template came back on its own. The inner search is the only log factor: `math.isqrt` is 24x faster on the worst case (c = 2^31-1, prime, 3 mod 4), and the two-pointer drops the squareness question entirely. Asked for faster solutions rather than being shown them. Booked a re-solve himself for all three versions, an exception to the Oct 9 pause | 2026-10-29 (code, all three versions) |
| 2026-10-24 | Largest Rectangle in Histogram (nearest shorter bar each side, monotonic stack) | untimed, 2 submissions | first failed on `[1, 1]`: an emptied stack set the left edge to `i` instead of 0. Second passed with sentinels at -1 and n (20k random arrays OK), which made that branch dead code. Heights stored next to indices again and append-then-reverse again (both repeats). One-pass version (resolve a bar when it is popped) hinted, not cracked. Closes the Stack group | 2026-10-31 (code, one-pass) |
| 2026-10-25 | Binary Search (boundary template) | untimed | passed, 50k random arrays OK. Used the Kth Smallest boundary template unprompted, invariant written as the first comment. A dead `mid < 0` guard, and `nums[left]` at `left = -1` reads the last element by negative indexing (correct, but the reason is hidden; add `left >= 0 and`) | none |
| 2026-10-26 | Search a 2D Matrix (flatten row-major, boundary template) | untimed, 2 versions | first version missed `// 2` in `mid`: still correct on 20k random matrices but a linear scan from the end (36 steps on 6x6 vs 6). Found the typo from a hint to trace `left`/`right`/`mid` by hand. Same reliance on negative indexing at `left = -1` as Binary Search, question open | none |
| 2026-10-28 | Koko Eating Bananas (binary search on the answer) | untimed | clean first try, 20k random cases OK. Boundary template over speeds, sentinels 0 and max(piles), invariant written first; first unaided search over answers instead of positions. Comment off by one (`k <= left`), float `math.ceil` where integer ceil division needs no argument | none |
| 2026-11-26 | TALK-THROUGH Koko Eating Bananas | ~5 min | back after a month. Search space, predicate, sentinels and return pointer all right. Said a higher k gives more hours (backwards; the predicate was right). Complexity given as O(log max) without the O(n) per check. k = 0 explained as "infinite hours" but not that the code never evaluates it | none |
| 2026-11-26 | Find Minimum in Rotated Sorted Array (boundary template, compare with nums[0]) | untimed | passed after one hint (what to compare `nums[mid]` against); first attempt in Oct had no way in. Predicate `nums[i] < nums[0]`, `left = 0` as a real F sentinel, unrotated case handled before coding. 24k random rotations OK. Version without the special case asked, open | owed (code) |
| 2026-11-30 | Search in Rotated Sorted Array (find min, pick the run, second search) | untimed | passed first try, 27k random cases OK. Planned three searches, tightened to two after "do you need both halves?" Used `nums[i] <= nums[-1]` for the minimum (the Find Minimum follow-up, first time coded). Unhappy with his index handling; shown the open-interval helper `first_true(lo, hi, pred)` so bounds and the final check use the same `hi`. Talked through the single-search version (one half is always sorted), not coded. 8 Recall cards: 3 for this problem, 5 on the general binary search template | none |
| 2026-12-02 | RE-SOLVE Find Minimum in Rotated Sorted Array (compare with the last element) | untimed | passed cold, first try, 27k random rotations OK. Wrote the no-special-case version straight away: `nums[i] > nums[-1]` as T...TF...F, `right = n - 1` as a known F, return `nums[right]`. The predicate in the comment above the loop | none |
| 2026-12-02 | Time Based Key-Value Store (per-key sorted versions, last `<= t`) | untimed | passed first try, unaided, 3k random runs OK. Template with the predicate in a comment, explicit `left == -1` check (the Oct 25 habit fixed). `defaultdict` lookup in `get` inserts a key per missing read (1,000 reads, 1,000 keys) | none |
| 2026-09-24 | Kth Smallest Element in a Sorted Matrix (binary search on the answer + count predicate) — extra, came from Repovive's Logarithms section, not the NeetCode queue | two sessions, Sep 23 evening + Sep 24 | passed with hints. Session 1 built on `i * cols + j` as a rank, i.e. assumed row-major order is sorted order; needed the `[[1,5],[2,9]]` counterexample, and "row-major" was a new term. Session 2 had the count idea but the predicate `count(x) <= k`, which converges on the last F (14 on the k=8 case, not in the matrix) instead of the first T (13); needed the F/T table drawn to see that binary search finds a boundary, not any passing value. Only knew the template that returns `low`. Open: the O(n) staircase count, hinted, not attempted | 2026-10-01, and the count must be the O(n) staircase |

## Sunday reviews

_One per Sunday session, headed by queue position. Older weekly entries below kept as-is._

### S0 — Sun Sep 6, 2026 · A · Fly.io Sprites deep-dive
_Reading half done Thu Sep 17 21:00 (weekday slot; the Sunday half-day was retired Sep 6). Mini-visualization: [sprites-explainer.html](sprites-explainer.html), built in season 1 as exploration #5; the reading half is re-reading it as a stranger and filling the lines below._
- **Done:** read `sprites-explainer.html` end to end, Thu Sep 17 ~22:15–23:30 (the last carry, after the Tue build half was missed).
- **What surprised me:** Isaac: "didn't understand most of it (huge knowledge gaps)". Sections 03–07 assume ~20 ideas (block devices, WAL, content addressing, S3 semantics, CoW, gossip, capabilities) that were never built up.
- **Note / quiz questions added:** none yet; the quiz waits for the re-read at L8.
- **What slipped & why:** the "mini-visualization" deliverable is the explainer itself, but comprehension didn't follow, so the deep-dive becomes a ladder: `sprites-ladder.md` (L0–L8, one rung per Tue+Thu week, a mission each) and a showcase project, `curriculum-edtech/course-from-a-link-on-sprites.md`, replacing the Level-4 lead-id design.
- **Next (proposed; Sep 18 standup decides):** L0 on Tue Sep 22 + Thu Sep 24; S1 Maelstrom set-up folds into L0's Tuesday as a 30-min install; Glomers returns as L6's mission.

### S1 — Tue Sep 22, 2026 · B · Maelstrom install + Echo — not done, dropped
- Isaac read the Echo challenge late and tired: Go examples on Fly's page, Ruby in Maelstrom's docs, "still not
  sure what Maelstrom is". Second overwhelmed start in a row (S0 Sep 17 was the first).
- Re-plan the same night (00:50–01:40, Sep 23): the Sprites ladder owns the track for season 2; sessions
  interleave reading and doing; Glomers arrive at L6 in Python, guided. Next: L0 first half Thu Sep 24 19:30.

### Older weekly entries (pre-Sep 5 format)

### Week of Jul 6, 2026
- **DSA:**
- **DDIA:**
- **Go / Glomers:**
- **System design:**
- **Behavioral / logistics:**
- **What slipped & why:**
- **Adjustment for next week:**

### Week of Jul 20, 2026
- **DSA:**
- **DDIA:**
- **Go / Glomers:**
- **System design:** Wrote study note `system-design/designs/video-streaming-and-drm.md` (ABR/HLS/DASH, CDN economics, DRM/Widevine tiers, the piracy-adversary + trusted-client thesis) — a *domain note*, not a counted written-design rep. Spec'd the "Defender's Dilemma" security/design mini-game (§9 of that note).
- **Explorations:** Built `sprites-explainer.html` — interactive explainer on Fly.io Sprites (design, storage stack, what-to-learn map, projects, plan-fit). Added as bonus exploration #5 in ROADMAP §8. Researched Fly.io's Jul 24 2026 news: new CEO Scott Johnston (ex-Docker), $25M Series D, full pivot to "computers for agents."
- **Behavioral / logistics:**
- **What slipped & why:**
- **Adjustment for next week:**

## Interview retros

<!-- ### YYYY-MM-DD — Company, round type
What was asked · how it went · what to patch -->
