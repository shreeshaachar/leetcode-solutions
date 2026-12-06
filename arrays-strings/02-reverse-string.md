# Reverse a String

## Problem
Reverse the given character array in-place.

## Approach
- Use two pointers: left and right.
- Swap the characters at both positions.
- Move left forward and right backward.
- Continue until both pointers meet.

## Time Complexity
O(n) – Each character is visited at most once.

## Space Complexity
O(1) – Reversal is performed in-place.

## Local Test Cases
1. ["h","e","l","l","o"] → ["o","l","l","e","h"]
2. ["H"] → ["H"]