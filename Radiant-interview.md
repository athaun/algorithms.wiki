# Radiant Technical Interview - Entry Level Software Engineer, Simulation


## Question 1
### 1.1
Given a matrix, if an element in the matrix is 0, set all elements in its row and column to 0.
Matrix may or may not be square. Matrix will have consistent row sizes.
 
Given:
 
```

[4, 0, 2, 2, 5]
[3, 3, 7, 1, 7]
[1, 7, 9, 9, 8]
[0, 1, 1, 1, 2]
[8, 7, 6, 5, 2]
[1, 3, 9, 8, 1]

```
 
Result:
 
```
[0, 0, 0, 0, 0]
[0, 0, 7, 1, 7]
[0, 0, 9, 9, 8]
[0, 0, 0, 0, 0]
[0, 0, 6, 5, 2]
[0, 0, 9, 8, 1]

```

Solution 1:
> I had to compile and run this, I ran into lots of dumb syntax mistakes because of pressure. Oops
```cpp
#include <iostream>
#include <algorithm>

int main() {

    int width = 5;
    int height = 6;
    
    int matrix[6][5] = {{4, 0, 2, 2, 5},
                        {3, 3, 7, 1, 7},
                        {1, 7, 9, 9, 8},
                        {0, 1, 1, 1, 2},
                        {8, 7, 6, 5, 2},
                        {1, 3, 9, 8, 1}};
                

    // Find the centers for each 0 "cross"
    std::vector<std::pair<int, int>> zero_locations;
    for(int y = 0; y < height; y++) {
        for (int x = 0; x < width; x++) {
            if (matrix[y][x] == 0) {
                zero_locations.push_back({x, y});
            }
        }
    }

    // Mark rows and columns using 0s
    for (int i = 0; i < zero_locations.size(); i++) {
        for(int y = 0; y < height; y++) {
            for (int x = 0; x < width; x++) {
                if (x == zero_locations[i].first || y == zero_locations[i].second) {
                    matrix[y][x] = 0;
                }
            }
        }
    }

    // Print 0 locations
    for (int i = 0; i < zero_locations.size(); i++) {
        std::cout << " " << zero_locations[i].first << ", " << zero_locations[i].second << "\n";
    }

    // Print result
    for(int y = 0; y < height; y++) {
        for (int x = 0; x < width; x++) {
        
            std::cout << " " << matrix[y][x] << " "; 
        }
        std::cout << "\n";
    }
}
```

### 1.2
Solve this problem without utilizing any additional memory. Note that the input matrix contains only positive numbers, ie. {x∈Z∣x≥0}. 

solution 2:
```cpp
#include <iostream>

int main() {
    int width = 5;
    int height = 6;

    int matrix[6][5] = {
        {4, 0, 2, 2, 5},
        {3, 3, 7, 1, 7},
        {1, 7, 9, 9, 8},
        {0, 1, 1, 1, 2},
        {8, 7, 6, 5, 2},
        {1, 3, 9, 8, 1}
    };

    // First pass: mark -1s where 0s affect
    for (int y = 0; y < height; ++y) {
        for (int x = 0; x < width; ++x) {
            if (matrix[y][x] == 0) {
                // Mark row
                for (int k = 0; k < width; ++k) {
                    if (matrix[y][k] != 0) matrix[y][k] = -1;
                }
                // Mark column
                for (int k = 0; k < height; ++k) {
                    if (matrix[k][x] != 0) matrix[k][x] = -1;
                }
            }
        }
    }

    // Second pass: convert all -1s to 0s
    for (int y = 0; y < height; ++y) {
        for (int x = 0; x < width; ++x) {
            if (matrix[y][x] == -1) {
                matrix[y][x] = 0;
            }
        }
    }

    // Print result
    for (int y = 0; y < height; ++y) {
        for (int x = 0; x < width; ++x) {
            std::cout << matrix[y][x] << " ";
        }
        std::cout << "\n";
    }

    return 0;
}
```

## Question 2
### 2.1
Let’s say you have a list of N+1 integers between 1 and N. You know there’s at least one duplicate, 
but there might be more. For example, if N=3, your list might be 3, 1, 1, 3 or it might be 1, 3, 2, 2. 
Print out a number that appears in the list more than once. (That is, in the first example, you can print ‘1’ or ‘3’ – you don’t have to print both).

For example:
```
N = 3

1, 2, 2, 3
```

Solution 1:
```
- Allocate an array (T) of size N full of false booleans
- Loop over the list, For each element:
    - Lookup the corresponding index in the array T, if it is true, return this element
      (we have seen this before, it is a duplicate entry)
    - Mark the corresponding index in the array as true 
      (indicating we have seen this number before)
```

### 2.2
Solution 2:

Solve this problem without allocating any additional memory.
> I needed a hint, and I solved this on my own, but he may have not given me full credit because he described the solution before I fully articulated it. 


```
Sort the list in place, then loop over list, comparing each pair of adjacent numbers.
If the numbers are the same, you have found a duplicate. Return.

1, 2, 3, 2 -> sort -> 1, 2, 2, 3

(2, 2 are adjacent in sorted list)
```

### 2.3 
Solve this problem without allocating any additional memory OR modifying the input.

Solution 3:

> I could not solve this, he said most people do not. This following explanation is provided via chatGPT, but is the same as what he described to me. I attempted to figure out how summing the numbers and comparing to N might net me the answer. That was perhaps on the right track, investigate.

#### 🐦 Pigeonhole Principle

If you have N + 1 integers in the range [1, N], then at least one number must repeat (since there are more numbers than possible distinct values).

#### 🔍 Binary Search on Value Range

We can't sort or modify the array, so instead of searching the array indices, we do binary search on the range of values (1 to N), and at each step:
```
Count how many elements in the array are less than or equal to the midpoint.

If there are more than mid such numbers, the duplicate is in the lower half.

Otherwise, it’s in the upper half.
```
This works because if count > mid, it means too many numbers fall in the left side, violating the pigeonhole constraint.

```cpp
#include <iostream>
#include <vector>

int findDuplicate(const std::vector<int>& nums) {
    int left = 1;
    int right = nums.size() - 1; // since nums.size() == N + 1

    while (left < right) {
        int mid = left + (right - left) / 2;

        // Count how many numbers are ≤ mid
        int count = 0;
        for (int num : nums) {
            if (num <= mid) {
                ++count;
            }
        }

        if (count > mid) {
            // Duplicate must be in [left, mid]
            right = mid;
        } else {
            // Duplicate must be in [mid+1, right]
            left = mid + 1;
        }
    }

    return left;
}

int main() {
    std::vector<int> nums = {1, 3, 4, 2, 2}; // Example input
    std::cout << "Duplicate: " << findDuplicate(nums) << std::endl;
    return 0;
}
```

## Question 3
Given that I type in a URL into the address bar and hit enter, describe in as much detail as possible what happens.

## Question 4
Describe as many varietys of system memory, from fasted to slowest as you can.

Solution:
```
Volitile memory (lost on power-down)
- Registers (1 clock cycle)
- L1-L3 Cache, decreasing speed, increasing capacity as distance from registers increases.
- RAM
Non-volitile memory (survives power-cycles)
- SSD
- HDD
- Tape Drive
- Carving into stone (brought up by interviewer as an example of a practical limit of slowness)
```

## Question 5
In 5 minutes, design a Library using code. 
> No further instructions provided, this was an excercise in how I approached the problem.

Solution:
```cpp
class Library {
    std::vector<Book> books;
    std::HashTable<isbn, day_remaining> borrowed_books;
    static DEFAULT_BORROW_PERIOD = 14;

    void add_book(Book& new_book) {
        book.push(new_book);
    }

    void remove_book(Book& new_book) {
        book.remove(new_book);
    }

    Book checkout_book(int isbn) {
        borrowed_books.push({isbn, DEFAULT_BORROW_PERIOD});
        return books.find(isbn);
    }

    void return_book(int isbn) {
        
    }

    void update_library() {
        for (int i in books) {
            i.second --;
        }
    }


}

struct Book {
    int isbn;
    std::string author;
    int page_count;
}
```