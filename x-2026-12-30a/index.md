---
title: "8 DSA patterns: the clue, the move and 3 problems each"
---

# 8 DSA patterns: the clue, the move and 3 problems each

Do them in this order. Before you code, say the clue out loud. If you're stuck for 25 minutes, read the idea, close it and write it yourself.

## 1. Two pointers
**Clue:** sorted array, find a pair. **Move:** start at both ends and walk in.
[167 Two Sum II](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) · [11 Container With Most Water](https://leetcode.com/problems/container-with-most-water/) · [15 3Sum](https://leetcode.com/problems/3sum/)

## 2. Sliding window
**Clue:** longest or shortest unbroken piece. **Move:** grow the right, shrink the left when a rule breaks.
[3 Longest Substring](https://leetcode.com/problems/longest-substring-without-repeating-characters/) · [209 Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) · [424 Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)

## 3. Search the answer
**Clue:** the smallest value that still works. **Move:** binary search the possible answers.
[875 Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) · [1011 Ship Packages](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) · [410 Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/)

## 4. Prefix sum + map
**Clue:** subarrays with a fixed sum, negatives allowed. **Move:** store every running sum and look for (sum − k).
[560 Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) · [525 Contiguous Array](https://leetcode.com/problems/contiguous-array/) · [974 Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/)

## 5. Monotonic stack
**Clue:** the next bigger or smaller item. **Move:** keep unanswered items on a stack.
[496 Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/) · [739 Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) · [84 Largest Rectangle](https://leetcode.com/problems/largest-rectangle-in-histogram/)

## 6. BFS
**Clue:** fewest steps, each step costs the same. **Move:** go level by level with a queue.
[994 Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) · [1091 Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/) · [127 Word Ladder](https://leetcode.com/problems/word-ladder/)

## 7. Heap
**Clue:** top K, closest K. **Move:** keep only K items and drop the worst.
[347 Top K Frequent](https://leetcode.com/problems/top-k-frequent-elements/) · [215 Kth Largest](https://leetcode.com/problems/kth-largest-element-in-an-array/) · [973 K Closest Points](https://leetcode.com/problems/k-closest-points-to-origin/)

## 8. DP
**Clue:** count the ways, or the best result, and choices repeat. **Move:** write the answer using smaller answers.
[70 Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) · [198 House Robber](https://leetcode.com/problems/house-robber/) · [322 Coin Change](https://leetcode.com/problems/coin-change/)

## The trap
560 looks like a sliding window. It isn't. With negative numbers, a bigger window doesn't always mean a bigger sum, so you can't know when to shrink. Use prefix sum + map.

## A 4-week plan
Two patterns a week, one problem a day. On Sunday, redo the two you failed without looking.

---

Found this useful? Follow [@souradip.ai](https://www.instagram.com/souradip.ai/) for one builder tool a day.
