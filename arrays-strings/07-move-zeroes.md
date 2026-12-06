# Move Zeroes

## Problem
Move all zeroes in an array to the end while maintaining the relative order of non-zero elements.

## Approach
1. Initialize `position` to 0.
2. Traverse the array.
3. Copy each non-zero element to the `position` index.
4. Increment `position` after each copy.
5. Fill all remaining positions with zeroes.

## Time Complexity
O(n)

## Space Complexity
O(1)

## Test Cases
- Input: [0,1,0,3,12]
  Output: [1,3,12,0,0]
- Input: [0,0,1]
  Output: [1,0,0]