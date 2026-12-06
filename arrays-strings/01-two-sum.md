# Two Sum

## Problem
Given an array of integers and a target, find the indices of two numbers whose sum equals the target.

## Approach
- Use two nested loops.
- Check every pair of elements.
- If their sum equals the target, print their indices.

## Time Complexity
O(n²) – Two nested loops are used.

## Space Complexity
O(1) – No extra data structure is used.

## Local Test Cases
1. nums = [2, 7, 11, 15], target = 9 → [0, 1]
2. nums = [3, 3], target = 6 → [0, 1]