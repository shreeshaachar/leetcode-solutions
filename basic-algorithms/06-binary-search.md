# Binary Search

## Problem
Given a sorted array of integers, find the target element and return its index. If it is not present, return -1.

## Approach
1. Initialize `left` to 0 and `right` to the last index.
2. Calculate the middle index.
3. If the middle element equals the target, return its index.
4. If the target is greater, search the right half.
5. Otherwise, search the left half.
6. Return -1 if the target is not found.

## Time Complexity
O(log n)

## Space Complexity
O(1)

## Test Cases
- Input: nums = [-1,0,3,5,9,12], target = 9
  Output: 4
- Input: nums = [-1,0,3,5,9,12], target = 2
  Output: -1