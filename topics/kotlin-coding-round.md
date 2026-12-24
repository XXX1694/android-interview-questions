# Live Coding Round in Kotlin interview questions

Hashing, two pointers, sliding window, stacks, binary search, heaps, graphs, and coroutine tasks such as concurrency limits. Middle · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/kotlin-coding-round/)** · [All Android topics](../README.md#all-topics)

### 1. What is Big-O notation, and what does `contains` cost on a `List`, on a `HashSet` and on a sorted list searched with `binarySearch`?

Big-O describes how running time or memory grows with the input size n, ignoring constant factors. `contains` is O(n) on a `List`, O(1) on average on a `HashSet`, and `binarySearch` on a sorted list is O(log n).

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/what-is-big-o-notation/)

### 2. Given an `IntArray` and a target, return the indices of the two numbers that add up to it. How do you get from O(n²) to O(n)?

The brute force checks every pair, O(n²). The O(n) version walks the array once with a `HashMap` from value to index: for each element it looks up `target - x`, and if that value was seen earlier, the two indices are the answer.

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/#q-74402)

### 3. Check whether a string is a palindrome, ignoring case and anything that is not a letter or digit, without building a reversed copy.

Two indices walk toward each other from both ends: skip any character that is not `isLetterOrDigit()`, compare the rest with `lowercaseChar()`, and stop at the first mismatch. That is O(n) time and O(1) extra memory.

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/#q-74403)

### 4. Check whether a string of `()[]{}` brackets is balanced. Which data structure do you use, and what does it cost?

A stack: push every opening bracket, and on a closing one pop and check that it is the matching type. The string is balanced if no pop fails and the stack is empty at the end. O(n) time, and O(n) memory in the worst case.

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/#q-74404)

### 5. Compress a string with run-length encoding in one pass, so that `AAABCCD` becomes `A3BC2D`.

Walk the string once, counting how many times the current character repeats. When the character changes, append it to a `StringBuilder`, plus the count if it is above 1. The last run has no change after it, so it must be flushed too: that is the step people forget. O(n) time.

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/#q-74405)

### 6. Reverse a singly linked list in place. Write it iteratively, then say what the recursive version costs.

Walk the list with `prev`, `cur` and a saved `next`: remember `cur.next`, point `cur.next` back at `prev`, then step both forward. When `cur` becomes `null`, `prev` is the new head. O(n) time, O(1) extra memory.

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/reverse-a-singly-linked-list-in-place/)

### 7. What is the time complexity of this function, and how do you bring it down to O(n)?

```kotlin
data class Post(val id: Long, val tags: List<String>)

// posts: 10,000 posts with 5 tags each; followed: 2,000 tags
fun followedTags(posts: List<Post>, followed: List<String>): List<String> {
    val result = mutableListOf<String>()
    for (post in posts) {
        for (tag in post.tags) {
            if (tag in followed && tag !in result) result.add(tag)
        }
    }
    return result
}
```

It is O(T · F): for each of the T tags, `tag in followed` scans the whole `followed` list, and `tag !in result` scans `result` as well. Put both into hash sets and the function becomes O(T + F).

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/#q-74407)

### 8. Group a list of words into anagrams. What do you use as the map key, and what does the whole thing cost?

Use a key that is equal for all anagrams: the word's letters sorted, so `eat`, `tea` and `ate` all map to `aet`, and `groupBy` does the rest. For n words of length k that is O(n · k log k); counting letters instead of sorting gives O(n · k).

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/group-a-list-of-words-into-anagrams/)

### 9. Find the length of the longest substring without repeating characters in O(n), and walk through how the sliding window moves.

Keep a window `[start, end]` with no repeats and a map from each character to the index where it was last seen. Move `end` one step at a time; if the new character was seen inside the window, jump `start` just past that earlier copy. The answer is the widest window seen.

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/#q-74409)

### 10. Find the contiguous subarray with the largest sum in O(n), and return its bounds, not only the sum.

Kadane's algorithm: walk once, keeping the sum of the best run that ends at the current index. When that running sum has dropped to zero or below, start a new run here, since a non-positive prefix can only lower what follows. Record the start on every restart and the bounds on every new best.

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/#q-74410)

### 11. Merge overlapping intervals such as booking slots `[1,3] [2,6] [8,10]`, and explain why you sort first.

Sort by start, then walk once: if the next interval starts before the last merged one ends, extend that one's end to the larger of the two ends; otherwise start a new block. The sort costs O(n log n) and dominates, the walk is O(n).

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/merge-overlapping-intervals-such-as-booking-slots-1-3-2-6-8-10-and-explain/)

### 12. Find the bug: this binary search for the first occurrence of `target` hangs forever on some inputs.

```kotlin
// Returns the index of the first `target` in a sorted array, or -1
fun firstIndexOf(a: IntArray, target: Int): Int {
    var lo = 0
    var hi = a.size - 1
    while (lo < hi) {
        val mid = (lo + hi) / 2
        if (a[mid] < target) lo = mid else hi = mid
    }
    return if (a.isNotEmpty() && a[lo] == target) lo else -1
}

// firstIndexOf(intArrayOf(1, 2, 2, 2, 5), 2) never returns
```

`lo = mid` does not shrink the range: once `hi == lo + 1`, `mid` equals `lo`, and if `a[mid] < target` the loop assigns `lo` the same value forever. A `mid` smaller than the target cannot be the answer, so the fix is `lo = mid + 1`.

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/#q-74412)

### 13. Return the `k` most frequent elements of an array. When do you use a `PriorityQueue`, and when bucket sort?

Count with a map first (`groupingBy { it }.eachCount()`), then pick the top k: a min-heap of size k gives O(n + m log k) for m distinct values, and bucket sort by count gives O(n), because no count can exceed n.

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/#q-74413)

### 14. Count the islands in a grid of `0`s and `1`s. BFS or DFS, and what goes wrong with deep recursion on a large grid?

Scan every cell; each unvisited land cell starts a new island, which you flood with BFS or DFS to mark all of its land as visited. Either way it is O(rows · cols). Recursive DFS needs one stack frame per cell of an island, so a large island overflows the stack.

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/#q-74414)

### 15. In what order does this code print `A` to `E`, and why does `A` not come first?

```kotlin
fun main() {
    runBlocking {
        launch { println("A") }
        println("B")
        coroutineScope {
            launch {
                delay(100)
                println("C")
            }
            println("D")
        }
        println("E")
    }
}
```

It prints `B`, `D`, `A`, `C`, `E`. `launch` only schedules a coroutine, which `runBlocking`'s single thread runs when the parent suspends; `coroutineScope` runs its block at once, then suspends until its child finishes, so `E` waits for `C`.

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/#q-74415)

### 16. Download 100 images with at most 4 requests in flight at a time. Write it with coroutines and return the results in input order.

Start one `async` per URL inside `coroutineScope`, wrap each request in `withPermit { }` on a `Semaphore(4)`, and finish with `awaitAll()`. A hundred coroutines are cheap; the semaphore is what limits the requests, and `awaitAll` keeps the input order.

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/download-100-images-with-at-most-4-requests-in-flight-at-a-time/)

### 17. Given Gradle modules and their dependencies, return an order to build them, or report the cycle that makes it impossible.

It is a topological sort of a directed graph. A DFS that appends a module only after all its dependencies gives a valid build order; reaching a module that is still on the current path is a back edge, and the path from it is the cycle. O(V + E).

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/#q-74417)

### 18. Query two mirrors in parallel, return the first successful answer, cancel the other, and fall back to the cache after 2 seconds. Write it with coroutines.

Launch both requests inside a `channelFlow`, `send` each success and swallow each network failure, and take the first value with `firstOrNull()`, which cancels the flow and the losing request. Wrap that in `withTimeoutOrNull(2_000)` and read the cache when the result is `null`.

[Full answer →](https://irbisa.com/topic/kotlin-coding-round/#q-74418)
