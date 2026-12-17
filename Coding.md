1. Program to find if two strings are anagram
   
3. Longest Uniform SubSequence
   
4. Given a list of logs with IP addresses in the following format.[
lines = ["10.0.0.1 - GET 2020-08-24", "10.0.0.1 - GET 2020-08-24", "10.0.0.2 - GET 2020-08-20"]

Return the most frequent IP address from the logs. The retuned IP address value must be in a string format. If multiple IP addresses have the count equal to max count, then return the address as a comma-separated string with IP addresses in sorted order.

What is the optimal solution for this?

Given two sorted arrays , merge the arrays in sorted way without arrays.sort or sort functionality

4. Merge two sorted arrays

5. Longest Uniform SubString

6. First Non Repeating character :Finds the first character that does not repeat anywhere in
the input string Given "apple", the answer is "a", Given "racecars", the answer is "e

7. Trapping Rain Water
https://leetcode.com/problems/trapping-rain-water/description/

8. Daily Temperature
   https://leetcode.com/problems/daily-temperatures/description/

9. You are given price array where prices[i] is the price of stock on given ith day.
   prices (7,1,5,3,6,4)

10. 
    You are an avid rock collector who lives in southern California. Some rare

  and desirable rocks just became available in New York, so you are planning

  a cross-country road trip. There are several other pare rocks that you could

  pick up along the way.

  You have been given a grid filled with numbers, representing the number of rare rocks available in various cities across the        country. Your objective

  is to find the optimal path from So_Cal-to-New_York that would allow you to accumulate the most rocks along the way.

Note: You can only travel pither north (up) on east- (right).

11. Write a java program to find the max profit based on the given prices and the given Money. For this example, the best buy price should be 8 and sell price should be 155 
Money  = 20;
Prices = [23, 230, 16, 24, 35, 80, 70, 18, 29, 150, 8, 155, 17];




---

# BATCH 22 — Coding.md: Anagram + First Non-Repeating Character, Longest Uniform Substring/Subsequence, Most Frequent IP + Merge Sorted Arrays, Trapping Rain Water + Daily Temperatures, Stock Profit + Rock-Collector Grid + Max Profit With Given Money
The main solutions in section 3 of each question were compiled and run on the sample inputs shown (marked "Tested"); the snippets under the follow-up answers were not run. Follow-up answers are inside each question (section 5). Note: the Coding file numbers "Longest Uniform SubSequence" and "Longest Uniform SubString" separately; both are covered in Q2, and "Merge two sorted arrays" (listed twice) in Q3.

---

# Q1. Are Two Strings Anagrams? First Non-Repeating Character

## 1. Production Outage Scenario
**Duplicate-detection and fraud-name matching service.** The anagram check (used to match scrambled names) and a "first unique character" tokenizer are built with `sort()` and nested loops. At 2M comparisons/min p99 jumps from 5 ms to 4 s, and some matches are wrong for non-ASCII names.

- **Metrics:** CPU 95%, GC allocation rate 1.2 GB/s (`toCharArray()` + sort per call), `indexOf/lastIndexOf` loop O(n²) on 100 KB inputs; false negatives for names with emoji or accents.
- **Impact:** a backlog in the matching queue and missed duplicate accounts.

## 2. Root Cause & Broken Code
```java
// BROKEN
static boolean isAnagram(String a, String b) {
    char[] x = a.toCharArray(), y = b.toCharArray();          // NPE on null; allocation per call
    Arrays.sort(x); Arrays.sort(y);                            // O(n log n)
    return Arrays.equals(x, y);                                 // surrogate pairs (emoji) are split into 2 chars; case/spacing not handled
}
static char firstUnique(String s) {
    for (int i = 0; i < s.length(); i++) if (s.indexOf(s.charAt(i)) == s.lastIndexOf(s.charAt(i))) return s.charAt(i);   // O(n²)
    return '\0';                                                // magic value for "none"
}
```

## 3. Staff-Level Fix
```java
// Anagram: O(n) time, O(k) space (k distinct code points). Tested: listen/silent→true, aab/abb→false, a/ab→false, ""/""→true
static boolean isAnagram(String a, String b) {
    if (a == null || b == null) return false;
    Map<Integer, Integer> c = new HashMap<>();
    a.codePoints().forEach(x -> c.merge(x, 1, Integer::sum));
    b.codePoints().forEach(x -> c.merge(x, -1, Integer::sum));
    return c.values().stream().allMatch(v -> v == 0);
}
// For ASCII/lowercase only: int[26] counts, increment for a, decrement for b, then check all zero (fastest, no boxing)

// First non-repeating character: one pass to count (insertion-ordered), then the first with count 1.
// Tested: "apple"→a, "racecars"→e, "aabb"→empty
static Optional<Character> firstNonRepeating(String s) {
    Map<Character, Integer> m = new LinkedHashMap<>();
    for (char ch : s.toCharArray()) m.merge(ch, 1, Integer::sum);
    return m.entrySet().stream().filter(e -> e.getValue() == 1).map(Map.Entry::getKey).findFirst();
}
```
Tests: `assertTrue(isAnagram("listen","silent"))`, `assertFalse(isAnagram("aab","abb"))`, `assertEquals(Optional.of('e'), firstNonRepeating("racecars"))`, `assertTrue(firstNonRepeating("aabb").isEmpty())`, plus null and empty inputs.
**Dry run (`racecars`):** counts r=2, a=2, c=2, e=1, s=1 → in insertion order r, a, c, e → first with count 1 is `e`.

## 4. Concepts & Internals
Counting with a hash map or fixed array turns an O(n log n) sort into **O(n)**. `LinkedHashMap` preserves first-seen order so the "first" unique falls out of one pass over the map (O(k)). `Optional` replaces a sentinel return value. Java `char` is a UTF-16 code unit: emoji and some scripts need two (surrogate pair), so use `codePoints()` for correctness. Normalize first when appropriate (`Normalizer.normalize(s, NFC)`, lowercase with `Locale.ROOT`, strip spaces).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** hash maps box integers (slower than `int[]`); `int[26]` is limited to a known alphabet; `LinkedHashMap` uses more memory than two arrays.

**Q: Anagram check for a stream of words, such as grouping anagrams?**
Key each word by its sorted letters (or a count signature) and group:
```java
Map<String, List<String>> groups = words.stream().collect(Collectors.groupingBy(w -> { char[] c = w.toCharArray(); Arrays.sort(c); return new String(c); }));
```

**Q: First non-repeating char over a huge stream (cannot hold the string)?**
Keep counts and a queue of candidates: poll from the queue while the head's count > 1; the head is the answer at any time (amortized O(1) per char).
```java
Deque<Character> q = new ArrayDeque<>(); int[] cnt = new int[256];
void add(char ch) { if (++cnt[ch] == 1) q.addLast(ch); while (!q.isEmpty() && cnt[q.peekFirst()] > 1) q.pollFirst(); }
Character firstUnique() { return q.peekFirst(); }
```

---

# Q2. Longest Uniform Substring (and Subsequence)

## 1. Production Outage Scenario
**Telemetry compressor / run-length encoder.** A sensor stream is checked for the longest run of identical readings (to detect a stuck sensor). The implementation uses a nested-loop and times out on large inputs, and returns the wrong run when two runs tie.

- **Metrics:** 10 MB payload processed in 90 s (O(n²)), CPU spikes, false "healthy" results because the first max run was overwritten by a later, equal-length run.
- **Impact:** a stuck-sensor alarm missed and a late detection.

## 2. Root Cause & Broken Code
```java
// BROKEN: O(n²) with substring creation; wrong tie handling; crashes on empty input
static String longestUniform(String s) {
    String best = s.substring(0, 1);                          // StringIndexOutOfBounds for ""
    for (int i = 0; i < s.length(); i++)
        for (int j = i; j < s.length() && s.charAt(j) == s.charAt(i); j++)
            if (j - i + 1 >= best.length()) best = s.substring(i, j + 1);   // ">=" prefers the LAST run on ties; allocates
    return best;
}
```

## 3. Staff-Level Fix
**Substring (contiguous): a single pass tracking the current run; O(n) time, O(1) extra space.** Tested: `"aabbbbccd"` → `bbbb`.
```java
static String longestUniformSubstring(String s) {
    if (s == null || s.isEmpty()) return "";
    int bestStart = 0, bestLen = 1, start = 0;
    for (int i = 1; i <= s.length(); i++) {
        if (i == s.length() || s.charAt(i) != s.charAt(start)) {   // the run [start, i) ended
            if (i - start > bestLen) { bestLen = i - start; bestStart = start; }   // ">" keeps the FIRST longest run
            start = i;
        }
    }
    return s.substring(bestStart, bestStart + bestLen);
}
```
**Subsequence (non-contiguous, characters need not be adjacent): the answer is simply the highest character frequency**, since you can pick all occurrences of one character. Tested: `"abcabca"` → 3.
```java
static int longestUniformSubsequence(String s) {
    int[] f = new int[65536]; int best = 0;
    for (char c : s.toCharArray()) best = Math.max(best, ++f[c]);
    return best;
}
```
Tests: `""→""`, `"a"→"a"`, `"abc"→"a"` (first of ties), `"aaaa"→"aaaa"`, `"abbbc"→"bbb"`. Clarify with the interviewer whether the question means contiguous and which run to return on ties.

## 4. Concepts & Internals
Sliding-window / run-length scanning: each index is visited once (the run boundary resets `start`), so O(n). A sentinel check `i == s.length()` flushes the final run without duplicating code. Strictly greater (`>`) keeps the earliest of equal-length runs, an explicit tie-break rule. Subsequence vs substring is the classic ambiguity: for "uniform" (all the same character) the subsequence version degenerates to frequency counting.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** none significant; for a Unicode string with supplementary characters iterate by code point.

**Q: Longest substring with at most K distinct characters, or longest repeating character replacement?**
Sliding window with a count map (shrink from the left while the constraint breaks), also O(n):
```java
static int longestAtMostKDistinct(String s, int k) {
    Map<Character,Integer> c = new HashMap<>(); int l = 0, best = 0;
    for (int r = 0; r < s.length(); r++) {
        c.merge(s.charAt(r), 1, Integer::sum);
        while (c.size() > k) { char x = s.charAt(l++); if (c.merge(x, -1, Integer::sum) == 0) c.remove(x); }
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

**Q: How would you do this on a stream/file too large for memory?**
The algorithm only needs the current char, run length and best so far, so read in buffered chunks (carry the run across chunk boundaries).

---

# Q3. Most Frequent IP From Logs (Sorted, Comma-Separated on Ties); Merge Two Sorted Arrays Without Sorting

## 1. Production Outage Scenario
**Abuse-detection job, nightly.** The job reads 80M access-log lines to find the top IP(s). It uses `String.split` on every line, sorts all IPs (`O(n log n)`), and holds all lines in memory: heap 16 GB → OOM at line 60M. Also, ties return a random IP (HashMap order), so the blocklist differs per run.

- **Metrics:** OOM-killed at 02:40, GC 80%; the rerun blocked a different IP than the previous run.
- **Impact:** a missed abuse window and non-deterministic blocking.

## 2. Root Cause & Broken Code
```java
// BROKEN
static String topIp(List<String> lines) {
    List<String> ips = new ArrayList<>();
    for (String l : lines) ips.add(l.split(" ")[0]);               // per-line array allocation, whole list held
    Collections.sort(ips);                                          // O(n log n) just to count
    // ... then scans runs; on a tie returns whichever came first or last: unspecified contract
}
// merge by "concatenate then Arrays.sort": forbidden by the requirement and O(n log n) instead of O(n+m)
```

## 3. Staff-Level Fix
```java
// O(n) time, O(u) space where u = number of unique IPs. Tested: sample → "10.0.0.1"; tie of .2 and .1 → "10.0.0.1,10.0.0.2"
static String mostFrequentIp(List<String> lines) {
    Map<String, Integer> counts = new HashMap<>(); int max = 0;
    for (String l : lines) {
        String ip = l.substring(0, l.indexOf(' '));                 // no split allocation; the IP is the first token
        max = Math.max(max, counts.merge(ip, 1, Integer::sum));
    }
    final int m = max;
    return counts.entrySet().stream().filter(e -> e.getValue() == m).map(Map.Entry::getKey)
                 .sorted().collect(Collectors.joining(","));        // sorted only among the (few) tied IPs
}
```
For the real nightly job, stream the file instead of loading lines: `try (Stream<String> s = Files.lines(path)) { s.forEach(l -> ...); }` (and for billions of IPs use a Count-Min Sketch/Space-Saving heavy-hitters algorithm, or Spark/`sort | uniq -c`).
Note: `String.compareTo` sorts IPs lexicographically ("10.0.0.10" < "10.0.0.2"); if numeric order is required, compare octets or use `InetAddress` bytes.

**Merge two sorted arrays without `sort`: two pointers, O(n + m).** Tested: `[1,3,5] + [2,4,6,8]` → `[1,2,3,4,5,6,8]`.
```java
static int[] merge(int[] a, int[] b) {
    int[] r = new int[a.length + b.length]; int i = 0, j = 0, k = 0;
    while (i < a.length && j < b.length) r[k++] = a[i] <= b[j] ? a[i++] : b[j++];   // "<=" keeps the merge stable
    while (i < a.length) r[k++] = a[i++];
    while (j < b.length) r[k++] = b[j++];
    return r;
}
// In-place variant (LeetCode 88: nums1 has trailing space): merge from the END to avoid overwriting
static void merge(int[] n1, int m, int[] n2, int n) { int i = m - 1, j = n - 1, k = m + n - 1; while (j >= 0) n1[k--] = (i >= 0 && n1[i] > n2[j]) ? n1[i--] : n2[j--]; }
```

## 4. Concepts & Internals
`Map.merge(key, 1, Integer::sum)` returns the **new** value, so the running max is maintained in the same pass (no second scan to find the max). Complexity is O(n) average for hashing vs O(n log n) for sorting. Merge relies on the **sortedness invariant**: the smallest remaining element is always at one of the two heads. This is the merge step of merge sort and of external sort / k-way merge (with a `PriorityQueue` for k arrays: O(N log k)).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** the hash map holds all unique IPs (memory O(u)); the output-sorting cost depends on ties only; the merge allocates a new array (in-place variant avoids it).

**Q: Top-K most frequent IPs?**
Min-heap of size K over the counts: O(u log K).
```java
PriorityQueue<Map.Entry<String,Integer>> pq = new PriorityQueue<>(Map.Entry.comparingByValue());
for (var e : counts.entrySet()) { pq.offer(e); if (pq.size() > k) pq.poll(); }
```

**Q: Merge K sorted lists?**
```java
PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(x -> x[0]));   // {value, listIdx, elemIdx}
for (int i = 0; i < lists.size(); i++) if (!lists.get(i).isEmpty()) pq.add(new int[]{lists.get(i).get(0), i, 0});
List<Integer> out = new ArrayList<>();
while (!pq.isEmpty()) { int[] t = pq.poll(); out.add(t[0]); int nxt = t[2] + 1; if (nxt < lists.get(t[1]).size()) pq.add(new int[]{lists.get(t[1]).get(nxt), t[1], nxt}); }
```

---

# Q4. Trapping Rain Water; Daily Temperatures

## 1. Production Outage Scenario
**Capacity-planning tool for elevation/load profiles ("water trapped between peaks") and an alerting feature "days until a warmer day".** Both are implemented with nested loops: for 10⁵ points the endpoint takes 4 minutes and blocks request threads.

- **Metrics:** O(n²) → 10¹⁰ operations, p99 240 s, 100% of one CPU per request, thread pool exhausted.
- **Impact:** an API outage for all tenants due to one heavy request.

## 2. Root Cause & Broken Code
```java
// BROKEN: O(n²) for each element rescans left and right / scans forward
int water = 0;
for (int i = 0; i < h.length; i++) { int l = 0, r = 0; for (int j = 0; j <= i; j++) l = Math.max(l, h[j]); for (int j = i; j < h.length; j++) r = Math.max(r, h[j]); water += Math.min(l, r) - h[i]; }
for (int i = 0; i < t.length; i++) for (int j = i + 1; j < t.length; j++) if (t[j] > t[i]) { res[i] = j - i; break; }
```

## 3. Staff-Level Fix
**Trapping rain water: two pointers, O(n) time, O(1) space.** Tested: `[0,1,0,2,1,0,1,3,2,1,2,1]` → 6.
```java
static int trap(int[] h) {
    int l = 0, r = h.length - 1, leftMax = 0, rightMax = 0, water = 0;
    while (l < r) {
        if (h[l] < h[r]) { leftMax = Math.max(leftMax, h[l]); water += leftMax - h[l]; l++; }   // the left side is the limiting wall
        else             { rightMax = Math.max(rightMax, h[r]); water += rightMax - h[r]; r--; }
    }
    return water;
}
```
**Daily temperatures: monotonic decreasing stack of indices, O(n).** Tested: `[73,74,75,71,69,72,76,73]` → `[1,1,4,2,1,1,0,0]`.
```java
static int[] dailyTemperatures(int[] t) {
    int[] res = new int[t.length]; Deque<Integer> st = new ArrayDeque<>();      // indices still waiting for a warmer day
    for (int i = 0; i < t.length; i++) {
        while (!st.isEmpty() && t[i] > t[st.peek()]) { int j = st.pop(); res[j] = i - j; }   // i is the next warmer day for j
        st.push(i);
    }
    return res;                                                                 // anything left in the stack gets 0
}
```
Tests: empty array, single element, strictly increasing/decreasing, flat, and the sample values above.

## 4. Concepts & Internals
**Rain water:** water above bar `i` = `min(maxLeft(i), maxRight(i)) − h[i]`. The two-pointer trick: if `h[l] < h[r]`, then the right side has a wall at least `h[r]` > `h[l]`, so the water at `l` depends only on `leftMax`: move `l` inward (symmetric for the right). Alternatives: prefix/suffix max arrays (O(n) space), or a stack. **Monotonic stack:** each index is pushed and popped at most once → O(n) amortized; used for "next greater element", histograms (largest rectangle), stock span.

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** two pointers is less intuitive than prefix arrays; the monotonic stack needs O(n) extra space in the worst case (strictly decreasing temperatures).

**Q: Trapping rain water with prefix and suffix arrays (easier to explain first)?**
```java
int n = h.length; int[] L = new int[n], R = new int[n]; L[0] = h[0]; for (int i = 1; i < n; i++) L[i] = Math.max(L[i-1], h[i]);
R[n-1] = h[n-1]; for (int i = n - 2; i >= 0; i--) R[i] = Math.max(R[i+1], h[i]);
int w = 0; for (int i = 0; i < n; i++) w += Math.min(L[i], R[i]) - h[i];
```

**Q: Next greater element in a circular array?**
Iterate `2n` indices using `i % n` with the same monotonic stack.

---

# Q5. Best Time to Buy/Sell Stock; Rock-Collector Grid Path; Max Profit With a Given Amount of Money

## 1. Production Outage Scenario
**Trading-strategy backtester and a route optimizer.** (a) The backtester brute-forces buy/sell pairs (O(n²)) over 5 years of minute prices (2M points) and ignores that the trader has limited capital (buys unaffordable stock). (b) The route planner enumerates all paths recursively on a 30×30 grid and runs out of stack and time.

- **Metrics:** backtest job runs 6 hours (O(n²)), reports a profit of 58,000 on 20 units of capital (impossible: it assumed unlimited shares); `StackOverflowError` and 2^58 paths on the grid.
- **Impact:** wrong strategy results used for a funding decision and timeouts in the planner.

## 2. Root Cause & Broken Code
```java
// BROKEN
int best = 0; for (int i = 0; i < p.length; i++) for (int j = i + 1; j < p.length; j++) best = Math.max(best, p[j] - p[i]);   // O(n²), ignores capital
int paths(int[][] g, int r, int c) { if (r == 0 && c == m - 1) return g[r][c]; return g[r][c] + Math.max(r > 0 ? paths(g, r-1, c) : 0, c < m-1 ? paths(g, r, c+1) : 0); }   // exponential: recomputes subproblems
```

## 3. Staff-Level Fix
**(a) Best time to buy and sell once (prices 7,1,5,3,6,4): track the minimum so far, O(n).** Tested: → 5 (buy 1, sell 6); with unlimited transactions → 7.
```java
static int maxProfit(int[] p) { int min = Integer.MAX_VALUE, best = 0; for (int x : p) { min = Math.min(min, x); best = Math.max(best, x - min); } return best; }
static int maxProfitUnlimited(int[] p) { int s = 0; for (int i = 1; i < p.length; i++) s += Math.max(0, p[i] - p[i-1]); return s; }   // sum of all upswings
```
**(b) Rock collector: DP over the grid.** Start at the bottom-left (SoCal), end at the top-right (New York), moves only **up** (north) or **right** (east). `dp[r][c]` = rocks collected on the best path from the start to `(r,c)`; each cell comes from the cell below or the cell on the left. O(R·C) time. Tested: `{{0,2,5},{1,3,1},{4,0,2}}` → 15 (path 4 → 1 → 3 → 2 → 5).
```java
static long maxRocks(int[][] g) {
    int n = g.length, m = g[0].length; long[][] dp = new long[n][m];
    for (int r = n - 1; r >= 0; r--)                       // row n-1 = the southern-most row (start), row 0 = north
        for (int c = 0; c < m; c++) {
            long best = 0; boolean any = false;
            if (r + 1 < n) { best = dp[r + 1][c]; any = true; }                    // came from the south (below)
            if (c > 0)     { best = any ? Math.max(best, dp[r][c - 1]) : dp[r][c - 1]; }   // came from the west (left)
            dp[r][c] = g[r][c] + best;
        }
    return dp[0][m - 1];
}
```
(If the grid is given with the start at the top-left and moves "right/down", the recurrence is the standard `dp[r][c] = g[r][c] + max(dp[r-1][c], dp[r][c-1])`; state the orientation to the interviewer before coding. A 1-D rolling array reduces space to O(C); to print the path, backtrack from the end choosing the larger predecessor.)
**(c) Max profit with the given money (20) and prices `[23,230,16,24,35,80,70,18,29,150,8,155,17]`:** buy as many shares as you can afford at day *i* (`shares = money / price[i]`) and sell all at the best later price; maximize `shares × (bestLaterPrice − price[i])`. Use a **suffix-max** so each day is O(1). Tested: buy at index 10 (price 8), sell at index 11 (price 155), 2 shares, profit **294** (cost 16; 4 left over). That matches the expected "buy 8, sell 155".
```java
static int[] maxProfitWithMoney(int[] p, int money) {                   // returns {buyIdx, sellIdx, shares, profit}
    int n = p.length; int[] sufMaxIdx = new int[n]; sufMaxIdx[n - 1] = n - 1;
    for (int i = n - 2; i >= 0; i--) sufMaxIdx[i] = p[i] >= p[sufMaxIdx[i + 1]] ? i : sufMaxIdx[i + 1];
    int[] best = {-1, -1, 0, 0};
    for (int i = 0; i < n - 1; i++) {
        if (p[i] > money || p[i] <= 0) continue;                         // cannot afford even one share
        int sell = sufMaxIdx[i + 1]; int shares = money / p[i]; int profit = shares * (p[sell] - p[i]);
        if (profit > best[3]) best = new int[]{i, sell, shares, profit};
    }
    return best;
}
```
Tests: the sample → `{10, 11, 2, 294}`; all prices above the money → `profit 0`; descending prices → 0.

## 4. Concepts & Internals
Stock problem: for each sell day the best buy is the **minimum before it**: a single pass with a running minimum (a degenerate DP / Kadane-style scan). The unlimited-transaction variant is greedy: capture every positive difference. **Grid DP** replaces exponential recursion with memoized sub-results because the optimal path to a cell depends only on its two predecessors (optimal substructure + overlapping subproblems). The money version adds a **capacity constraint**: integer division gives the share count, so the best buy is not necessarily the cheapest price or the biggest spread (price 8 gives 2 shares, whereas 16 gives 1 share). Use `BigDecimal`/cents, not `double`, for real money, and consider overflow (`long`).

## 5. Trade-offs & Follow-ups (with answers)
- **Cost:** DP uses O(R·C) memory (reducible to a row); the suffix-max needs O(n) space (can be computed on a reverse scan with O(1) space by iterating from the right while tracking the max seen).

**Q: With at most K transactions (or a cooldown/transaction fee)?**
State-machine DP: `hold[k]`, `sold[k]` updated per day; K=2 solved in O(n) with four variables:
```java
int b1 = Integer.MIN_VALUE, s1 = 0, b2 = Integer.MIN_VALUE, s2 = 0;
for (int x : p) { b1 = Math.max(b1, -x); s1 = Math.max(s1, b1 + x); b2 = Math.max(b2, s1 - x); s2 = Math.max(s2, b2 + x); }   // s2 = profit with ≤ 2 transactions
```

**Q: Rock grid with blocked cells, or count the number of maximal paths?**
Blocked cell: set `dp = -∞` (unreachable). Count paths: keep a parallel `count[r][c]` summing counts of the predecessor(s) that attain the maximum.

---

**Batch 22 done. `Coding.md` is complete.** The main solutions were compiled and run on the sample inputs shown; follow-up snippets were not run.
Say "continue" for Batch 23: `DSA.md` (BFS shortest path on the tube map, DFS, HashMap/LinkedHashMap/TreeMap/ConcurrentHashMap internals, BST, binary search first/last position, tree traversals, PriorityQueue/min-heap implementation, Employee as a HashMap key, sorted map printing).
