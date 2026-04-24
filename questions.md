1. LRU Cache (Leetcode 146)
You’re building a fixed-size cache. When it’s full, kick out whatever was used least recently. Both get and put need to run in O(1).

Use a HashMap + Doubly Linked List together. Accessed something? Move it to the front. Cache full? Remove from the tail. Watch out for the “update existing key” edge case.

2. Max Stack (Leetcode 716)
It’s a normal stack, but you also need to peek at and pop the maximum value — even if it’s buried in the middle.

Pair your stack with a TreeMap that tracks where each value lives. Finding and removing the max becomes straightforward from there.

3. All O(1) Data Structure (Leetcode 432)
Inc, dec, getMax, getMin — all in O(1). Sounds impossible until you think of frequency buckets.

Use a doubly linked list where each node is a bucket holding keys at the same frequency, plus a HashMap for quick lookups. Move keys between buckets as their counts change.

4. Insert Delete GetRandom (Leetcode 380)
All three operations in O(1). The hard part is deletion.

The trick: swap the element you want to delete with the last one in your array, then remove the last. Update your HashMap accordingly. Done.

5. Shortest Word Distance II (Leetcode 244)
Same query gets asked repeatedly, so preprocess first. Store each word’s list of indices, then use two pointers to find the minimum gap between any two words.

6. K Smallest Pairs (Leetcode 373)
Two sorted arrays, find k pairs with the smallest sums. Use a min-heap, start with the smallest candidates, and expand outward from there.

7. Minimum Window Substring (Leetcode 76)
Find the smallest substring in s that contains all characters of t. Classic sliding window — expand until valid, then shrink to minimize.

8. Max Consecutive Ones III (Leetcode 1004)
You can flip at most k zeros. Sliding window again — track how many zeros are currently in your window and shrink when you exceed k.

9. Can Place Flowers (Leetcode 605)
Walk through the array. If a spot and both its neighbors are empty, plant there and move on. Simple greedy.

10. Course Schedule II (Leetcode 210)
Find a valid course order given prerequisites. Build a directed graph and run topological sort. If there’s a cycle, no valid order exists.

11. Number of Islands (Leetcode 200)
Classic DFS/BFS problem. Every time you hit an unvisited ‘1’, trigger a search and mark everything connected to it. Count how many times you trigger that search.

12. Number of Islands II (Leetcode 305)
Same idea but land gets added one cell at a time. Use Union-Find — when new land is added, merge it with any neighboring land cells and track the island count.

13. Lowest Common Ancestor (235 / 236)
For a BST, use the ordering property to navigate left or right. For a regular binary tree, recurse down both sides and see where the paths meet.

14. Paint House (Leetcode 256)
No two adjacent houses can share a color. Minimize total painting cost using DP — carry forward the best costs from the previous house.

15. Paint House II (Leetcode 265)
Same problem but with k colors instead of 3. Optimize by tracking just the minimum and second minimum cost at each step so you don’t re-scan everything.

16. Paint House III (Leetcode 1473)
Now you need exactly a target number of neighborhoods. Step up to 3D DP with states for house index, color, and neighborhood count.

17. Edit Distance (Leetcode 72)
Minimum insert, delete, or replace operations to turn one string into another. Standard DP grid problem — each cell represents the cost to transform substrings.

18. Expression Add Operators (Leetcode 282)
Place +, -, or * between digits to hit a target value. Use backtracking, and keep track of the last multiplied value separately to handle operator precedence correctly.

19. Letter Combinations (Leetcode 17)
Phone keypad problem — return every possible letter combo for given digits. Simple DFS, map each digit to its letters and recurse.

20. Robot Room Cleaner (Leetcode 489)
The robot has no map — it can only move, turn, and clean. Use DFS, track visited cells relative to starting position, and carefully backtrack to explore everything.

21. Flatten Nested Iterator (Leetcode 341)
Implement a lazy iterator over a nested list. Use a stack and only flatten as needed — don’t process everything upfront.

22. Merge Two Sorted Lists (Leetcode 21)
Two sorted linked lists, merge them into one. Two pointers, compare heads, build the result. One of those problems that’s easier than it sounds.

23. Kth Largest Element (Leetcode 215)
Either use a min-heap of size k, or Quickselect if you want average O(n). Both are worth knowing.

24. Maximum Subarray (Leetcode 53)
Kadane’s algorithm. Keep a running sum, reset to current element whenever the running total goes negative.

25. Maximum Product Subarray (Leetcode 152)
Negative numbers can flip to become your max, so track both the current max and min product at every step.

26. Symmetric Tree (Leetcode 101)
Check if a tree mirrors itself. Recursively compare the left subtree’s left with the right subtree’s right, and vice versa.

27. Closest BST Value II (Leetcode 272)
Find k values in a BST closest to a target. Use inorder traversal for a sorted sequence, or two stacks (one for predecessors, one for successors) for a more elegant approach.

28. Binary Tree Upside Down (Leetcode 156)
The leftmost node becomes the new root. Work recursively and rewire the pointers as you return back up the call stack.

29. Find the Celebrity (Leetcode 277)
A celebrity is known by everyone but knows nobody. Use elimination — scan through to find a candidate, then verify them with two passes.

30. Valid Number (Leetcode 65)
Parse a string and decide if it’s a valid number (integer, decimal, or with exponent). A state machine handles all the messy edge cases cleanly.

31. Combination Sum II (Leetcode 40)
Find all combinations that add up to a target, with each number used at most once. Backtracking with careful duplicate handling — sort first, skip repeated elements at the same depth.

32. Restaurant Voting Algorithm
Ranked-choice voting simulation. Count first-choice votes each round. If someone has a majority, they win. If not, eliminate the last-place candidate and redistribute their votes. Repeat until there’s a winner.
