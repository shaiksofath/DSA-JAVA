# DSA-JAVA☕ Java DSA Complete Revision Guide
By Claude for Shaik Sofath. Read it top to bottom once, then use it as your revision sheet before interviews, TCS NQT and placements.
How to use this guide 🎯
1.  Part 1 is the Java toolkit: every method you need (the Java version of Python's append, pop, list, dict).
2.  Part 2 is complexity and constraints: how to pick a technique from the input size.
3.  Parts 3 to 14 are the patterns, each with: 🔍 signals, 🛠️ template, 💻 Java code, 🎯 problems.
4.  Part 15 is a final 10-minute revision checklist.
Contents
• Part 1: Java toolkit (collections, strings, arrays, math)
• Part 2: Complexity and constraint cheat sheet
• Part 3: Arrays and strings patterns
• Part 4: Hashing patterns
• Part 5: Binary search patterns
• Part 6: Stack, queue, deque patterns
• Part 7: Heap patterns
• Part 8: Linked list patterns
• Part 9: Tree patterns
• Part 10: Graph patterns
• Part 11: Backtracking patterns
• Part 12: Dynamic programming patterns
• Part 13: Greedy, bits, math
• Part 14: Design problems
• Part 15: Final checklist and study plan
🧰 Part 1: Java Toolkit
1.1 🔁 Python to Java translation table
If you think in Python (append, pop, len), this table is your bridge.
Python
Java
Note
list.append(x)
list.add(x)
ArrayList<Integer> list = new ArrayList<>();
list.pop()
list.remove(list.size()-1)
O(1)
list.pop(0)
list.remove(0)
O(n), use a Deque if you need this often
list.insert(i,x)
list.add(i,x)
O(n)
list[i]
list.get(i)
arrays use a[i]
list[i]=x
list.set(i,x)

len(list)
list.size()
arrays: a.length, strings: s.length()
x in list
list.contains(x)
O(n), use a HashSet for O(1)
list.index(x)
list.indexOf(x)
returns -1 if absent
list.sort()
Collections.sort(list) or list.sort(null)

list.reverse()
Collections.reverse(list)

list[a:b]
list.subList(a,b)
a view, wrap in new ArrayList<>(...) to copy
dict
HashMap<K,V>

dict.get(k,0)
map.getOrDefault(k,0)

dict[k]+=1
map.merge(k,1,Integer::sum)
the frequency counter idiom
set
HashSet<T>

stack.append / pop
Deque<Integer> st=new ArrayDeque<>(); st.push(x); st.pop();
never use the old Stack class
collections.deque
ArrayDeque

heapq (min heap)
PriorityQueue<Integer>

sorted(a, key=...)
Arrays.sort(a, comparator)
needs object arrays like Integer[] or int[][]
sum(a)
Arrays.stream(a).sum()

max(a)
Arrays.stream(a).max().getAsInt()

''.join(list)
String.join("", list) or StringBuilder

s[::-1]
new StringBuilder(s).reverse().toString()

float('inf')
Integer.MAX_VALUE / Long.MAX_VALUE
careful with +1 overflow
1.2 📦 Arrays
int[] a = new int[5];                 // [0,0,0,0,0]
int[] b = {3, 1, 2};                  // literal
int[][] grid = new int[3][4];         // 3 rows, 4 columns
int n = a.length;                     // length is a field, no ()

Arrays.fill(a, -1);                   // fill all with -1
Arrays.sort(b);                       // ascending, O(n log n)
Arrays.sort(b, 0, 2);                 // sort index range [0,2)
int[] c = Arrays.copyOf(b, 5);        // copy, padded with 0
int[] d = Arrays.copyOfRange(b, 1, 3);// copy [1,3)
System.out.println(Arrays.toString(b));      // prints [1, 2, 3]
System.out.println(Arrays.deepToString(grid));// 2D print
boolean same = Arrays.equals(b, c);
int idx = Arrays.binarySearch(b, 2);  // array MUST be sorted

// sort descending needs the boxed type
Integer[] boxed = {3, 1, 2};
Arrays.sort(boxed, Collections.reverseOrder());

// sort 2D array by first column, then second
int[][] iv = {{1,3},{2,4},{1,2}};
Arrays.sort(iv, (x, y) -> x[0] != y[0] ? Integer.compare(x[0], y[0]) : Integer.compare(x[1], y[1]));

// array <-> list
List<Integer> list = new ArrayList<>();
for (int v : b) list.add(v);
int[] back = list.stream().mapToInt(Integer::intValue).toArray();

// loops
for (int v : b) { }                   // for-each
for (int i = 0; i < b.length; i++) { }
Pitfall ⚠️: int[] x = y; copies the reference, not the data. Use y.clone() or Arrays.copyOf.
1.3 🔤 String and StringBuilder
Strings are immutable in Java. Every += in a loop creates a new string (O(n²)). Use StringBuilder instead.
String s = "hello";
s.length();               // 5
s.charAt(1);              // 'e'
s.substring(1, 3);        // "el"  [1,3)
s.substring(2);           // "llo"
s.indexOf('l');           // 2 (first), -1 if none
s.lastIndexOf('l');       // 3
s.contains("ell");        // true
s.equals("hello");        // true (never use == for content)
s.equalsIgnoreCase("HELLO");
s.compareTo("help");      // negative / 0 / positive
s.startsWith("he");  s.endsWith("lo");
s.toUpperCase();  s.toLowerCase();
s.trim();                 // remove outer spaces
s.isEmpty();
s.replace('l', 'x');      // all occurrences
String[] parts = "a b c".split(" ");   // split on regex
char[] arr = s.toCharArray();
Arrays.sort(arr);
String sorted = new String(arr);       // or String.valueOf(arr)
String.valueOf(123);                   // "123"
Integer.parseInt("123");               // 123
String.join(",", List.of("a","b"));   // "a,b"

// character helpers
Character.isDigit(c);  Character.isLetter(c);  Character.isLetterOrDigit(c);
Character.isUpperCase(c);  Character.toLowerCase(c);
int digit = c - '0';        // '7' -> 7
int idx = c - 'a';          // 'c' -> 2
char next = (char)('a' + 3);// 'd'
StringBuilder sb = new StringBuilder();
sb.append('x');               // append char / String / int
sb.append("abc");
sb.insert(0, 'z');            // insert at index
sb.deleteCharAt(sb.length()-1); // like pop() on the last char
sb.setCharAt(0, 'Q');
sb.reverse();
sb.length();  sb.charAt(i);
sb.setLength(0);              // clear
String result = sb.toString();
1.4 📋 ArrayList and LinkedList
List<Integer> list = new ArrayList<>();
list.add(5);               // append
list.add(0, 9);            // insert at index 0
list.get(0);  list.set(0, 7);
list.remove(list.size()-1);// pop last
list.remove(0);            // remove by INDEX
list.remove(Integer.valueOf(5)); // remove by VALUE
list.size();  list.isEmpty();  list.contains(5);  list.indexOf(5);
list.clear();
Collections.sort(list);
Collections.reverse(list);
Collections.swap(list, 0, 1);
Collections.max(list);  Collections.min(list);
Collections.frequency(list, 5);
List<Integer> fixed = Arrays.asList(1, 2, 3);   // fixed size
List<Integer> immutable = List.of(1, 2, 3);     // cannot modify
List<List<Integer>> result = new ArrayList<>(); // 2D list
result.add(new ArrayList<>(path));              // ALWAYS copy when saving a path
Pitfall ⚠️: for List<Integer>, remove(1) removes index 1. Use remove(Integer.valueOf(1)) to remove the value 1.
LinkedList is a doubly linked list that also acts as a queue and deque. For almost every DSA problem, ArrayList and ArrayDeque are faster.
1.5 🗂️ HashMap, HashSet, TreeMap, TreeSet
Map<String,Integer> map = new HashMap<>();
map.put("a", 1);
map.get("a");                       // null if missing
map.getOrDefault("b", 0);
map.containsKey("a");  map.containsValue(1);
map.remove("a");
map.putIfAbsent("c", 5);
map.merge("a", 1, Integer::sum);    // frequency count
map.computeIfAbsent("k", x -> new ArrayList<>());  // for Map<String,List<..>>
map.size();  map.isEmpty();  map.clear();

for (Map.Entry<String,Integer> e : map.entrySet()) {
    String k = e.getKey();  int v = e.getValue();
}
for (String k : map.keySet()) { }
for (int v : map.values()) { }

Set<Integer> set = new HashSet<>();
set.add(3);  set.contains(3);  set.remove(3);  set.size();
// TreeMap: keys always sorted, operations O(log n)
TreeMap<Integer,String> tm = new TreeMap<>();
tm.firstKey();  tm.lastKey();
tm.floorKey(5);     // greatest key <= 5
tm.ceilingKey(5);   // smallest key >= 5
tm.lowerKey(5);     // greatest key < 5
tm.higherKey(5);    // smallest key > 5
tm.pollFirstEntry();  tm.pollLastEntry();
tm.headMap(5);  tm.tailMap(5);   // sub views

// TreeSet: sorted set, same floor/ceiling/first/last/pollFirst methods
TreeSet<Integer> ts = new TreeSet<>();

// LinkedHashMap keeps insertion order (used for LRU)
Structure
Order
get / put / remove
Use when
HashMap / HashSet
none
O(1) avg
fast lookup, counting
LinkedHashMap
insertion
O(1)
order matters, LRU cache
TreeMap / TreeSet
sorted
O(log n)
floor, ceiling, range, sorted keys
1.6 📚 Stack, Queue, Deque
// Stack (LIFO): use ArrayDeque
Deque<Integer> st = new ArrayDeque<>();
st.push(1);  st.pop();  st.peek();  st.isEmpty();  st.size();

// Queue (FIFO)
Queue<Integer> q = new ArrayDeque<>();
q.offer(1);  q.poll();  q.peek();  q.isEmpty();  q.size();

// Deque (both ends)
Deque<Integer> dq = new ArrayDeque<>();
dq.addFirst(1);   dq.addLast(2);
dq.pollFirst();   dq.pollLast();
dq.peekFirst();   dq.peekLast();
• push, pop, peek on ArrayDeque work at the front.
• ArrayDeque does not allow null.
• poll and peek return null if empty, while pop throws an exception.
1.7 🏔️ PriorityQueue (heap)
PriorityQueue<Integer> minH = new PriorityQueue<>();                         // min-heap
PriorityQueue<Integer> maxH = new PriorityQueue<>(Collections.reverseOrder());// max-heap
PriorityQueue<int[]> pq = new PriorityQueue<>((x, y) -> Integer.compare(x[0], y[0])); // by first value
PriorityQueue<int[]> pq2 = new PriorityQueue<>((x, y) -> y[1] - x[1]);        // careful: subtraction can overflow

minH.offer(5);  minH.poll();  minH.peek();  minH.size();  minH.isEmpty();
Offer and poll are O(log n), peek is O(1). Building from n elements one by one is O(n log n).
1.8 🧮 Math, limits, overflow
Integer.MAX_VALUE;  Integer.MIN_VALUE;   // about +-2.1e9
Long.MAX_VALUE;     Long.MIN_VALUE;      // about +-9.2e18
Math.max(a,b);  Math.min(a,b);  Math.abs(a);
Math.pow(2,10);  Math.sqrt(25);  Math.ceil(7/2.0);  Math.floor(7/2.0);
Math.floorMod(-7, 3);        // 2 (the % operator gives -1)
long big = (long) a * b;     // cast BEFORE multiplying
int mid = lo + (hi - lo) / 2;// avoids overflow vs (lo+hi)/2
int bits = Integer.bitCount(n);
Pitfall
Fix
int * int overflows
cast one side to long
Integer.MAX_VALUE + 1 wraps to negative
use long or check first
== on Integer objects above 127
use .equals()
a - b in a comparator can overflow
use Integer.compare(a,b)
remove(int) vs remove(Object)
wrap in Integer.valueOf
String += in loops
use StringBuilder
new ArrayList<>(path) forgotten
store a copy, not the reference
1.9 ⌨️ Fast input (competitive style)
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
int n = Integer.parseInt(br.readLine().trim());
StringTokenizer st = new StringTokenizer(br.readLine());
int[] a = new int[n];
for (int i = 0; i < n; i++) a[i] = Integer.parseInt(st.nextToken());

StringBuilder out = new StringBuilder();
out.append(answer).append('\n');
System.out.print(out);
1.10 ⏱️ Time complexity of Java operations
Structure
Access
Search
Insert
Delete
array
O(1)
O(n)
n/a
n/a
ArrayList
O(1)
O(n)
O(1) end / O(n) middle
O(1) end / O(n) middle
LinkedList
O(n)
O(n)
O(1) at known node
O(1) at known node
HashMap / HashSet
n/a
O(1) avg
O(1) avg
O(1) avg
TreeMap / TreeSet
n/a
O(log n)
O(log n)
O(log n)
ArrayDeque
ends O(1)
O(n)
O(1) ends
O(1) ends
PriorityQueue
peek O(1)
O(n)
O(log n)
O(log n) poll
📏 Part 2: Complexity and Constraints Cheat Sheet
2.1 Pick the technique from the input size
A computer does roughly 10^8 simple operations per second. Read n in the problem, then match.
Constraint
Allowed complexity
Typical techniques
n up to 10
O(n!)
permutations, brute force
n up to 20
O(2^n)
bitmask, subsets, backtracking
n up to 500
O(n^3)
interval DP, Floyd-Warshall
n up to 5,000
O(n^2)
2D DP, simple double loops
n up to 10^5
O(n log n)
sort, heap, binary search, DSU, two pointers
n up to 10^6
O(n)
prefix sum, sliding window, greedy, hashing
n up to 10^9 or more
O(log n) / O(1)
binary search, math, fast power
2.2 Keyword in the problem leads to the pattern
If you see...
Think...
sorted array, search
binary search, two pointers
contiguous subarray or substring
sliding window, prefix sum
minimum or maximum of a condition, monotonic yes/no
binary search on the answer
count the ways, number of paths
DP (or combinatorics)
all combinations, subsets, permutations
backtracking
shortest path, minimum steps
BFS (unweighted), Dijkstra (weighted)
dependencies, ordering, prerequisites
topological sort
connected, groups, merge sets
DSU or DFS
next greater or smaller
monotonic stack
top K, kth largest
heap or quick select
prefix, dictionary of words
trie
intervals
sort by start, merge, sweep line
in-place, O(1) space
two pointers, swaps, bit tricks
optimal substructure with local choice
greedy
maximize or minimize with choices over a sequence
DP
2.3 Space and recursion limits
• Recursion depth in Java is about 10,000 to 20,000 frames by default. A skewed tree or a DFS on 10^5 nodes can throw StackOverflowError, so use an iterative version or run in a bigger-stack Thread.
• A 2D int[5000][5000] array is about 100 MB, so use rolling arrays when only the previous row is needed.
2.4 Sorting algorithms at a glance
Algorithm
Best
Average
Worst
Space
Stable
Bubble / Insertion / Selection
O(n) / O(n) / O(n^2)
O(n^2)
O(n^2)
O(1)
bubble yes, insertion yes, selection no
Merge sort
O(n log n)
O(n log n)
O(n log n)
O(n)
yes
Quick sort
O(n log n)
O(n log n)
O(n^2)
O(log n)
no
Heap sort
O(n log n)
O(n log n)
O(n log n)
O(1)
no
Counting sort
O(n+k)
O(n+k)
O(n+k)
O(k)
yes
Java: Arrays.sort(int[]) uses dual-pivot quicksort (primitives). Arrays.sort(Object[]) and Collections.sort use TimSort (stable, O(n log n)).
📦 Part 3: Arrays and Strings Patterns
3.1 🧮 Prefix Sum
🔍 Signals: range sum queries, subarray sum equals K, equilibrium index. 🛠️ Idea: pre[i+1] = pre[i] + a[i], then sum(l..r) = pre[r+1] - pre[l]. With a HashMap of seen prefix sums you can count subarrays with sum K in one pass.
int[] pre = new int[n + 1];
for (int i = 0; i < n; i++) pre[i + 1] = pre[i] + a[i];
int rangeSum(int l, int r) { return pre[r + 1] - pre[l]; }

// Subarray Sum Equals K (works with negatives too)
public int subarraySum(int[] a, int k) {
    Map<Integer, Integer> cnt = new HashMap<>();
    cnt.put(0, 1);                       // empty prefix
    int sum = 0, ans = 0;
    for (int x : a) {
        sum += x;
        ans += cnt.getOrDefault(sum - k, 0);
        cnt.merge(sum, 1, Integer::sum);
    }
    return ans;
}

// Product of Array Except Self (prefix and suffix products, no division)
public int[] productExceptSelf(int[] a) {
    int n = a.length;
    int[] res = new int[n];
    res[0] = 1;
    for (int i = 1; i < n; i++) res[i] = res[i - 1] * a[i - 1];
    int right = 1;
    for (int i = n - 1; i >= 0; i--) { res[i] *= right; right *= a[i]; }
    return res;
}
🎯 Practice: Subarray Sum K, Range Sum Query, Product Except Self, Continuous Subarray Sum, Contiguous Array (0 as -1).
3.2 📐 Difference Array
🔍 Signals: many range updates (add v to a[l..r]), read the array once at the end.
int[] d = new int[n + 1];
void update(int l, int r, int v) { d[l] += v; d[r + 1] -= v; }
// after all updates: running sum gives the final array
for (int i = 1; i < n; i++) d[i] += d[i - 1];
🎯 Practice: Car Pooling, Range Addition, Corporate Flight Bookings.
3.3 🪟 Sliding Window (fixed size k)
// Max sum of any subarray of size k
int sum = 0, best;
for (int i = 0; i < k; i++) sum += a[i];
best = sum;
for (int i = k; i < a.length; i++) {
    sum += a[i] - a[i - k];     // add new, remove old
    best = Math.max(best, sum);
}
🎯 Practice: Max Average Subarray I, Permutation in String, Find All Anagrams.
3.4 🪟 Sliding Window (variable size)
🔍 Signals: longest or shortest substring or subarray satisfying a condition. Works when adding on the right and removing on the left moves the condition in one direction (positive numbers, character counts). 🛠️ Template: expand r, while the window is invalid shrink l, update the answer.
// Longest Substring Without Repeating Characters
public int lengthOfLongestSubstring(String s) {
    int[] f = new int[128];
    int l = 0, best = 0;
    for (int r = 0; r < s.length(); r++) {
        f[s.charAt(r)]++;
        while (f[s.charAt(r)] > 1) f[s.charAt(l++)]--;
        best = Math.max(best, r - l + 1);
    }
    return best;
}

// Minimum Window Substring
public String minWindow(String s, String t) {
    int[] need = new int[128];
    for (char c : t.toCharArray()) need[c]++;
    int missing = t.length(), l = 0, start = 0, len = Integer.MAX_VALUE;
    for (int r = 0; r < s.length(); r++) {
        if (need[s.charAt(r)]-- > 0) missing--;
        while (missing == 0) {
            if (r - l + 1 < len) { len = r - l + 1; start = l; }
            if (++need[s.charAt(l++)] > 0) missing++;
        }
    }
    return len == Integer.MAX_VALUE ? "" : s.substring(start, start + len);
}

// Longest subarray with at most K distinct values (map-based)
public int atMostK(int[] a, int k) {
    Map<Integer, Integer> cnt = new HashMap<>();
    int l = 0, best = 0;
    for (int r = 0; r < a.length; r++) {
        cnt.merge(a[r], 1, Integer::sum);
        while (cnt.size() > k) {
            int x = a[l++];
            if (cnt.merge(x, -1, Integer::sum) == 0) cnt.remove(x);
        }
        best = Math.max(best, r - l + 1);
    }
    return best;
}
💡 Trick: "exactly K" = atMost(K) - atMost(K-1).
🎯 Practice: Longest Substring Without Repeat, Min Window Substring, Fruit Into Baskets, Longest Repeating Character Replacement, Subarrays with K Different Integers, Min Size Subarray Sum.
3.5 👉👈 Two Pointers (opposite ends)
🔍 Signals: sorted array, pair or triplet with a target, palindrome check, maximize area.
// Two Sum II (sorted)
int l = 0, r = a.length - 1;
while (l < r) {
    int s = a[l] + a[r];
    if (s == target) return new int[]{l + 1, r + 1};
    else if (s < target) l++; else r--;
}

// 3Sum (sort, fix one, two pointers for the rest, skip duplicates)
public List<List<Integer>> threeSum(int[] a) {
    Arrays.sort(a);
    List<List<Integer>> res = new ArrayList<>();
    for (int i = 0; i < a.length - 2; i++) {
        if (i > 0 && a[i] == a[i - 1]) continue;
        int l = i + 1, r = a.length - 1;
        while (l < r) {
            int s = a[i] + a[l] + a[r];
            if (s == 0) {
                res.add(Arrays.asList(a[i], a[l], a[r]));
                l++; r--;
                while (l < r && a[l] == a[l - 1]) l++;
                while (l < r && a[r] == a[r + 1]) r--;
            } else if (s < 0) l++; else r--;
        }
    }
    return res;
}

// Container With Most Water (move the shorter wall)
int l = 0, r = h.length - 1, best = 0;
while (l < r) {
    best = Math.max(best, Math.min(h[l], h[r]) * (r - l));
    if (h[l] < h[r]) l++; else r--;
}

// Trapping Rain Water
int l = 0, r = h.length - 1, lm = 0, rm = 0, water = 0;
while (l < r) {
    if (h[l] < h[r]) { lm = Math.max(lm, h[l]); water += lm - h[l]; l++; }
    else             { rm = Math.max(rm, h[r]); water += rm - h[r]; r--; }
}
🎯 Practice: Two Sum II, 3Sum, 3Sum Closest, 4Sum, Valid Palindrome, Container With Most Water, Trapping Rain Water.
3.6 ✍️ Read/Write Pointer (in-place)
// Remove duplicates from sorted array, return new length
int w = 1;
for (int r = 1; r < a.length; r++)
    if (a[r] != a[r - 1]) a[w++] = a[r];
return w;

// Move Zeroes
int w = 0;
for (int r = 0; r < a.length; r++)
    if (a[r] != 0) { int t = a[w]; a[w] = a[r]; a[r] = t; w++; }
🎯 Practice: Remove Element, Remove Duplicates II, Move Zeroes, Sort Array By Parity.
3.7 🇳🇱 Dutch National Flag (3-way partition)
// Sort Colors: 0s left, 1s middle, 2s right in one pass
int lo = 0, mid = 0, hi = a.length - 1;
while (mid <= hi) {
    if (a[mid] == 0) { swap(a, lo++, mid++); }
    else if (a[mid] == 1) { mid++; }
    else { swap(a, mid, hi--); }         // do not advance mid here
}
3.8 🗳️ Boyer-Moore Voting
// Majority Element (> n/2)
int cand = 0, count = 0;
for (int x : a) {
    if (count == 0) cand = x;
    count += (x == cand) ? 1 : -1;
}
return cand;      // verify with a second pass if existence is not guaranteed
For elements appearing more than n/3, keep two candidates and two counters.
3.9 🔥 Kadane's Algorithm
// Maximum Subarray
int cur = a[0], best = a[0];
for (int i = 1; i < a.length; i++) {
    cur = Math.max(a[i], cur + a[i]);    // extend or restart
    best = Math.max(best, cur);
}

// Maximum Product Subarray (track both max and min because of negatives)
int mx = a[0], mn = a[0], ans = a[0];
for (int i = 1; i < a.length; i++) {
    int x = a[i];
    int hi = Math.max(x, Math.max(mx * x, mn * x));
    int lo = Math.min(x, Math.min(mx * x, mn * x));
    mx = hi; mn = lo;
    ans = Math.max(ans, mx);
}
3.10 🔄 Rotate and Reverse Trick
// Rotate array right by k in O(1) space
k %= n;
reverse(a, 0, n - 1);
reverse(a, 0, k - 1);
reverse(a, k, n - 1);

void reverse(int[] a, int i, int j) {
    while (i < j) { int t = a[i]; a[i++] = a[j]; a[j--] = t; }
}
3.11 🔁 Cyclic Sort (values in range 1..n)
🔍 Signals: array contains numbers in a fixed range, find missing or duplicate in O(n) time and O(1) space.
// First Missing Positive
public int firstMissingPositive(int[] a) {
    int n = a.length;
    for (int i = 0; i < n; i++)
        while (a[i] > 0 && a[i] <= n && a[a[i] - 1] != a[i]) {
            int t = a[a[i] - 1]; a[a[i] - 1] = a[i]; a[i] = t;
        }
    for (int i = 0; i < n; i++)
        if (a[i] != i + 1) return i + 1;
    return n + 1;
}
🎯 Practice: Missing Number, Find All Duplicates, Find the Duplicate Number, Set Mismatch.
3.12 🔤 Frequency Array (strings)
// Valid Anagram
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    int[] f = new int[26];
    for (int i = 0; i < s.length(); i++) { f[s.charAt(i) - 'a']++; f[t.charAt(i) - 'a']--; }
    for (int x : f) if (x != 0) return false;
    return true;
}
3.13 🪞 Palindrome: Expand Around Center
// Longest Palindromic Substring, O(n^2)
public String longestPalindrome(String s) {
    int start = 0, end = 0;
    for (int i = 0; i < s.length(); i++) {
        int a = expand(s, i, i), b = expand(s, i, i + 1);
        int len = Math.max(a, b);
        if (len > end - start) { start = i - (len - 1) / 2; end = i + len / 2; }
    }
    return s.substring(start, end + 1);
}
int expand(String s, int l, int r) {
    while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) { l--; r++; }
    return r - l - 1;
}
3.14 🔎 KMP (pattern matching)
// LPS array: longest proper prefix which is also a suffix
int[] lps(String p) {
    int[] f = new int[p.length()];
    for (int i = 1, k = 0; i < p.length(); i++) {
        while (k > 0 && p.charAt(i) != p.charAt(k)) k = f[k - 1];
        if (p.charAt(i) == p.charAt(k)) k++;
        f[i] = k;
    }
    return f;
}
// find first occurrence of p in s
int kmp(String s, String p) {
    int[] f = lps(p);
    for (int i = 0, k = 0; i < s.length(); i++) {
        while (k > 0 && s.charAt(i) != p.charAt(k)) k = f[k - 1];
        if (s.charAt(i) == p.charAt(k)) k++;
        if (k == p.length()) return i - k + 1;
    }
    return -1;
}
3.15 📅 Intervals: Merge and Sweep Line
// Merge Intervals
public int[][] merge(int[][] iv) {
    Arrays.sort(iv, (x, y) -> Integer.compare(x[0], y[0]));
    List<int[]> res = new ArrayList<>();
    for (int[] cur : iv) {
        if (res.isEmpty() || res.get(res.size() - 1)[1] < cur[0]) res.add(cur);
        else res.get(res.size() - 1)[1] = Math.max(res.get(res.size() - 1)[1], cur[1]);
    }
    return res.toArray(new int[0][]);
}

// Meeting Rooms II (minimum rooms) with sorted starts and ends
public int minMeetingRooms(int[][] iv) {
    int n = iv.length;
    int[] s = new int[n], e = new int[n];
    for (int i = 0; i < n; i++) { s[i] = iv[i][0]; e[i] = iv[i][1]; }
    Arrays.sort(s); Arrays.sort(e);
    int rooms = 0, j = 0;
    for (int i = 0; i < n; i++) {
        if (s[i] < e[j]) rooms++; else j++;
    }
    return rooms;
}
🎯 Practice: Merge Intervals, Insert Interval, Non-overlapping Intervals, Meeting Rooms I and II, Minimum Arrows to Burst Balloons.
🗂️ Part 4: Hashing Patterns
🔍 Signals: "have I seen this before", count frequencies, group by a key, O(1) lookup needed.
// Two Sum: store value -> index
public int[] twoSum(int[] a, int target) {
    Map<Integer, Integer> seen = new HashMap<>();
    for (int i = 0; i < a.length; i++) {
        Integer j = seen.get(target - a[i]);
        if (j != null) return new int[]{j, i};
        seen.put(a[i], i);
    }
    return new int[0];
}

// Longest Consecutive Sequence, O(n): only start counting at a sequence start
public int longestConsecutive(int[] a) {
    Set<Integer> set = new HashSet<>();
    for (int x : a) set.add(x);
    int best = 0;
    for (int x : set) {
        if (!set.contains(x - 1)) {
            int y = x, len = 1;
            while (set.contains(y + 1)) { y++; len++; }
            best = Math.max(best, len);
        }
    }
    return best;
}

// Group Anagrams: sorted word is the key
public List<List<String>> groupAnagrams(String[] words) {
    Map<String, List<String>> map = new HashMap<>();
    for (String w : words) {
        char[] c = w.toCharArray();
        Arrays.sort(c);
        map.computeIfAbsent(new String(c), k -> new ArrayList<>()).add(w);
    }
    return new ArrayList<>(map.values());
}
🎯 Practice: Two Sum, Contains Duplicate, Valid Anagram, Group Anagrams, Longest Consecutive Sequence, Top K Frequent Elements, Isomorphic Strings, Happy Number.
🎯 Part 5: Binary Search Patterns
5.1 Classic template
int lo = 0, hi = a.length - 1;
while (lo <= hi) {
    int mid = lo + (hi - lo) / 2;
    if (a[mid] == target) return mid;
    else if (a[mid] < target) lo = mid + 1;
    else hi = mid - 1;
}
return -1;
5.2 Lower bound and upper bound (first and last position)
// first index with a[i] >= x  (returns n if none)
int lowerBound(int[] a, int x) {
    int lo = 0, hi = a.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] >= x) hi = mid; else lo = mid + 1;
    }
    return lo;
}
// first index with a[i] > x
int upperBound(int[] a, int x) {
    int lo = 0, hi = a.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] > x) hi = mid; else lo = mid + 1;
    }
    return lo;
}
// First and Last Position: first = lowerBound(x), last = upperBound(x) - 1
// Count of x = upperBound(x) - lowerBound(x)
5.3 Binary search on the answer
🔍 Signals: "minimum possible maximum", "maximum possible minimum", "smallest speed or capacity such that...". The feasibility function is monotonic: false, false, true, true. 🛠️ Steps: define the answer range [lo, hi], write canDo(mid), shrink toward the first true.
// Koko Eating Bananas: min speed k to finish within h hours
public int minEatingSpeed(int[] piles, int h) {
    int lo = 1, hi = 0;
    for (int p : piles) hi = Math.max(hi, p);
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canFinish(piles, mid, h)) hi = mid; else lo = mid + 1;
    }
    return lo;
}
boolean canFinish(int[] piles, int k, int h) {
    long hours = 0;
    for (int p : piles) hours += (p + k - 1) / k;     // ceil(p / k)
    return hours <= h;
}

// Capacity To Ship Packages Within D Days: lo = max weight, hi = sum of weights
// Split Array Largest Sum: same shape, canSplit(mid) counts the parts
// Aggressive Cows: maximize the minimum distance, the check is greedy placement
🎯 Practice: Koko Eating Bananas, Capacity to Ship Packages, Split Array Largest Sum, Aggressive Cows, Minimum Days to Make Bouquets, Sqrt(x), Find Smallest Divisor.
5.4 Rotated sorted array
// Search in Rotated Sorted Array (distinct values)
public int search(int[] a, int target) {
    int lo = 0, hi = a.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        if (a[lo] <= a[mid]) {                    // left half sorted
            if (a[lo] <= target && target < a[mid]) hi = mid - 1; else lo = mid + 1;
        } else {                                  // right half sorted
            if (a[mid] < target && target <= a[hi]) lo = mid + 1; else hi = mid - 1;
        }
    }
    return -1;
}

// Find Minimum in Rotated Sorted Array
int lo = 0, hi = a.length - 1;
while (lo < hi) {
    int mid = lo + (hi - lo) / 2;
    if (a[mid] > a[hi]) lo = mid + 1; else hi = mid;
}
return a[lo];
5.5 Binary search on a 2D matrix and peaks
// Search a 2D matrix with sorted rows where each row starts after the previous ends
int m = mat.length, n = mat[0].length, lo = 0, hi = m * n - 1;
while (lo <= hi) {
    int mid = lo + (hi - lo) / 2, v = mat[mid / n][mid % n];
    if (v == target) return true;
    if (v < target) lo = mid + 1; else hi = mid - 1;
}
return false;

// Find Peak Element: move toward the larger neighbor
int lo = 0, hi = a.length - 1;
while (lo < hi) {
    int mid = lo + (hi - lo) / 2;
    if (a[mid] < a[mid + 1]) lo = mid + 1; else hi = mid;
}
return lo;
✅ Binary search checklist: (1) lo <= hi pairs with hi = mid - 1, while lo < hi pairs with hi = mid. (2) Compute mid as lo + (hi - lo) / 2. (3) Make sure every branch shrinks the range, otherwise you get an infinite loop.
📚 Part 6: Stack, Queue, Deque Patterns
6.1 🏔️ Monotonic Stack
🔍 Signals: next greater or smaller element, previous smaller, histogram areas, stock span. 🛠️ Idea: keep a stack of indices whose values are monotonic. When a new value breaks the order, pop and resolve the popped elements.
// Next Greater Element (to the right), -1 if none
public int[] nextGreater(int[] a) {
    int n = a.length;
    int[] res = new int[n];
    Arrays.fill(res, -1);
    Deque<Integer> st = new ArrayDeque<>();       // indices, values decreasing
    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && a[st.peek()] < a[i]) res[st.pop()] = a[i];
        st.push(i);
    }
    return res;
}

// Daily Temperatures: days until a warmer day
public int[] dailyTemperatures(int[] t) {
    int[] res = new int[t.length];
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < t.length; i++) {
        while (!st.isEmpty() && t[st.peek()] < t[i]) {
            int j = st.pop();
            res[j] = i - j;
        }
        st.push(i);
    }
    return res;
}

// Largest Rectangle in Histogram (sentinel 0 at the end flushes the stack)
public int largestRectangleArea(int[] h) {
    Deque<Integer> st = new ArrayDeque<>();
    int n = h.length, best = 0;
    for (int i = 0; i <= n; i++) {
        int cur = (i == n) ? 0 : h[i];
        while (!st.isEmpty() && h[st.peek()] > cur) {
            int height = h[st.pop()];
            int left = st.isEmpty() ? -1 : st.peek();
            best = Math.max(best, height * (i - left - 1));
        }
        st.push(i);
    }
    return best;
}
💡 Circular array: loop i from 0 to 2n-1 and use a[i % n].
🎯 Practice: Next Greater Element I and II, Daily Temperatures, Largest Rectangle in Histogram, Maximal Rectangle, Trapping Rain Water (stack version), Online Stock Span, Remove K Digits.
6.2 🧾 Stack for matching and evaluation
// Valid Parentheses
public boolean isValid(String s) {
    Deque<Character> st = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '[' || c == '{') st.push(c);
        else {
            if (st.isEmpty()) return false;
            char o = st.pop();
            if ((c == ')' && o != '(') || (c == ']' && o != '[') || (c == '}' && o != '{')) return false;
        }
    }
    return st.isEmpty();
}

// Evaluate Reverse Polish Notation (numbers push, operators pop two)
// pop b first, then a, compute a op b, push the result
🎯 Practice: Valid Parentheses, Decode String, Basic Calculator I and II, Evaluate RPN, Simplify Path, Longest Valid Parentheses.
6.3 ↔️ Monotonic Deque (sliding window maximum)
public int[] maxSlidingWindow(int[] a, int k) {
    int n = a.length;
    int[] res = new int[n - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();        // indices, values decreasing
    for (int i = 0; i < n; i++) {
        while (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();   // out of window
        while (!dq.isEmpty() && a[dq.peekLast()] < a[i]) dq.pollLast();    // smaller are useless
        dq.offerLast(i);
        if (i >= k - 1) res[i - k + 1] = a[dq.peekFirst()];
    }
    return res;
}
6.4 🧱 Min Stack (design)
class MinStack {
    private Deque<int[]> st = new ArrayDeque<>();      // {value, minSoFar}
    public void push(int x) {
        int min = st.isEmpty() ? x : Math.min(x, st.peek()[1]);
        st.push(new int[]{x, min});
    }
    public void pop() { st.pop(); }
    public int top() { return st.peek()[0]; }
    public int getMin() { return st.peek()[1]; }
}
6.5 🔁 Queue using two stacks and BFS queue
class MyQueue {
    Deque<Integer> in = new ArrayDeque<>(), out = new ArrayDeque<>();
    void push(int x) { in.push(x); }
    int pop() { peek(); return out.pop(); }
    int peek() {
        if (out.isEmpty()) while (!in.isEmpty()) out.push(in.pop());
        return out.peek();
    }
    boolean empty() { return in.isEmpty() && out.isEmpty(); }
}
🏔️ Part 7: Heap / Priority Queue Patterns
7.1 🥇 Top-K elements
🔍 Signals: K largest, K smallest, K most frequent, K closest. 🛠️ Rule: for the K largest keep a min-heap of size K (the smallest of the best K sits on top, ready to be evicted). O(n log k).
// Kth Largest Element
public int findKthLargest(int[] a, int k) {
    PriorityQueue<Integer> pq = new PriorityQueue<>();
    for (int x : a) {
        pq.offer(x);
        if (pq.size() > k) pq.poll();
    }
    return pq.peek();
}

// Top K Frequent Elements
public int[] topKFrequent(int[] a, int k) {
    Map<Integer, Integer> cnt = new HashMap<>();
    for (int x : a) cnt.merge(x, 1, Integer::sum);
    PriorityQueue<Integer> pq = new PriorityQueue<>((x, y) -> Integer.compare(cnt.get(x), cnt.get(y)));
    for (int x : cnt.keySet()) {
        pq.offer(x);
        if (pq.size() > k) pq.poll();
    }
    int[] res = new int[k];
    for (int i = k - 1; i >= 0; i--) res[i] = pq.poll();
    return res;
}

// K Closest Points to Origin: max-heap by distance, keep size k
PriorityQueue<int[]> pq = new PriorityQueue<>((p, q) -> Integer.compare(q[0]*q[0] + q[1]*q[1], p[0]*p[0] + p[1]*p[1]));
💡 Quick Select finds the kth element in O(n) average: partition around a pivot and recurse into one side only.
7.2 ⚖️ Two Heaps (running median)
class MedianFinder {
    PriorityQueue<Integer> lo = new PriorityQueue<>(Collections.reverseOrder()); // max-heap, smaller half
    PriorityQueue<Integer> hi = new PriorityQueue<>();                           // min-heap, larger half
    public void addNum(int x) {
        lo.offer(x);
        hi.offer(lo.poll());                 // keep every lo element <= every hi element
        if (hi.size() > lo.size()) lo.offer(hi.poll());   // lo holds the extra when odd
    }
    public double findMedian() {
        return lo.size() > hi.size() ? lo.peek() : (lo.peek() + hi.peek()) / 2.0;
    }
}
7.3 🔗 K-Way Merge
// Merge K Sorted Lists
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>((x, y) -> Integer.compare(x.val, y.val));
    for (ListNode h : lists) if (h != null) pq.offer(h);
    ListNode dummy = new ListNode(0), tail = dummy;
    while (!pq.isEmpty()) {
        ListNode n = pq.poll();
        tail.next = n; tail = n;
        if (n.next != null) pq.offer(n.next);
    }
    return dummy.next;
}
🎯 Practice: Merge K Sorted Lists, Kth Smallest in Sorted Matrix, Smallest Range Covering K Lists, Find K Pairs with Smallest Sums.
7.4 📋 Greedy with a heap
// Task Scheduler (math version): idle slots are decided by the most frequent task
public int leastInterval(char[] tasks, int n) {
    int[] f = new int[26];
    for (char c : tasks) f[c - 'A']++;
    int max = 0, cntMax = 0;
    for (int x : f) max = Math.max(max, x);
    for (int x : f) if (x == max) cntMax++;
    return Math.max(tasks.length, (max - 1) * (n + 1) + cntMax);
}

// Meeting Rooms II with a min-heap of end times
Arrays.sort(iv, (x, y) -> Integer.compare(x[0], y[0]));
PriorityQueue<Integer> ends = new PriorityQueue<>();
for (int[] m : iv) {
    if (!ends.isEmpty() && ends.peek() <= m[0]) ends.poll();   // reuse a room
    ends.offer(m[1]);
}
return ends.size();
🎯 Practice: Task Scheduler, Reorganize String, IPO, Last Stone Weight, Meeting Rooms II, Furthest Building You Can Reach.
🔗 Part 8: Linked List Patterns
class ListNode {
    int val; ListNode next;
    ListNode(int v) { val = v; }
}
8.1 🔃 Reverse a list (iterative)
public ListNode reverseList(ListNode head) {
    ListNode prev = null, cur = head;
    while (cur != null) {
        ListNode next = cur.next;   // save
        cur.next = prev;            // flip
        prev = cur;                 // advance prev
        cur = next;                 // advance cur
    }
    return prev;
}
Recursive version: ListNode r = reverseList(head.next); head.next.next = head; head.next = null; return r;
8.2 🧰 Dummy node (when the head can change)
// Remove Nth Node From End: gap of n between two pointers
public ListNode removeNthFromEnd(ListNode head, int n) {
    ListNode dummy = new ListNode(0);
    dummy.next = head;
    ListNode fast = dummy, slow = dummy;
    for (int i = 0; i < n; i++) fast = fast.next;
    while (fast.next != null) { fast = fast.next; slow = slow.next; }
    slow.next = slow.next.next;
    return dummy.next;
}

// Merge Two Sorted Lists
public ListNode mergeTwoLists(ListNode a, ListNode b) {
    ListNode dummy = new ListNode(0), t = dummy;
    while (a != null && b != null) {
        if (a.val <= b.val) { t.next = a; a = a.next; }
        else { t.next = b; b = b.next; }
        t = t.next;
    }
    t.next = (a != null) ? a : b;
    return dummy.next;
}
8.3 🐢🐇 Fast and slow pointers
// Cycle detection and cycle start (Floyd)
public ListNode detectCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {                  // met inside the cycle
            ListNode p = head;
            while (p != slow) { p = p.next; slow = slow.next; }
            return p;                        // entry of the cycle
        }
    }
    return null;
}

// Middle of the list: when fast reaches the end, slow is at the middle
ListNode slow = head, fast = head;
while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
return slow;

// Palindrome Linked List: find middle, reverse the second half, compare
public boolean isPalindrome(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
    ListNode second = reverseList(slow);
    for (ListNode a = head, b = second; b != null; a = a.next, b = b.next)
        if (a.val != b.val) return false;
    return true;
}
💡 Find Duplicate Number uses the same cycle idea on an array: treat a[i] as the next pointer.
🎯 Practice: Reverse Linked List I and II, Reverse Nodes in K-Group, Reorder List, Remove Nth From End, Linked List Cycle I and II, Intersection of Two Lists, Add Two Numbers, Sort List (merge sort), Copy List with Random Pointer, LRU Cache.
🌳 Part 9: Tree Patterns
class TreeNode {
    int val; TreeNode left, right;
    TreeNode(int v) { val = v; }
}
9.1 🌲 DFS traversals
// Recursive (pre-order: root, left, right; in-order: left, root, right; post-order: left, right, root)
void inorder(TreeNode n, List<Integer> res) {
    if (n == null) return;
    inorder(n.left, res);
    res.add(n.val);
    inorder(n.right, res);
}

// Iterative in-order with an explicit stack
public List<Integer> inorderIter(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    Deque<TreeNode> st = new ArrayDeque<>();
    TreeNode cur = root;
    while (cur != null || !st.isEmpty()) {
        while (cur != null) { st.push(cur); cur = cur.left; }
        cur = st.pop();
        res.add(cur.val);
        cur = cur.right;
    }
    return res;
}

// Maximum Depth
int maxDepth(TreeNode n) { return n == null ? 0 : 1 + Math.max(maxDepth(n.left), maxDepth(n.right)); }

// Path Sum (root to leaf)
boolean hasPathSum(TreeNode n, int sum) {
    if (n == null) return false;
    if (n.left == null && n.right == null) return sum == n.val;
    return hasPathSum(n.left, sum - n.val) || hasPathSum(n.right, sum - n.val);
}
9.2 🌊 BFS level order
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;
    Queue<TreeNode> q = new ArrayDeque<>();
    q.offer(root);
    while (!q.isEmpty()) {
        int size = q.size();                     // nodes on this level
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode n = q.poll();
            level.add(n.val);
            if (n.left != null) q.offer(n.left);
            if (n.right != null) q.offer(n.right);
        }
        res.add(level);
    }
    return res;
}
🎯 Variations: Right Side View (last node per level), Zigzag (reverse alternate levels), Minimum Depth (first leaf), Level Averages.
9.3 🧠 Tree DP: return one thing, update another
🔍 Signals: the answer at a node uses both subtrees, but the value returned to the parent uses only one side.
// Diameter of Binary Tree
int best = 0;
int height(TreeNode n) {
    if (n == null) return 0;
    int l = height(n.left), r = height(n.right);
    best = Math.max(best, l + r);            // path through this node
    return 1 + Math.max(l, r);               // only one branch goes up
}

// Maximum Path Sum (ignore negative branches)
int ans = Integer.MIN_VALUE;
int gain(TreeNode n) {
    if (n == null) return 0;
    int l = Math.max(0, gain(n.left)), r = Math.max(0, gain(n.right));
    ans = Math.max(ans, n.val + l + r);
    return n.val + Math.max(l, r);
}
🎯 Practice: Diameter, Max Path Sum, Balanced Binary Tree, House Robber III, Longest Univalue Path, Binary Tree Cameras.
9.4 🔍 BST properties
// Validate BST with long bounds (values can be Integer.MIN_VALUE)
boolean isValid(TreeNode n, long lo, long hi) {
    if (n == null) return true;
    if (n.val <= lo || n.val >= hi) return false;
    return isValid(n.left, lo, n.val) && isValid(n.right, n.val, hi);
}
// call: isValid(root, Long.MIN_VALUE, Long.MAX_VALUE)

// Kth Smallest in BST: in-order traversal visits values in sorted order
// Search in BST: go left if target < node, else right, O(h)
// Insert in BST: recurse to the null spot and attach a new node
9.5 🧬 Lowest Common Ancestor
// Binary tree LCA
public TreeNode lca(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    TreeNode l = lca(root.left, p, q), r = lca(root.right, p, q);
    if (l != null && r != null) return root;   // p and q are on different sides
    return l != null ? l : r;
}
// BST version: if both values < root go left, if both > root go right, else root is the LCA
9.6 🏗️ Construct a tree from traversals
int pi = 0;
Map<Integer, Integer> idx = new HashMap<>();
public TreeNode buildTree(int[] pre, int[] in) {
    for (int i = 0; i < in.length; i++) idx.put(in[i], i);
    return build(pre, 0, in.length - 1);
}
TreeNode build(int[] pre, int l, int r) {
    if (l > r) return null;
    TreeNode root = new TreeNode(pre[pi++]);   // pre-order: next value is the root
    int m = idx.get(root.val);                 // split point in in-order
    root.left = build(pre, l, m - 1);
    root.right = build(pre, m + 1, r);
    return root;
}
9.7 🔤 Trie
class Trie {
    class Node { Node[] next = new Node[26]; boolean end; }
    Node root = new Node();
    void insert(String w) {
        Node cur = root;
        for (char c : w.toCharArray()) {
            if (cur.next[c - 'a'] == null) cur.next[c - 'a'] = new Node();
            cur = cur.next[c - 'a'];
        }
        cur.end = true;
    }
    boolean search(String w) { Node n = find(w); return n != null && n.end; }
    boolean startsWith(String p) { return find(p) != null; }
    Node find(String s) {
        Node cur = root;
        for (char c : s.toCharArray()) {
            cur = cur.next[c - 'a'];
            if (cur == null) return null;
        }
        return cur;
    }
}
🎯 Practice: Implement Trie, Word Search II, Design Add and Search Words, Longest Word in Dictionary, Replace Words.
9.8 🌿 Fenwick Tree (BIT) for range sums with updates
class BIT {
    int[] t;
    BIT(int n) { t = new int[n + 1]; }
    void update(int i, int delta) { for (i++; i < t.length; i += i & -i) t[i] += delta; }
    int query(int i) { int s = 0; for (i++; i > 0; i -= i & -i) s += t[i]; return s; }   // sum of [0..i]
    int range(int l, int r) { return query(r) - (l > 0 ? query(l - 1) : 0); }
}
✅ Tree checklist: (1) Handle null first. (2) Decide what each call returns. (3) Pre-order passes info down, post-order brings info up. (4) For skewed trees prefer iterative to avoid stack overflow.
🕸️ Part 10: Graph Patterns
10.1 🗺️ Representation
// Unweighted: adjacency list
List<List<Integer>> g = new ArrayList<>();
for (int i = 0; i < n; i++) g.add(new ArrayList<>());
g.get(u).add(v);
g.get(v).add(u);                  // only for undirected graphs

// Weighted: each edge is {neighbor, weight}
List<List<int[]>> wg = new ArrayList<>();
for (int i = 0; i < n; i++) wg.add(new ArrayList<>());
wg.get(u).add(new int[]{v, w});

// Grid directions
int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
Representation
Space
Best for
adjacency list
O(V+E)
almost every problem
adjacency matrix
O(V^2)
dense graphs, Floyd-Warshall
edge list
O(E)
Kruskal, Bellman-Ford
10.2 🏝️ DFS and flood fill
🔍 Signals: connected components, count islands, grid regions, path existence.
// Number of Islands
public int numIslands(char[][] g) {
    int count = 0;
    for (int i = 0; i < g.length; i++)
        for (int j = 0; j < g[0].length; j++)
            if (g[i][j] == '1') { count++; sink(g, i, j); }
    return count;
}
void sink(char[][] g, int i, int j) {
    if (i < 0 || j < 0 || i >= g.length || j >= g[0].length || g[i][j] != '1') return;
    g[i][j] = '0';                    // mark visited
    sink(g, i + 1, j); sink(g, i - 1, j); sink(g, i, j + 1); sink(g, i, j - 1);
}

// DFS on an adjacency list with a visited array
void dfs(int u, List<List<Integer>> g, boolean[] vis) {
    vis[u] = true;
    for (int v : g.get(u)) if (!vis[v]) dfs(v, g, vis);
}
🎯 Practice: Number of Islands, Max Area of Island, Surrounded Regions, Pacific Atlantic Water Flow, Clone Graph, Number of Provinces, Flood Fill.
10.3 🌊 BFS (shortest path in unweighted graphs, multi-source)
🔍 Signals: minimum steps, minimum moves, spreading from several sources at once.
// Rotting Oranges: multi-source BFS, each BFS layer is one minute
public int orangesRotting(int[][] g) {
    int m = g.length, n = g[0].length, fresh = 0;
    Queue<int[]> q = new ArrayDeque<>();
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++) {
            if (g[i][j] == 2) q.offer(new int[]{i, j});
            else if (g[i][j] == 1) fresh++;
        }
    int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
    int minutes = 0;
    while (!q.isEmpty() && fresh > 0) {
        int size = q.size();
        for (int k = 0; k < size; k++) {
            int[] c = q.poll();
            for (int[] d : dirs) {
                int r = c[0] + d[0], col = c[1] + d[1];
                if (r >= 0 && col >= 0 && r < m && col < n && g[r][col] == 1) {
                    g[r][col] = 2; fresh--;
                    q.offer(new int[]{r, col});
                }
            }
        }
        minutes++;
    }
    return fresh == 0 ? minutes : -1;
}
💡 Word Ladder: each word is a node, two words are connected if they differ by one letter. BFS from the start word counts the shortest transformation. Mark visited when you push into the queue, not when you pop.
🎯 Practice: Rotting Oranges, 01 Matrix, Word Ladder, Shortest Path in Binary Matrix, Open the Lock, Walls and Gates.
10.4 🤝 Union-Find (DSU)
🔍 Signals: merge groups, are two nodes connected, detect a cycle in an undirected graph, Kruskal.
class DSU {
    int[] parent, rank;
    int comps;
    DSU(int n) {
        parent = new int[n]; rank = new int[n]; comps = n;
        for (int i = 0; i < n; i++) parent[i] = i;
    }
    int find(int x) { return parent[x] == x ? x : (parent[x] = find(parent[x])); }   // path compression
    boolean union(int a, int b) {
        int x = find(a), y = find(b);
        if (x == y) return false;                 // already connected: this edge makes a cycle
        if (rank[x] < rank[y]) { int t = x; x = y; y = t; }
        parent[y] = x;
        if (rank[x] == rank[y]) rank[x]++;
        comps--;
        return true;
    }
}
// Redundant Connection: the first edge where union() returns false is the answer
🎯 Practice: Number of Provinces, Redundant Connection, Accounts Merge, Graph Valid Tree, Number of Islands II, Most Stones Removed.
10.5 📜 Topological Sort (Kahn's algorithm)
🔍 Signals: prerequisites, build order, task dependencies, "is there a valid order". If not all nodes are processed, there is a cycle.
public int[] findOrder(int n, int[][] pre) {
    List<List<Integer>> g = new ArrayList<>();
    for (int i = 0; i < n; i++) g.add(new ArrayList<>());
    int[] indeg = new int[n];
    for (int[] p : pre) { g.get(p[1]).add(p[0]); indeg[p[0]]++; }   // p[1] must come before p[0]
    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (indeg[i] == 0) q.offer(i);
    int[] order = new int[n];
    int k = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        order[k++] = u;
        for (int v : g.get(u)) if (--indeg[v] == 0) q.offer(v);
    }
    return k == n ? order : new int[0];
}
🎯 Practice: Course Schedule I and II, Alien Dictionary, Parallel Courses, Sequence Reconstruction.
10.6 🛣️ Dijkstra (non-negative weights)
public int[] dijkstra(List<List<int[]>> g, int src, int n) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[1], b[1]));   // {node, dist}
    pq.offer(new int[]{src, 0});
    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        int u = cur[0], d = cur[1];
        if (d > dist[u]) continue;                 // stale entry
        for (int[] e : g.get(u)) {
            int v = e[0], w = e[1];
            if (d + w < dist[v]) {
                dist[v] = d + w;
                pq.offer(new int[]{v, dist[v]});
            }
        }
    }
    return dist;
}
Time O(E log V). It fails with negative edges, use Bellman-Ford instead.
🎯 Practice: Network Delay Time, Path With Minimum Effort, Cheapest Flights Within K Stops (Bellman-Ford style), Swim in Rising Water.
10.7 🔔 Bellman-Ford and Floyd-Warshall
// Bellman-Ford: relax all edges V-1 times (edges as {u, v, w}). Works with negative weights.
int[] dist = new int[n];
Arrays.fill(dist, Integer.MAX_VALUE);
dist[src] = 0;
for (int i = 0; i < n - 1; i++)
    for (int[] e : edges)
        if (dist[e[0]] != Integer.MAX_VALUE && dist[e[0]] + e[2] < dist[e[1]])
            dist[e[1]] = dist[e[0]] + e[2];
// one more pass that still improves something means a negative cycle

// Floyd-Warshall: all pairs, O(V^3). dist[i][j] starts as the edge weight or a large value.
for (int k = 0; k < n; k++)
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (dist[i][k] + dist[k][j] < dist[i][j]) dist[i][j] = dist[i][k] + dist[k][j];
💡 Use a large value like 1_000_000_000 (not Integer.MAX_VALUE) in Floyd-Warshall so that the sum does not overflow.
10.8 🌉 Minimum Spanning Tree (Kruskal)
// edges as {u, v, w}: sort by weight, add an edge if it joins two different components
Arrays.sort(edges, (a, b) -> Integer.compare(a[2], b[2]));
DSU dsu = new DSU(n);
int cost = 0, used = 0;
for (int[] e : edges) {
    if (dsu.union(e[0], e[1])) { cost += e[2]; used++; }
    if (used == n - 1) break;
}
🎯 Practice: Min Cost to Connect All Points (Prim or Kruskal), Connecting Cities With Minimum Cost.
10.9 🎨 Bipartite check and cycle detection
// Is Graph Bipartite: BFS two-coloring
public boolean isBipartite(int[][] graph) {
    int n = graph.length;
    int[] color = new int[n];                 // 0 = unvisited, 1 and -1 = the two colors
    for (int s = 0; s < n; s++) {
        if (color[s] != 0) continue;
        Queue<Integer> q = new ArrayDeque<>();
        q.offer(s); color[s] = 1;
        while (!q.isEmpty()) {
            int u = q.poll();
            for (int v : graph[u]) {
                if (color[v] == 0) { color[v] = -color[u]; q.offer(v); }
                else if (color[v] == color[u]) return false;
            }
        }
    }
    return true;
}

// Cycle in a DIRECTED graph: DFS with states 0 = new, 1 = on current path, 2 = done
boolean hasCycle(int u, List<List<Integer>> g, int[] state) {
    state[u] = 1;
    for (int v : g.get(u)) {
        if (state[v] == 1) return true;
        if (state[v] == 0 && hasCycle(v, g, state)) return true;
    }
    state[u] = 2;
    return false;
}
10.10 ⚡ Tarjan: bridges (critical connections)
int timer = 0;
int[] disc, low;
List<List<Integer>> bridges = new ArrayList<>();

void dfs(int u, int parent, List<List<Integer>> g) {
    disc[u] = low[u] = ++timer;
    for (int v : g.get(u)) {
        if (v == parent) continue;
        if (disc[v] == 0) {
            dfs(v, u, g);
            low[u] = Math.min(low[u], low[v]);
            if (low[v] > disc[u]) bridges.add(Arrays.asList(u, v));   // edge u-v is a bridge
        } else {
            low[u] = Math.min(low[u], disc[v]);                         // back edge
        }
    }
}
✅ Graph checklist: (1) Directed or undirected? (2) Weighted or not? (3) Mark visited at the right moment (BFS: on push). (4) Disconnected graphs need a loop over all start nodes. (5) Use the shortest-path algorithm that fits the weights.
🧠 Part 11: Backtracking Patterns
🔍 Signals: generate all subsets, permutations, combinations, partitions, or place items under constraints. 🛠️ Template: choose, explore, un-choose.
void backtrack(state, choices) {
    if (goalReached) { save a COPY of the path; return; }
    for (choice : choices) {
        if (!valid(choice)) continue;     // prune early
        make(choice);                     // choose
        backtrack(next state);            // explore
        undo(choice);                     // un-choose
    }
}
11.1 🎲 Subsets, permutations, combination sum
// Subsets: every prefix path is an answer
public List<List<Integer>> subsets(int[] a) {
    List<List<Integer>> res = new ArrayList<>();
    dfs(a, 0, new ArrayList<>(), res);
    return res;
}
void dfs(int[] a, int start, List<Integer> path, List<List<Integer>> res) {
    res.add(new ArrayList<>(path));
    for (int i = start; i < a.length; i++) {
        path.add(a[i]);
        dfs(a, i + 1, path, res);
        path.remove(path.size() - 1);
    }
}

// Permutations: a used[] array instead of a start index
void permute(int[] a, boolean[] used, List<Integer> path, List<List<Integer>> res) {
    if (path.size() == a.length) { res.add(new ArrayList<>(path)); return; }
    for (int i = 0; i < a.length; i++) {
        if (used[i]) continue;
        used[i] = true; path.add(a[i]);
        permute(a, used, path, res);
        path.remove(path.size() - 1); used[i] = false;
    }
}

// Combination Sum (reuse allowed): recurse with the same index i
void combo(int[] a, int start, int remain, List<Integer> path, List<List<Integer>> res) {
    if (remain == 0) { res.add(new ArrayList<>(path)); return; }
    for (int i = start; i < a.length; i++) {
        if (a[i] > remain) continue;       // sort first and use break for more pruning
        path.add(a[i]);
        combo(a, i, remain - a[i], path, res);      // i, not i + 1
        path.remove(path.size() - 1);
    }
}
11.2 ♻️ Handling duplicates
// Subsets II: sort first, then skip equal values at the same depth
Arrays.sort(a);
void dfs(int[] a, int start, List<Integer> path, List<List<Integer>> res) {
    res.add(new ArrayList<>(path));
    for (int i = start; i < a.length; i++) {
        if (i > start && a[i] == a[i - 1]) continue;     // same value already tried at this level
        path.add(a[i]);
        dfs(a, i + 1, path, res);
        path.remove(path.size() - 1);
    }
}
// Permutations II: sort, and skip if a[i]==a[i-1] and !used[i-1]
11.3 ♟️ N-Queens (constraint pruning)
int count = 0;
boolean[] cols, d1, d2;                    // d1: r - c + n - 1, d2: r + c
public int totalNQueens(int n) {
    cols = new boolean[n]; d1 = new boolean[2 * n]; d2 = new boolean[2 * n];
    place(0, n);
    return count;
}
void place(int r, int n) {
    if (r == n) { count++; return; }
    for (int c = 0; c < n; c++) {
        if (cols[c] || d1[r - c + n - 1] || d2[r + c]) continue;
        cols[c] = d1[r - c + n - 1] = d2[r + c] = true;
        place(r + 1, n);
        cols[c] = d1[r - c + n - 1] = d2[r + c] = false;
    }
}
11.4 🔤 Word Search (grid backtracking)
public boolean exist(char[][] b, String w) {
    for (int i = 0; i < b.length; i++)
        for (int j = 0; j < b[0].length; j++)
            if (search(b, w, i, j, 0)) return true;
    return false;
}
boolean search(char[][] b, String w, int i, int j, int k) {
    if (k == w.length()) return true;
    if (i < 0 || j < 0 || i >= b.length || j >= b[0].length || b[i][j] != w.charAt(k)) return false;
    char tmp = b[i][j];
    b[i][j] = '#';                                   // mark
    boolean ok = search(b, w, i + 1, j, k + 1) || search(b, w, i - 1, j, k + 1)
              || search(b, w, i, j + 1, k + 1) || search(b, w, i, j - 1, k + 1);
    b[i][j] = tmp;                                   // restore
    return ok;
}
11.5 ✂️ Partitioning and generation
// Palindrome Partitioning: try every prefix that is a palindrome
void part(String s, int start, List<String> path, List<List<String>> res) {
    if (start == s.length()) { res.add(new ArrayList<>(path)); return; }
    for (int end = start; end < s.length(); end++) {
        if (isPal(s, start, end)) {
            path.add(s.substring(start, end + 1));
            part(s, end + 1, path, res);
            path.remove(path.size() - 1);
        }
    }
}
boolean isPal(String s, int i, int j) {
    while (i < j) if (s.charAt(i++) != s.charAt(j--)) return false;
    return true;
}

// Generate Parentheses: add '(' while open < n, add ')' while close < open
void gen(int open, int close, int n, StringBuilder sb, List<String> res) {
    if (sb.length() == 2 * n) { res.add(sb.toString()); return; }
    if (open < n)      { sb.append('('); gen(open + 1, close, n, sb, res); sb.deleteCharAt(sb.length() - 1); }
    if (close < open)  { sb.append(')'); gen(open, close + 1, n, sb, res); sb.deleteCharAt(sb.length() - 1); }
}
🎯 Practice: Subsets I and II, Permutations I and II, Combination Sum I to III, Letter Combinations of a Phone Number, N-Queens, Sudoku Solver, Word Search, Palindrome Partitioning, Restore IP Addresses, Generate Parentheses.
✅ Backtracking checklist: (1) Always save new ArrayList<>(path). (2) Undo every change after the recursive call. (3) Sort and skip duplicates for repeated inputs. (4) Prune as early as possible, that is where the speed comes from.
📈 Part 12: Dynamic Programming Patterns
12.1 🧩 The 5-step DP framework
Step
Question to answer
Example (House Robber)
1. State
what does dp[i] mean?
best money using houses 0..i
2. Transition
how does dp[i] come from smaller states?
dp[i] = max(dp[i-1], dp[i-2] + a[i])
3. Base case
smallest answers you know
dp[0] = a[0]
4. Order
which direction fills the table
left to right
5. Answer
which cell is the result
dp[n-1]
🔍 Signals for DP: count the ways, minimum or maximum cost, is it possible, overlapping subproblems, choices at each step (take or skip).
Top-down (memoization) is easier to write: write the recursion, then cache. Bottom-up (tabulation) is faster and lets you compress space with rolling variables.
// Memoization pattern
int[] memo;
int fib(int n) {
    if (n <= 1) return n;
    if (memo[n] != -1) return memo[n];
    return memo[n] = fib(n - 1) + fib(n - 2);
}
// before the call: memo = new int[n + 1]; Arrays.fill(memo, -1);
12.2 🪜 1D DP
// Climbing Stairs / Fibonacci with O(1) space
int a = 1, b = 1;
for (int i = 2; i <= n; i++) { int c = a + b; a = b; b = c; }
return b;

// House Robber
int prev2 = 0, prev1 = 0;
for (int x : a) {
    int cur = Math.max(prev1, prev2 + x);     // skip this house, or rob it
    prev2 = prev1; prev1 = cur;
}
return prev1;

// Decode Ways
public int numDecodings(String s) {
    int n = s.length();
    int[] dp = new int[n + 1];
    dp[0] = 1;
    dp[1] = s.charAt(0) == '0' ? 0 : 1;
    for (int i = 2; i <= n; i++) {
        int one = s.charAt(i - 1) - '0';
        int two = Integer.parseInt(s.substring(i - 2, i));
        if (one >= 1) dp[i] += dp[i - 1];
        if (two >= 10 && two <= 26) dp[i] += dp[i - 2];
    }
    return dp[n];
}

// Word Break
public boolean wordBreak(String s, List<String> dict) {
    Set<String> set = new HashSet<>(dict);
    boolean[] dp = new boolean[s.length() + 1];
    dp[0] = true;
    for (int i = 1; i <= s.length(); i++)
        for (int j = 0; j < i; j++)
            if (dp[j] && set.contains(s.substring(j, i))) { dp[i] = true; break; }
    return dp[s.length()];
}
🎯 Practice: Climbing Stairs, House Robber I and II, Decode Ways, Word Break, Min Cost Climbing Stairs, Maximum Product Subarray, Longest Palindromic Substring.
12.3 🎒 0/1 Knapsack (each item once)
🔍 Signals: choose a subset, each item used at most once, target sum or capacity. 🛠️ Rule: in the 1D version loop capacity downward so an item is not reused.
// Classic 0/1 knapsack
int[] dp = new int[W + 1];
for (int i = 0; i < n; i++)
    for (int w = W; w >= wt[i]; w--)
        dp[w] = Math.max(dp[w], dp[w - wt[i]] + val[i]);
return dp[W];

// Partition Equal Subset Sum
public boolean canPartition(int[] a) {
    int sum = 0;
    for (int x : a) sum += x;
    if (sum % 2 != 0) return false;
    int target = sum / 2;
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;
    for (int x : a)
        for (int t = target; t >= x; t--) dp[t] |= dp[t - x];
    return dp[target];
}
🎯 Practice: Subset Sum, Partition Equal Subset Sum, Target Sum, Last Stone Weight II, Ones and Zeroes.
12.4 ♾️ Unbounded Knapsack (items reusable)
🛠️ Rule: loop capacity upward. For counting combinations put the coin loop on the outside. For counting permutations put the amount loop outside.
// Coin Change: minimum coins
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);               // acts as infinity
    dp[0] = 0;
    for (int a = 1; a <= amount; a++)
        for (int c : coins)
            if (c <= a) dp[a] = Math.min(dp[a], dp[a - c] + 1);
    return dp[amount] > amount ? -1 : dp[amount];
}

// Coin Change II: number of combinations
int[] dp = new int[amount + 1];
dp[0] = 1;
for (int c : coins)
    for (int a = c; a <= amount; a++) dp[a] += dp[a - c];
return dp[amount];
🎯 Practice: Coin Change I and II, Perfect Squares, Rod Cutting, Combination Sum IV.
12.5 🔡 LCS and Edit Distance (two strings)
// Longest Common Subsequence
public int lcs(String a, String b) {
    int m = a.length(), n = b.length();
    int[][] dp = new int[m + 1][n + 1];
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++)
            dp[i][j] = a.charAt(i - 1) == b.charAt(j - 1)
                     ? dp[i - 1][j - 1] + 1
                     : Math.max(dp[i - 1][j], dp[i][j - 1]);
    return dp[m][n];
}

// Edit Distance (insert, delete, replace)
public int minDistance(String a, String b) {
    int m = a.length(), n = b.length();
    int[][] dp = new int[m + 1][n + 1];
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++)
            if (a.charAt(i - 1) == b.charAt(j - 1)) dp[i][j] = dp[i - 1][j - 1];
            else dp[i][j] = 1 + Math.min(dp[i - 1][j - 1], Math.min(dp[i - 1][j], dp[i][j - 1]));
    return dp[m][n];
}
💡 Related: Longest Palindromic Subsequence = LCS of s and reverse(s). Shortest Common Supersequence length = m + n - LCS.
🎯 Practice: LCS, Edit Distance, Longest Palindromic Subsequence, Distinct Subsequences, Interleaving String, Wildcard Matching, Regular Expression Matching.
12.6 📈 Longest Increasing Subsequence
// O(n log n): tails[i] = smallest tail of an increasing subsequence of length i+1
public int lengthOfLIS(int[] a) {
    List<Integer> tails = new ArrayList<>();
    for (int x : a) {
        int i = Collections.binarySearch(tails, x);
        if (i < 0) i = -(i + 1);                 // insertion point
        if (i == tails.size()) tails.add(x); else tails.set(i, x);
    }
    return tails.size();
}
// O(n^2) version: dp[i] = 1 + max(dp[j]) for j < i with a[j] < a[i]
🎯 Practice: LIS, Russian Doll Envelopes (sort by width asc, height desc, then LIS on height), Number of LIS, Largest Divisible Subset.
12.7 🧱 Grid DP
// Unique Paths with a 1D rolling array
int[] dp = new int[n];
Arrays.fill(dp, 1);
for (int i = 1; i < m; i++)
    for (int j = 1; j < n; j++) dp[j] += dp[j - 1];
return dp[n - 1];

// Minimum Path Sum (in place)
for (int i = 0; i < m; i++)
    for (int j = 0; j < n; j++) {
        if (i == 0 && j == 0) continue;
        int up = i > 0 ? g[i - 1][j] : Integer.MAX_VALUE;
        int left = j > 0 ? g[i][j - 1] : Integer.MAX_VALUE;
        g[i][j] += Math.min(up, left);
    }
return g[m - 1][n - 1];

// Maximal Square: dp[i][j] = side of the largest square with bottom-right corner at (i, j)
int best = 0;
int[][] dp = new int[m + 1][n + 1];
for (int i = 1; i <= m; i++)
    for (int j = 1; j <= n; j++)
        if (mat[i - 1][j - 1] == '1') {
            dp[i][j] = 1 + Math.min(dp[i - 1][j], Math.min(dp[i][j - 1], dp[i - 1][j - 1]));
            best = Math.max(best, dp[i][j]);
        }
return best * best;
🎯 Practice: Unique Paths I and II, Minimum Path Sum, Maximal Square, Triangle, Dungeon Game, Cherry Pickup.
12.8 🧮 Interval (range) DP
🔍 Signals: the answer for [l, r] comes from splitting at some k.
// Burst Balloons: think of k as the LAST balloon burst in [l, r]
public int maxCoins(int[] nums) {
    int n = nums.length;
    int[] v = new int[n + 2];
    v[0] = v[n + 1] = 1;
    for (int i = 0; i < n; i++) v[i + 1] = nums[i];
    int[][] dp = new int[n + 2][n + 2];
    for (int len = 1; len <= n; len++)
        for (int l = 1; l + len - 1 <= n; l++) {
            int r = l + len - 1;
            for (int k = l; k <= r; k++)
                dp[l][r] = Math.max(dp[l][r], dp[l][k - 1] + v[l - 1] * v[k] * v[r + 1] + dp[k + 1][r]);
        }
    return dp[1][n];
}
🎯 Practice: Burst Balloons, Matrix Chain Multiplication, Palindrome Partitioning II, Minimum Cost to Merge Stones, Strange Printer.
12.9 🎭 State machine DP (stocks)
// Best Time to Buy and Sell Stock with Cooldown
public int maxProfit(int[] p) {
    int hold = -p[0], sold = 0, rest = 0;
    for (int i = 1; i < p.length; i++) {
        int prevSold = sold;
        sold = hold + p[i];                    // sell today
        hold = Math.max(hold, rest - p[i]);    // keep holding, or buy from rest
        rest = Math.max(rest, prevSold);       // do nothing, or cool down after a sale
    }
    return Math.max(sold, rest);
}

// At most k transactions (covers Stock I, III and IV)
public int maxProfit(int k, int[] p) {
    int[] buy = new int[k + 1], sell = new int[k + 1];
    Arrays.fill(buy, -1_000_000_000);
    for (int price : p)
        for (int j = 1; j <= k; j++) {
            buy[j] = Math.max(buy[j], sell[j - 1] - price);
            sell[j] = Math.max(sell[j], buy[j] + price);
        }
    return sell[k];
}
// Stock II (unlimited transactions): add every positive difference p[i] - p[i-1]
12.10 🔢 Bitmask DP (n up to about 20)
// Travelling Salesman: dp[mask][last] = min cost having visited the set 'mask', ending at 'last'
int N = 1 << n;
int INF = 1_000_000_000;
int[][] dp = new int[N][n];
for (int[] row : dp) Arrays.fill(row, INF);
dp[1][0] = 0;                                   // start at city 0
for (int mask = 1; mask < N; mask++)
    for (int last = 0; last < n; last++) {
        if ((mask & (1 << last)) == 0 || dp[mask][last] == INF) continue;
        for (int next = 0; next < n; next++) {
            if ((mask & (1 << next)) != 0) continue;
            int nm = mask | (1 << next);
            dp[nm][next] = Math.min(dp[nm][next], dp[mask][last] + dist[last][next]);
        }
    }
int ans = INF;
for (int i = 1; i < n; i++) ans = Math.min(ans, dp[N - 1][i] + dist[i][0]);
🎯 Practice: Partition to K Equal Sum Subsets, Shortest Path Visiting All Nodes, Number of Ways to Wear Different Hats.
12.11 🗺️ DP pattern map
Pattern
State looks like
Typical problems
Linear
dp[i]
stairs, robber, decode ways
Knapsack
dp[i][w] or dp[w]
subset sum, coin change
Two strings
dp[i][j]
LCS, edit distance
Grid
dp[i][j]
paths, min path sum
Interval
dp[l][r]
burst balloons, palindromes
State machine
dp[i][state]
stocks
Bitmask
dp[mask][last]
TSP
Tree
(take, skip) per node
house robber III
Digit
dp[pos][tight][...]
count numbers with a property
✅ DP checklist: (1) Write the brute-force recursion first. (2) Find the repeated states. (3) Memoize. (4) Convert to a table. (5) Compress space if only the last row is needed. (6) Test on a tiny input by hand.
💰 Part 13: Greedy, Bits and Math
13.1 💰 Greedy
🔍 Signals: a locally best choice never hurts the global answer. Typical shape: sort, then sweep and pick. If you cannot argue why the greedy choice is safe (exchange argument), try DP instead.
// Jump Game: track the farthest reachable index
int far = 0;
for (int i = 0; i < a.length; i++) {
    if (i > far) return false;
    far = Math.max(far, i + a[i]);
}
return true;

// Jump Game II: minimum jumps (BFS by layers)
int jumps = 0, end = 0, far = 0;
for (int i = 0; i < a.length - 1; i++) {
    far = Math.max(far, i + a[i]);
    if (i == end) { jumps++; end = far; }
}
return jumps;

// Gas Station
int total = 0, tank = 0, start = 0;
for (int i = 0; i < gas.length; i++) {
    int d = gas[i] - cost[i];
    total += d; tank += d;
    if (tank < 0) { start = i + 1; tank = 0; }     // cannot start from anything up to i
}
return total >= 0 ? start : -1;

// Non-overlapping Intervals (min removals): sort by END time, keep the earliest ending
Arrays.sort(iv, (x, y) -> Integer.compare(x[1], y[1]));
int end = Integer.MIN_VALUE, removed = 0;
for (int[] v : iv) {
    if (v[0] >= end) end = v[1]; else removed++;
}
return removed;

// Candy: two passes (left to right, then right to left)
int n = r.length;
int[] c = new int[n];
Arrays.fill(c, 1);
for (int i = 1; i < n; i++) if (r[i] > r[i - 1]) c[i] = c[i - 1] + 1;
for (int i = n - 2; i >= 0; i--) if (r[i] > r[i + 1]) c[i] = Math.max(c[i], c[i + 1] + 1);
🎯 Practice: Jump Game I and II, Gas Station, Candy, Activity Selection, Non-overlapping Intervals, Partition Labels, Assign Cookies, Minimum Number of Arrows, Fractional Knapsack.
13.2 🧷 Bit manipulation
Trick
Java
Meaning
check bit i
(n >> i) & 1
is the i-th bit set
set bit i
n | (1 << i)
turn it on
clear bit i
n & ~(1 << i)
turn it off
toggle bit i
n ^ (1 << i)
flip it
clear lowest set bit
n & (n - 1)
used to count set bits
isolate lowest set bit
n & -n
used in Fenwick trees
power of two
n > 0 && (n & (n - 1)) == 0
exactly one set bit
count set bits
Integer.bitCount(n)
popcount
XOR facts
x ^ x = 0, x ^ 0 = x
cancel pairs
multiply and divide by 2
n << 1, n >> 1
shift (use >>> for unsigned)
// Single Number: everything appears twice except one
int x = 0;
for (int v : a) x ^= v;
return x;

// Counting Bits for 0..n
int[] res = new int[n + 1];
for (int i = 1; i <= n; i++) res[i] = res[i >> 1] + (i & 1);

// Enumerate all subsets of n items with a mask
for (int mask = 0; mask < (1 << n); mask++)
    for (int i = 0; i < n; i++)
        if ((mask & (1 << i)) != 0) { /* item i is in this subset */ }

// Missing Number with XOR
int x = a.length;
for (int i = 0; i < a.length; i++) x ^= i ^ a[i];
return x;
🎯 Practice: Single Number I to III, Number of 1 Bits, Counting Bits, Power of Two, Reverse Bits, Sum of Two Integers, Subsets (bitmask), Maximum XOR of Two Numbers (trie).
13.3 ➗ Number theory
// GCD (Euclid) and LCM
int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }
long lcm(int a, int b) { return (long) a / gcd(a, b) * b; }

// Sieve of Eratosthenes: all primes below n, O(n log log n)
boolean[] composite = new boolean[n];
int count = 0;
for (int i = 2; i < n; i++) {
    if (!composite[i]) {
        count++;
        for (long j = (long) i * i; j < n; j += i) composite[(int) j] = true;
    }
}

// Fast power: x^n in O(log n)
double myPow(double x, long n) {
    if (n < 0) { x = 1 / x; n = -n; }
    double res = 1;
    while (n > 0) {
        if ((n & 1) == 1) res *= x;
        x *= x;
        n >>= 1;
    }
    return res;
}

// Modular arithmetic: always reduce after each multiplication, and use long
final int MOD = 1_000_000_007;
long ans = 1;
ans = (ans * x) % MOD;
ans = (ans + MOD - y) % MOD;        // subtraction: add MOD first so it never goes negative

// Modular power (for combinations, inverses)
long modPow(long b, long e, long m) {
    long r = 1; b %= m;
    while (e > 0) { if ((e & 1) == 1) r = r * b % m; b = b * b % m; e >>= 1; }
    return r;
}
// Modular inverse for prime MOD: modPow(a, MOD - 2, MOD)
🎯 Practice: Count Primes, Pow(x, n), GCD of Strings, Happy Number, Excel Sheet Column Number, Count Good Numbers, Ugly Number II.
🏗️ Part 14: Design Problems
14.1 🧠 LRU Cache (O(1) get and put)
🛠️ Idea: HashMap for O(1) lookup plus a doubly linked list for O(1) reordering. Most recently used sits next to head, least recently used sits next to tail.
class LRUCache {
    class Node { int k, v; Node prev, next; Node(int k, int v) { this.k = k; this.v = v; } }
    Map<Integer, Node> map = new HashMap<>();
    Node head = new Node(0, 0), tail = new Node(0, 0);
    int cap;
    LRUCache(int cap) { this.cap = cap; head.next = tail; tail.prev = head; }
    void remove(Node n) { n.prev.next = n.next; n.next.prev = n.prev; }
    void addFront(Node n) { n.next = head.next; n.prev = head; head.next.prev = n; head.next = n; }
    int get(int k) {
        Node n = map.get(k);
        if (n == null) return -1;
        remove(n); addFront(n);                 // mark as most recently used
        return n.v;
    }
    void put(int k, int v) {
        Node n = map.get(k);
        if (n != null) { n.v = v; remove(n); addFront(n); return; }
        if (map.size() == cap) {                // evict the least recently used
            Node lru = tail.prev;
            remove(lru); map.remove(lru.k);
        }
        n = new Node(k, v);
        map.put(k, n); addFront(n);
    }
}
💡 Shortcut: LinkedHashMap with accessOrder = true and an overridden removeEldestEntry gives LRU in a few lines. Interviewers usually want the manual version above.
14.2 🎲 Insert, Delete, GetRandom in O(1)
class RandomizedSet {
    List<Integer> list = new ArrayList<>();
    Map<Integer, Integer> pos = new HashMap<>();       // value -> index in list
    Random rnd = new Random();
    boolean insert(int v) {
        if (pos.containsKey(v)) return false;
        pos.put(v, list.size()); list.add(v);
        return true;
    }
    boolean remove(int v) {
        Integer i = pos.get(v);
        if (i == null) return false;
        int last = list.get(list.size() - 1);
        list.set(i, last); pos.put(last, i);           // move the last element into the hole
        list.remove(list.size() - 1); pos.remove(v);
        return true;
    }
    int getRandom() { return list.get(rnd.nextInt(list.size())); }
}
🎯 More design practice: LFU Cache, Min Stack, Implement Queue using Stacks, Implement Trie, Design Twitter (heap merge), Time Based Key-Value Store (binary search on timestamps), Design Hit Counter, Serialize and Deserialize Binary Tree, Snapshot Array.
✅ Part 15: Final Checklist and Study Plan
15.1 🧭 Pattern decision table (read this the night before)
The problem says...
First thing to try
array, pair with target
HashMap (unsorted) or two pointers (sorted)
subarray sum or count
prefix sum with HashMap
longest or shortest window
sliding window
sorted or search space with monotonic yes/no
binary search (on index or on answer)
next greater or smaller
monotonic stack
sliding window max or min
monotonic deque
K largest, smallest, frequent
heap of size K
median of a stream
two heaps
merge sorted sources
heap k-way merge
linked list cycle or middle
fast and slow pointers
reverse part of a list
iterative reverse with dummy node
tree path or subtree answer
DFS returning a value
tree by levels
BFS with size = q.size()
BST
in-order is sorted, bounds validation
shortest steps in grid or graph
BFS
weighted shortest path
Dijkstra
connected groups, cycle in undirected graph
DSU
ordering with dependencies
topological sort
all subsets, permutations, combinations
backtracking
count ways, min or max over choices
DP
two strings compared
2D DP
one item at most once with a target
0/1 knapsack
unlimited reuse with a target
unbounded knapsack
local choice with sorted order
greedy
find the single or missing number
XOR or cyclic sort
prefix or dictionary words
trie
15.2 ⚠️ Top Java mistakes in DSA
1.  list.remove(int) versus list.remove(Object) on List<Integer>.
2.  Comparing Integer objects with == (works only up to 127). Use .equals() or unbox.
3.  int overflow in sums and products. Cast to long before multiplying.
4.  (lo + hi) / 2 overflow. Use lo + (hi - lo) / 2.
5.  Saving path instead of new ArrayList<>(path) in backtracking.
6.  String += in loops. Use StringBuilder.
7.  Using == for String content. Use .equals().
8.  a - b in a comparator that can overflow. Use Integer.compare.
9.  Forgetting to handle null, empty input, single element, all equal, negatives and zeros.
10.  Off-by-one in substring(i, j) (end is exclusive) and loop bounds.
11.  Using the legacy Stack class. Use ArrayDeque.
12.  Deep recursion on 10^5 nodes can cause StackOverflowError. Go iterative.
13.  Marking BFS nodes visited on poll instead of on push (duplicates in the queue).
14.  Modifying a collection while iterating it (ConcurrentModificationException).
15.  Arrays.sort(int[]) with a lambda does not compile. Use Integer[] or sort an int[][].
15.3 🧪 Edge-case checklist before you say "done"
• Empty array or string, length 1, length 2.
• All elements equal, already sorted, reverse sorted.
• Negative numbers, zeros, Integer.MIN_VALUE and Integer.MAX_VALUE.
• Duplicates, and whether the problem wants unique results.
• Disconnected graphs, self loops, cycles, a single node tree, a skewed tree.
• Even and odd lengths, target not present, target at the ends.
15.4 🗣️ How to answer in an interview (7 steps)
1.  Repeat the problem and ask about constraints (n, value ranges, duplicates, negatives).
2.  Give a brute-force idea and its complexity.
3.  Find the bottleneck, name the pattern, state the better idea.
4.  Walk through a small example on paper.
5.  Write clean code with meaningful names.
6.  Dry-run your code on the example and one edge case.
7.  State final time and space complexity.
15.5 🗓️ 10-week study plan (about 2 hours a day)
Week
Focus
Target
1
Java toolkit, arrays, strings, hashing, prefix sum
25 problems (mostly Easy)
2
Two pointers, sliding window, intervals, sorting
20 problems
3
Binary search (including on answer), stack, monotonic stack, deque
20 problems
4
Linked list, heap, top-K, two heaps
20 problems
5
Trees: DFS, BFS, BST, LCA, tree DP, trie
25 problems
6
Graphs: BFS, DFS, DSU, topological sort
20 problems
7
Graphs: Dijkstra, MST, plus backtracking
20 problems
8
DP: 1D, knapsack, grid
25 problems
9
DP: strings, LIS, interval, state machine, bitmask. Greedy, bits, math
25 problems
10
Mock tests: timed, mixed, 2 problems in 60 minutes. Redo your wrong ones
20 problems
Method for each problem 🎓: try for 25 minutes, then read the hint or solution, then close it and re-code from scratch. Log the pattern, the trick and the mistake in a notebook. Revisit it after 1, 7 and 30 days (spaced repetition).
15.6 🏆 Must-solve list (one anchor problem per idea)
Pattern
Anchor problems
Hashing and prefix
Two Sum, Subarray Sum Equals K, Longest Consecutive Sequence, Group Anagrams
Window and pointers
Longest Substring Without Repeating, Minimum Window Substring, 3Sum, Container With Most Water, Trapping Rain Water
Binary search
Search in Rotated Array, First and Last Position, Koko Eating Bananas, Median of Two Sorted Arrays
Stack and deque
Valid Parentheses, Daily Temperatures, Largest Rectangle in Histogram, Sliding Window Maximum
Heap
Kth Largest, Top K Frequent, Merge K Sorted Lists, Find Median from Data Stream
Linked list
Reverse Linked List, Linked List Cycle II, Merge Two Lists, Reorder List, LRU Cache
Trees
Level Order, Validate BST, LCA, Diameter, Max Path Sum, Serialize and Deserialize
Graphs
Number of Islands, Course Schedule, Rotting Oranges, Word Ladder, Network Delay Time, Redundant Connection
Backtracking
Subsets, Permutations, Combination Sum, N-Queens, Word Search
DP
Climbing Stairs, House Robber, Coin Change, LIS, LCS, Edit Distance, 0/1 Knapsack, Unique Paths, Stocks with Cooldown
Greedy and bits
Jump Game II, Gas Station, Non-overlapping Intervals, Single Number
15.7 ⚡ One-page memory hooks
• Sliding window: expand right, shrink left while invalid.
• Binary search: find the first true on a monotonic function.
• Monotonic stack: pop while the new element breaks the order.
• Top K largest: min-heap of size K.
• BFS: mark on push, level size = q.size().
• Dijkstra: skip stale entries, relax neighbors.
• DSU: find with compression, union by rank.
• Backtracking: choose, explore, un-choose, copy the path.
• 0/1 knapsack: capacity loop downward. Unbounded: upward.
• DP: state, transition, base, order, answer.
• Greedy: sort, sweep, prove the exchange.
💡 Keep going: knowing patterns is half the work. The other half is writing each template from memory without looking. Pick one pattern a day, code its anchor problems cold, and revise this doc once a week. All the best, Sofath! 💪
