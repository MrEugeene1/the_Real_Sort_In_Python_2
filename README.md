# Python sort() Method (Descending Order)

A clean and practical Python example that sorts user-entered numbers in descending order using the built-in `list.sort()` method.

## Overview

This script demonstrates a simple console-based sorting flow:
- Ask how many numbers to sort
- Collect numbers from user input
- Sort values from highest to lowest with `sort(reverse=True)`
- Print the sorted list

It is ideal for beginners learning Python list operations and for anyone who wants a quick, professional template.

## File Structure

```
.
|-- bubbleSort.py
|-- README.md
```

## Requirements

- Python 3.x

## How to Run

Use the command below from the project directory:

```bash
py bubbleSort.py
```

## Core Descending Sort Logic

```python
my_list.sort(reverse=True)
```

### What this means
- `sort()` sorts the existing list in place.
- `reverse=True` changes order to descending (largest to smallest).

## Example Run

```text
How many elements do you want to sort: 5
Enter a list element: 12
Enter a list element: 3
Enter a list element: 7
Enter a list element: 1
Enter a list element: 9

Sorted:
[12.0, 9.0, 7.0, 3.0, 1.0]
1 comparisons
```

## Why Use Python sort()

Python uses Timsort internally, which is highly optimized for real applications.

Benefits:
- Fast and reliable
- Stable sorting behavior
- Clean and readable code
- Works great for most production tasks

## Complexity

- Best case: O(n)
- Average case: O(n log n)
- Worst case: O(n log n)

## Note About the Counter

Your script currently increments `counter` once and prints it as `comparisons`.

That value is not an actual comparison count. It is better interpreted as a simple operation marker.

Recommended label:
- `operations`

## Optional Improvements

- Rename output text from `comparisons` to `operations`.
- Add `try/except` to handle invalid input safely.
- Move code into a function for better structure and testing.
- Add support for both ascending and descending modes.

## License

Educational and personal use.
# the_Real_Sort_In_Python_2
