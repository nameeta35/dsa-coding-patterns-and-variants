# Binary Search — Patterns and Variants

## When to use

1. When data is sorted
2. Find boundaries/transition points
3. Is there a numeric answer range?
4. Can I check whether a guess works?
5. Does increasing/decreasing the guess make feasibility monotonic?
6. Is the search space too large to try all values?

**Large constraints suggest looking for logarithmic or near-linear solutions. Binary search applies when the search space is ordered or when feasibility is monotonic—not just because sorting is possible.**

## Clarifying Questions

Is the array sorted?

Are there memory constraints I should consider like too large values 10^5 to 10^9 where logarithmic time complexity would be better?

If the target is not found, should I return -1, insertion index, or something else?


If there are multiple occurrences, do you want the first, last, or any occurrence? 


**especially lowerbound and upperbound  problems**

## Variants

### Pattern 1 : Exact Match

```java
Naive version
mid = (left + right) / 2;

Safe version
mid = left + (right - left) / 2;
if left = 2,000,000,000 && right = 2,000,000,010
naive version would have Integer overflow issue

** Exact match
while (left <= right) {
    int mid = left + (right - left) / 2;
    if (nums[mid] == target) return mid;
    else if (nums[mid] < target) left = mid + 1;
    else right = mid - 1;
}
return -1;
```

### Pattern 2 : First true condition (boundary)

```java
while (left < right) {
    int mid = left + (right - left) / 2;
    if (condition(mid)) right = mid;   // keep mid
    else left = mid + 1;
}
return left; // boundary
```

### Pattern 3: Lower bound and Upper bound

```java
Lower bound
Lower bound = first index where nums[i] >= target.
[1, 2, 2, 2, 4, 5, 7]
    ↑
   index 1

Upper bound = first index where nums[i] > target.
[1, 2, 2, 2, 4, 5, 7]
             ↑
           index 4

int lowerBound(int[] arr, int target) {
    int left = 0, right = arr.length; // notice: right = n, not n - 1
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] < target)
            left = mid + 1; // move right if mid < target
        else
            right = mid;    // mid could be answer
    }
    return left; // or right, same
}

int upperBound(int[] arr, int target) {
    int left = 0, right = arr.length; // notice: right = n, not n - 1
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] > target)
            right = mid;// move right if mid < target
        else
            left = mid + 1;    // mid could be answer
    }
    return left; // or right, same
}
```

### Pattern 4 : Binary Search - 2D

```java
Strive to find exact row match and then exact number match in the row 

1. Binary search to find candidate row
2. Binary search within the row

public boolean searchMatrix(int[][] matrix, int target) {
    int m = matrix.length;
    int n = matrix[0].length;

    // --- Step 1: Binary search to find candidate row ---
    int top = 0;
    int bottom = m - 1;
    int row = -1; // candidate row index

    while (top <= bottom) {
        int midRow = top + (bottom - top) / 2;

        if (target >= matrix[midRow][0] && target <= matrix[midRow][n - 1]) {
            // target lies within this row
            row = midRow;
            break;
        } else if (target < matrix[midRow][0]) {
            bottom = midRow - 1;
        } else { // target > matrix[midRow][n-1]
            top = midRow + 1;
        }
    }

    if (row == -1) {
        return false; // target not in any row
    }

    // --- Step 2: Binary search within the row ---
    int left = 0;
    int right = n - 1;

    while (left <= right) {
        int midCol = left + (right - left) / 2;

        if (matrix[row][midCol] == target) {
            return true;
        } else if (matrix[row][midCol] < target) {
            left = midCol + 1;
        } else {
            right = midCol - 1;
        }
    }

    return false; // target not found in the row
}

```

### Pattern 5 : Minimum Feasible value  - Koko eating bananas


 We have while(left < right) because at the end we would shrink the search space to a single element, so then continuing the binary search when left = right is meaningless, also at the end we could return left or right, (mid is local) because all 3 would point to same element.


```java
We don't need sorted inputs. We only need to binary search the space. The searchspace is always sorted as we consider range from min to max.

int left = 1;
int right = MAX_VALUE; // depends on constraints

while (left < right) {
    int mid = left + (right - left) / 2;

    if (isFeasible(mid)) {
        // mid works, but maybe we can do smaller
        right = mid;
    } else {
        // mid doesn't work, need larger value
        left = mid + 1;
    }
}

return left; // left == right, minimum feasible value

 totalHours = totalHours + (int) Math.ceil((double)pile/speed); 
```

### Pattern 5 : Maximum Feasible Value - Cutting Ribbons

```java
int binarySearchMax(int low, int high) {
    int ans = low; // or -1 if no feasible value is guaranteed
    while (low <= high) {
        int mid = low + (high - low) / 2;
        
        if (isFeasible(mid)) {
            ans = mid;     // mid is feasible — try to go higher
            low = mid + 1;
        } else {
            high = mid - 1; // mid too large — go lower
        }
    }
    return ans;
}

int binarySearchMax(int left, int right) {
    while (left < right) {
        int mid = left + (right - left + 1) / 2; // upper mid

        if (isFeasible(mid)) {
            left = mid;       // mid is feasible; try larger
        } else {
            right = mid - 1;  // mid is not feasible; try smaller
        }
    }
    return left;
}

int binarySearchMax(int left, int right) {
    // left = maximum possible
    // right = minimum possible

    while (left > right) {
        int mid = right + (left - right) / 2;

        if (isFeasible(mid)) {
            right = mid + 1;
        } else {
            left = mid;
        }
    }
    return right;
}
```

### Pattern 6 : Rotated Arrays

```java
*** Search for target in rotated sorted array

Exact match algo
return nums[mid] if it's the target 
otherwise try to find sorted half
try to find target in sorted half and based on that decide whether to move left or right

class Solution {
    public int search(int[] nums, int target) {
        int left = 0, right = nums.length - 1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            
            if (nums[mid] == target) return mid;
            
            // Left half is sorted
            if (nums[left] <= nums[mid]) { 
            //left & mid can be same in binary search therefore this correctly identifies those edge cases as sorted left 
                if (nums[left] <= target && target < nums[mid]) {
                //we have already checked whether nums[mid] == target before this so equality sign on left side is correct
                    right = mid - 1; // target in left half
                } else {
                    left = mid + 1; // target in right half
                }
            } 
            // Right half is sorted
            else {
                if (nums[mid] < target && target <= nums[right]) {
                    left = mid + 1; // target in right half
                } else {
                    right = mid - 1; // target in left half
                }
            }
        }
        
        return -1;
    }
}

*** Find minimum in rotated sorted array
nums = [4,5,6,7,0,1,2]

Minimum is always the element where rotation starts. Rotation exists in unsortedpart. Try to find first place/boundary where rotation starts. 

int left = 0, int right = 6;

while (left < right) {
	int mid = left + (right - left)/2 // 4 + 0 = 4
	if (nums[mid] > nums[right]){
		left = mid + 1; //left = 4, right = 6
	}
	else {
		right = mid;//right = 4
	}

return left //4


** search for a sorted half → compare left vs mid.
** search for unsorted half -> compare mid vs right
** If the problem is about boundaries (first, last, smallest, largest) → you 
usually return left (or sometimes right).
** Use <= when detecting sorted halves (so that 1-element halves or equal values are considered sorted).
** This comparison nums[left] < target &&  target < nums[mid] only for 
rotated sorted arrays. For normal arrays just comparing with nums[mid] is enough
```

### Pattern 7 : Peak Element in Mountain Array

```java
public int peakIndexInMountainArray(int[] arr) {
        int left = 0;
        int right = arr.length - 1;
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            
            if (arr[mid] < arr[mid + 1]) {
                // increasing slope → move right
                left = mid + 1;
            } else {
                // decreasing slope → move left (including mid)
                right = mid;
            }
        }
        
        // left == right == peak index
        return left;
 }
 
 ** Out-of-bounds access
If mid = 0 or mid = arr.length - 1, then:
arr[mid - 1] or arr[mid + 1] goes out of range.
if you’re using while (left <= right) instead of <,
and you’re not checking boundaries before accessing neighbors.
```



### Pattern 9 : Greedy Feasibility Check

**implement accurately for the constraints:**

- ordering
- indivisible jobs
- contiguous groups
- limited machines
- etc.

```java
boolean isFeasible(int[] jobs, int capacity, int maxServers) {
    int servers = 1;
    int curr = 0;

    for (int job : jobs) {
        if (curr + job > capacity) {
            servers++;
            curr = 0;
        }

        curr += job;
    }

    return servers <= maxServers;
}
```



### Split Array Largest Sum

```java
We want to minimize the largest subarray sum.
nums = [7, 2, 5, 10, 8]
k = 2
left  = max(nums) = 10
right = sum(nums) = 32

We can split in these possible ways:
[7] | [2,5,10,8] → max sum = max(7, 25) = 25
[7,2] | [5,10,8] → max(9, 23) = 23
[7,2,5] | [10,8] → max(14, 18) = 18 ✅
[7,2,5,10] | [8] → max(24, 8) = 24

Brute force - backtracking

while (left < right) {
    mid = ...

    if (canSplitIntoKSubarrays(mid))
        right = mid;
    else
        left = mid + 1;
}
return left

boolean isFeasible(int[] nums, int capacity, int k) {
    int subarrays = 1;
    int curr = 0;

    for (int num : nums) {
        if (curr + num > capacity) {
            subarrays++;
            curr = 0;
        }

        curr += num;
    }

    return subarrays <= k;
}
```



### Median of Two Sorted Arrays

```java
Binary search partition of smaller array
                ↓
mid2 = candidate number from nums2
                ↓
mid1 = leftSize - mid2
                ↓
        ┌───────────────┐
        ↓               ↓
 maxLeft1          maxLeft2
 minRight1         minRight2
        ↓               ↓
        └───────┬───────┘
                ↓
       Is partition valid?
                ↓
maxLeft1 <= minRight2
AND
maxLeft2 <= minRight1
```

```java
Use left <= right?
Because when you test a partition, you are asking:
Is this partition itself the correct partition?
If it's wrong, you eliminate that partition:
So mid is eliminated after you determine it's wrong.

We're binary searching:
The number of elements we take from the smaller array for the left partition.
Every element on the left is ≤ every element on the right.

A: [1,3 | ]
B: [2 | 4,5,6]

Aleft  = 3
Aright = +∞

Bleft  = 2
Bright = 4

The partition is valid if:
Aleft <= Bright
AND
Bleft <= Aright

If Aleft > Bright, That means we've taken too many elements from A.
We need fewer elements from A:
right = partitionA - 1
If Bleft > Aright
then we haven't taken enough elements from A.
left = partitionA + 1


class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        if (nums2.length < nums1.length){
            return findMedianSortedArrays(nums2, nums1);
        }

        int m = nums1.length;
        int n = nums2.length;
        int total = (m + n + 1)/2;

        int left = 0;  // 0
        int right = m; //4 
        
        A = [1, 3, 5]
        there are 4 possible partition positions:
           | 1 | 3 | 5 |
            0   1   2   3

        //nums1 = [1,2. 3,4]
        //nums2 = [3,4. 5,6]

        while (left <= right){
            int cutA = left + (right - left)/2; //2
            int cutB = total - cutA;
            int maxLeft1 = (cutA == 0) ? Integer.MIN_VALUE : nums1[cutA - 1];
            int maxLeft2 = (cutB == 0)?  Integer.MIN_VALUE : nums2[cutB - 1];

            int minRight1 = (cutA == m) ? Integer.MAX_VALUE : nums1[cutA];
            int minRight2 = ( cutB == n) ? Integer.MAX_VALUE : nums2[cutB];

            if (isValid(maxLeft1, maxLeft2, minRight1, minRight2)){
                if ((m + n ) % 2 == 0){
                    int maxLeft = Math.max(maxLeft1, maxLeft2);
                    int minRight = Math.min(minRight1, minRight2);
                    return (maxLeft + minRight)/2.0;
                } else {
                    return Math.max(maxLeft1, maxLeft2);
                }
            } else if (maxLeft1 > minRight2 ){
                //more elements in nums1, move right poimter
                right = cutA - 1;
            } else {
                left = cutA + 1;
            }

        }

        return 0.0;

    }

    public boolean isValid(int maxLeft1, int maxLeft2, int minRight1, int minRight2){
        return maxLeft1 <= minRight2 && maxLeft2 <= minRight1;
    }
}
```

### Find Heavier Ball - comparison oracle

```java
 
Invariant : I only compare sums of equal-sized groups, because all normal balls have the same weight.

I won't calculate the sums because that would make each iteration O(n). Since 
every normal ball has identical weight, I can put equal-sized groups on the 
scale and directly use the scale's result to determine which group contains the heavier ball.


balanceWeights(int[] weights, int leftStart, int leftEnd,
                              int rightStart, int rightEnd)
                              
                              

public int findHeavierBall(int[] weights){
	int left = 0;
	int right = weights.length - 1; 


	// left = 3 right = 3 mid = 3
	while (left < right){ 
		int mid = left + (right - left)/2; 
		//[9,7]
		if ((right - left + 1) % 2 == 0){ 
			if (balanceWeights(weights, left, mid, mid+1, right) == 1){
				right = mid; //3
			} else {
				left = mid + 1; 
			}

		} else {
			//[7,7| 7 | 9,7]

			//[9,7]
			if (balanceWeights(weights, left, mid-1, mid+1, right) == 0){
				return mid;
			} else if (balanceWeights(weights, left, mid-1, mid+1, right) == 1){
				right = mid - 1; //right = 3
			} else {
				left = mid + 1; 
			}

		}


	}
	return left;
}
```

## Testing

| Test case | Purpose |
| --- | --- |
| Two elements `[x, y]` | Exposes mid not moving, wrong left/right update, infinite loops |
| One candidate | |
| Odd number | |
| Even number | |
| Answer at boundary | |

## Edge Cases

lower bound & upper bound can be **one position after the last element**.


So initialize right = array.length
