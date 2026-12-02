# Time Based Key-Value Store

LeetCode 981 · https://leetcode.com/problems/time-based-key-value-store/ · solved 2026-12-02 (first try, unaided)

**Pattern:** a list of `(timestamp, value)` per key, appended in order (the problem promises
`set` timestamps strictly increase), and `get` is a boundary search for the last timestamp
`<= t`. `set` O(1), `get` O(log m) for m versions of that key. 3k random runs of mixed
`set`/`get` against a brute force OK.

**What I wrote:** correct first try. Predicate `timestamp_i <= t` as T...TF...F, return the
last T (`left`), and an explicit `left == -1` check for "no version yet". That check is the
habit from Binary Search (Oct 25), where `left = -1` read the last element through negative
indexing; this time it's written out.

**One bug that tests won't show:** `self.kv[key]` on a `defaultdict` inserts an empty list for
every key `get` is asked about. 1,000 `get`s on missing keys left 1,000 keys in the map. Reads
shouldn't grow the store; use `self.kv.get(key, [])` in `get` (keep the defaultdict for `set`).

**Follow-ups an interviewer may ask:**

- *What if timestamps can arrive out of order?* Appending breaks the sort. `bisect.insort`
  keeps it sorted at O(m) per `set` (list insertion shifts elements); a balanced tree or a
  sorted container makes both O(log m).
- *`bisect` in one line:* `i = bisect_right(times, t)`, answer at `i - 1` if `i > 0`. Needs a
  separate list of timestamps (or `key=` on Python 3.10+). Be able to say why it's
  `bisect_right` (the last `<= t`) and not `bisect_left`.

**Missed insight:** reads on a `defaultdict` write.

**Next re-solve:** none (clean).
