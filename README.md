# DSA Important Questions

## Array

### 1. Find an element `x` in an array (Linear Search)

**Problem Statement:**

Take an array and an integer `x` as input. Check whether `x` exists in the array. Print **"Match Found"** if the element exists; otherwise print **"Match Not Found"**.

<details>
<summary>Click to view code</summary>

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cout << "Enter number of elements: ";
    cin >> n;

    int arr[n];

    for (int i = 0; i < n; i++) {
        cout << "Enter element " << i + 1 << ": ";
        cin >> arr[i];
    }

    int x;
    cout << "Enter element to search: ";
    cin >> x;

    bool found = false;

    for (int i = 0; i < n; i++) {
        if (arr[i] == x) {
            found = true;
            break;
        }
    }

    if (found)
        cout << "Match Found";
    else
        cout << "Match Not Found";

    return 0;
}
```

</details>

---


### 2. Find the Maximum Element in an Array

**Problem Statement:**

Take an array of `N` integers as input. Find and print the maximum element present in the array.

<details>
<summary>Click to view code</summary>

```cpp
#include <iostream>
#include <climits>
using namespace std;

int main() {
    int n;
    cout << "Enter the length of the array: ";
    cin >> n;

    int arr[n];

    // Input array
    for (int i = 0; i < n; i++) {
        cout << "Enter element at index " << i << ": ";
        cin >> arr[i];
    }

    // Find maximum element
    int maximum = INT_MIN;

    for (int i = 0; i < n; i++) {
        if (arr[i] > maximum) {
            maximum = arr[i];
        }
    }

    // Output
    cout << "Maximum Element: " << maximum;

    return 0;
}
```

</details>

---
