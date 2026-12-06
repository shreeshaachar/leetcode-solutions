# Valid Parentheses

## Problem
Determine whether the input string containing brackets is valid. Every opening bracket must have a matching closing bracket in the correct order.

## Approach
1. Use a stack to store opening brackets.
2. Traverse each character.
3. Push opening brackets onto the stack.
4. For closing brackets, check whether the stack is empty.
5. Pop the top element and verify that it matches the closing bracket.
6. Return true only if the stack is empty at the end.

## Time Complexity
O(n)

## Space Complexity
O(n)

## Test Cases
- Input: "()[]{}"
  Output: true
- Input: "(]"
  Output: false