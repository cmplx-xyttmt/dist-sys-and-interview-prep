# Search in Rotated Sorted Array

LeetCode 33 · https://leetcode.com/problems/search-in-rotated-sorted-array/ · solved 2026-11-30 (first try, unaided)

**Pattern:** two boundary searches. First find the minimum's index `m` with the predicate
`nums[i] <= nums[-1]` (the last element is always in the minimum's run, so `right = n - 1`
is a known T and there is no special case). Then one comparison picks the run:
`target > nums[-1]` means the target can only be in `[0, m)`, otherwise only in `[m, n)`.
Search that run for the first index with `nums[i] >= target` and check it. O(log n).
27k random rotations and targets (n = 1..9) against `list.index` OK.

**What I wrote:** the plan was find the minimum, then search the left run, then the right
one if needed. Asked "do you need both?", and the code does exactly two searches. It also
used the last-element predicate from the Find Minimum follow-up, coded for the first time.
Correct first try.

**Indices (Isaac: "still not happy with my handling of indices"):** each search is "first
T strictly between two sentinels", so the sentinels are the range's ends, excluded:
`(-1, m)` for the left run and `(m - 1, n)` for the right. Writing that once as a helper
makes every call a pair of exclusive bounds, and the final check compares against the same
`hi` that was passed in:

```python
def first_true(lo, hi, pred):      # lo is F, hi is T, neither is read
    while lo + 1 < hi:
        mid = (lo + hi) // 2
        if pred(mid): hi = mid
        else: lo = mid
    return hi

m = first_true(-1, n - 1, lambda i: nums[i] <= last)
lo, hi = (-1, m) if target > last else (m - 1, n)
i = first_true(lo, hi, lambda i: nums[i] >= target)
return i if i < hi and nums[i] == target else -1
```

His version checked `right < len(nums)`, which is also correct: in the left-run case `right`
can stay at `m`, and `nums[m]` is the minimum, which can't equal a target above `nums[-1]`.
That argument is the hidden step; `i < hi` doesn't need it.

**Missed insight:** none in the algorithm. For indices: name the open interval you are
searching, and pass its two ends as the sentinels.

**Open:** the single-search version (decide at each `mid` which half is sorted). Optional.

**Next re-solve:** none (clean).
