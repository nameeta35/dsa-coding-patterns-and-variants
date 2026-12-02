# Peak Element in a Mountain Array

## Java solution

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
```

## Out-of-bounds access

If `mid = 0` or `mid = arr.length - 1`, accessing `arr[mid - 1]` or `arr[mid + 1]`, respectively, goes out of range. Be careful when using `while (left <= right)` instead of `while (left < right)` without checking boundaries before accessing neighbors.
