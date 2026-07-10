Standardized DSA Note-Taking Framework

📋 Sliding Window (Variable Length)

1. Linguistic Triggers

2-3 specific phrases from problem descriptions that indicate this pattern should be used.

"Longest substring" or "Shortest contiguous subarray"

"Without repeating characters" or "Containing at most K distinct elements"

"Maximum sum of a subarray" combined with dynamic length constraints.

2. The Logical Framework

The Engine (Traversal/Iteration): Initialize two pointers, Left and Right, at index 0. The Right pointer continuously expands the window to the right in a single iterative loop.

The Action (Per-Node/Step Logic): 1. Absorb the element at the Right pointer into the current window state (e.g., update frequency array/map).
2. Assess validity: Does the current window violate the problem's constraints (e.g., a duplicate character exists)?
3. If invalid, shrink the window by advancing the Left pointer until the condition becomes valid again. (Optimization: Directly jump the Left pointer to the last seen index + 1).
4. Calculate the current window size (Right - Left + 1) and dynamically update the global maximum/minimum.

The Base Case (Termination): The algorithm terminates when the Right pointer reaches the end of the array or string.

3. Critical Edge Cases & "Gotchas"

Trap 1: Moving the Left pointer backward. When utilizing an index map to jump the Left pointer, one must ensure the newly calculated position is strictly greater than or equal to the current Left boundary.

Trap 2: Empty inputs. Always verify if the array/string has a length of 0 before initiating the window to prevent index out-of-bounds exceptions.

Trap 3: Failing to update the tracking mechanism (map/frequency array) with the new index of the current element after evaluating the window size.

4. Core Reference Problems

LeetCode 3: Longest Substring Without Repeating Characters

LeetCode 1004: Max Consecutive Ones III
