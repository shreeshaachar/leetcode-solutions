# Longest Common Prefix

## Problem
Find the longest common prefix shared by all strings in an array.

## Approach
- Check the first string character by character.
- Compare each character with the corresponding character in every other string.
- If a mismatch is found, terminate the prefix at that position.
- Return the common prefix.

## Time Complexity
O(n × m) – n is the number of strings and m is the length of the first string.

## Space Complexity
O(1) – No additional data structure is used.

## Local Test Cases
1. ["flower","flow","flight"] → "fl"
2. ["dog","racecar","car"] → ""