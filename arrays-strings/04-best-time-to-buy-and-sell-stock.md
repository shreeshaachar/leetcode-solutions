# Best Time to Buy and Sell Stock

## Problem
Find the maximum profit by buying and selling a stock once.

## Approach
- Initialize the minimum price with the first day's price.
- Traverse the remaining prices.
- Update the minimum price whenever a lower price is found.
- Calculate the profit for each day.
- Store the maximum profit.

## Time Complexity
O(n) – The array is traversed once.

## Space Complexity
O(1) – Only a few variables are used.

## Local Test Cases
1. prices = [7,1,5,3,6,4] → 5
2. prices = [7,6,4,3,1] → 0