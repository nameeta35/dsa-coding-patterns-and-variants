# Sliding Window — Patterns and Variants

**Don't use sliding window for sub-array problems that can contain negative integers**

```text
Can I decide whether to move left or right based on the current window in a way that never requires me to reconsider earlier elements?
If yes, sliding window is a candidate.
If no, especially because negative numbers destroy monotonicity, think prefix sum.

If a window can evaluate to a negative output, initialize maxVariable = Integer.MIN_VALUE 

```

| Pattern | Test case | Purpose |
| --- | --- | --- |
| Sliding Window | Window becomes valid, then invalid after shrinking | Exposes incorrect `while` condition and frequency updates |

### Pattern1 : Fixed Sliding window

```java
int left = 0;
int current = 0;

for (int right = 0; right < nums.length; right++) {

    current += nums[right];

    if (right - left + 1 > k) {
        current -= nums[left];
        left++;
    }

    if (right - left + 1 == k) {
        answer = Math.max(answer, current);
    }
}
```

### Pattern2 : Dynamic Sliding Window

```java

// Min size window
int minLength = Integer.MAX_VALUE;
int left = 0;
int windowValue = 0; // depends on problem (e.g., sum, char frequency)

for (int right = 0; right < nums.length; right++) {
    // 1. Expand the window by including nums[right]
    windowValue += nums[right];   // update state

    // 2. While window satisfies condition → try shrinking from the left
    while (condition(windowValue)) {
        minLength = Math.min(minLength, right - left + 1);

        // shrink window from left
        windowValue -= nums[left];
        left++;
    }
}

// 3. Return result
return minLength == Integer.MAX_VALUE ? 0 : minLength;


// Max size

int maxLength = Integer.MIN_VALUE;
int left = 0;
int windowValue = 0; // depends on problem (e.g., sum, char frequency)

for (int right = 0; right < nums.length; right++) {
    // 1. Expand the window by including nums[right]
    windowValue += nums[right];   // update state

    // 2. move left pointer when invalid
    while (!condition(windowValue)) {
        windowValue -= nums[left];
        left++;
    }
    
    maxLength = Math.max(maxLength, right - left + 1);
}

// 3. Return result
return maxLength;
```

### Pattern3: ArrayDeque

```java
For sliding window problems to find min or max in a window, a monotonic array 
deque can be used. The deque stores indices of elements in the current window, 
and the corresponding values (nums[index]) are kept in monotonic order.

* For maintaining max of the window, maxDeque can be used. Items are polled to     maintain decreasing order and new element is added to the back.

* For maintaining min of the window, minDeque can be used. Items are polled to     maintain increasing order and new element is added to the back.

* Since new elements are added to the back and indexes are stored in sorted 
order in the deque, when we move left pointer or move the window, those indexes can be removed from the front. 

** MaxDeque/Non-increasing 
            //non-increasing
            while (!maxDeque.isEmpty() && nums[maxDeque.peekLast()] < nums[right]){
                maxDeque.pollLast();
            }
            maxDeque.offerLast(right);
            
** MinDeque/Non-decreasing
            //non-decreasing
             while (!minDeque.isEmpty() && nums[minDeque.peekLast()] >= nums[right]){
                minDeque.pollLast();
            }
            minDeque.offerLast(right);
           

** Removing expired elements/moving left pointer
   maxDeque = [3] -> [7]        
   min = [2,3] -> [4,7]
 
            while (invalid window){
                while (!minDeque.isEmpty() && minDeque.peekFirst() <= left){
                    minDeque.pollFirst();
                }
                while (!maxDeque.isEmpty() && maxDeque.peekFirst() <= left){
                    maxDeque.pollFirst();
                }
                left++;
            }
   

```

### Pattern 4 : Fixed Sliding window with ArrayDeque

```java
Sliding Window max - For a every fixed size window of size k, add max number of the window to the output

A deque (double-ended queue) is a linear data structure that allows insertion 
and deletion from both the front and the back in O(1) time.
We often use it as a monotonic deque to maintain candidates for the minimum or maximum while efficiently discarding elements that leave the window or can no longer become the answer.

We maintain the deque so that the front always contains the index of the maximumvalue in the current window. The deque stores indices, but those indices are 
arranged such that their corresponding values are in decreasing order.

class Solution {
    public int[] maxSlidingWindow(int[] nums, int k) {
        int[] output = new int[nums.length - k + 1];
        int left = 0;
        ArrayDeque<Integer> maxDeque = new ArrayDeque<>();
        int i = 0;

        //nums = [1,3,-1,-3,5,3,6,7], k = 3
        for (int right = 0; right < nums.length; right++){ //right = 8 left = 5
            if (right - left + 1 > k){
                //poll from front if window has moved the max is innvalid
                if (!maxDeque.isEmpty() && maxDeque.peekFirst() == left){
                    maxDeque.pollFirst(); 
                }
                left++; //5
            }

            //poll from back to maintain decreasing order, remove smaller items for maxDeque
            //<= nums[right] ensures we are removing duplicates, it doesn't matter in this //question nut can help correctness in other problems
            while (!maxDeque.isEmpty() && 
            nums[maxDeque.peekLast()] <= nums[right]){
                    maxDeque.pollLast(); 
            }
            maxDeque.offerLast(right); //[7] -> [7]

            if (right - left + 1 == k){
                output[i] = nums[maxDeque.peekFirst()]; //[3,3,5,5,6,7]
                i++;//6
            }
        }
        return output;
    }
}

time = O(N) space = O(k) deque would have max k elements 
```

### Pattern 5 : Dynamic Sliding window with ArrayDeque

### [Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/)

```java
Optimized : Sliding Window & find min & max by using 2 deques

Intuition:
While right < nums.length
	add element at right to minDeque and maxDeque
	while window is invalid i.e. nums[maxDeque.peekFirst()] - 
	nums[minDeque.peekFirst()] > limit
		move left pointer by deleting left index from both minDeque & maxDeque
	update maxLength
	right++
return maxLength

class Solution {
    public int longestSubarray(int[] nums, int limit) {
        /*. O(N^2)
            left = 0 right = 0
            while right < nums.length
                maxDeque -> decreasing order
                minDeque -> increasing order
                maxDeque - poll all elements indices< nums[right]
                minDeque -> poll all elements indices > nums[right]
                while diff > limit 
                    poll all indices <= left 
                    move left
                update maxLength
                right++
        */
        int left = 0; int right = 0;
        ArrayDeque<Integer> maxDeque = new ArrayDeque<>();
        ArrayDeque<Integer> minDeque = new ArrayDeque<>();
        int maxLength = 0;

        //nums = [8,2,4,7], limit = 4
//<= nums[right] ensures we are removing duplicates, it doesn't matter in this 
//question nut can help correctness in other problems
        while (right < nums.length){  //right = 3 left = 1
            while (!maxDeque.isEmpty() && nums[maxDeque.peekLast()] <= nums[right]){
                maxDeque.pollLast();
            }
            maxDeque.offerLast(right); //[3] -> [7]

             while (!minDeque.isEmpty() && nums[minDeque.peekLast()] >= nums[right]){
                minDeque.pollLast();
            }
            minDeque.offerLast(right); //[1,2,3] -> [2,4,7]

            while (left <= right && nums[maxDeque.peekFirst()] - nums[minDeque.peekFirst()]  > limit){
                if (!maxDeque.isEmpty() && maxDeque.peekFirst() <= left){
                    maxDeque.pollFirst(); 
                }
                if (!minDeque.isEmpty() && minDeque.peekFirst() <= left){
                    minDeque.pollFirst(); //[2,3] -> [4,7]
                }
                left++; //2
            }

            maxLength = Math.max(maxLength, right - left + 1); //3 - 2 + 1 = 2
            right++;//4

        }
        return maxLength;

    }
}

time - o(n), space -O(n) worst case deques can end up storing all elements
```



## Technical review notes

- Negative values invalidate some variable-length sum windows, not fixed windows or min/max deque windows.
- Templates are illustrative; initialize answer, validate k, and guard shrinking boundaries. Maximum length should start at zero if empty input is allowed.
- Use long for sums and max-minus-min differences if integer overflow is possible.
- Deque tie handling depends on whether equal indices must be retained. The O(N²) comment describes an earlier approach; the optimized deque algorithm is O(N).
- Java snippets have not been compiled or executed.
