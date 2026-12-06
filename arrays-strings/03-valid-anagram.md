# Valid Anagram

## Problem
Given two strings, determine whether one is an anagram of the other.

## Approach
- Create an array of 26 integers initialized to zero.
- Increase the count for every character in the first string.
- Decrease the count for every character in the second string.
- If all counts are zero, both strings are anagrams.

## Time Complexity
O(n) – Each string is traversed once.

## Space Complexity
O(1) – A fixed array of 26 integers is used.

## Local Test Cases
1. s = "anagram", t = "nagaram" → true
2. s = "rat", t = "car" → false