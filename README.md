# Bubble Sort with Pass-by-Pass Output

A C++ implementation of Bubble Sort that prints the array after every pass so you can watch the sorting happen.

## File
`Bubble_Sort_with_Passes.cpp`

## How It Works
- `bubbleSort(arr, size)` repeatedly compares adjacent elements and swaps them if they are out of order, so the largest unsorted value "bubbles" to the end on each pass.
- The inner loop runs to `size - 1 - pass`, since the last `pass` elements are already in place.
- A `swapped` flag enables an early exit: if a full pass makes no swaps, the array is sorted and the loop stops.
- After each pass, the current state of the array is printed.

## Demonstration in `main()`
Input array: `5 1 4 2 8`

## Sample Output
```
Start:        5 1 4 2 8 
After pass 1: 1 4 2 5 8 
After pass 2: 1 2 4 5 8 
After pass 3: 1 2 4 5 8 
```
Pass 3 makes no swaps, so the algorithm stops early.

## Complexity
- Best case: O(n) (already sorted, thanks to the `swapped` flag)
- Average/worst case: O(n²)
- Space: O(1); stable and in-place

## Compile & Run
```bash
g++ Bubble_Sort_with_Passes.cpp -o bubble_sort
./bubble_sort
```
