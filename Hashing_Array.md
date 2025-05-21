---

## ✅ 1. **Count Frequency of Elements**

### 🔹 Problem:
Count how many times each number appears in the array.

### 💡 C Code:
```c
#include <stdio.h>

#define MAX 1000

int main() {
    int arr[] = {1, 2, 2, 3, 1, 4, 2, 3};
    int n = sizeof(arr) / sizeof(arr[0]);
    int hash[MAX] = {0};

    for (int i = 0; i < n; i++) {
        hash[arr[i]]++;
    }

    for (int i = 0; i < MAX; i++) {
        if (hash[i] > 0) {
            printf("%d -> %d times\n", i, hash[i]);
        }
    }

    return 0;
}
```

---

## ✅ 2. **Find the First Repeating Element**

### 🔹 Problem:
Find the first element that appears more than once.

### 💡 C Code:
```c
#include <stdio.h>

#define MAX 1000

int main() {
    int arr[] = {10, 5, 3, 4, 3, 5, 6};
    int n = sizeof(arr) / sizeof(arr[0]);
    int hash[MAX] = {0};

    for (int i = 0; i < n; i++) {
        hash[arr[i]]++;
    }

    for (int i = 0; i < n; i++) {
        if (hash[arr[i]] > 1) {
            printf("First repeating element: %d\n", arr[i]);
            break;
        }
    }

    return 0;
}
```

---

## ✅ 3. **Check for Duplicates**

### 🔹 Problem:
Check if the array contains any duplicates.

### 💡 C Code:
```c
#include <stdio.h>

#define MAX 1000

int main() {
    int arr[] = {1, 2, 3, 4, 5, 6, 2};
    int n = sizeof(arr) / sizeof(arr[0]);
    int hash[MAX] = {0};
    int found = 0;

    for (int i = 0; i < n; i++) {
        ifhash[arr[i]] == 1) {
            found = 1;
            break;
        }
        hash[arr[i]] = 1;
    }

    if (found)
        printf("Duplicates found.\n");
    else
        printf("No duplicates.\n");

    return 0;
}
```

---

## ✅ 4. **Find the Element with Maximum Frequency**

### 🔹 Problem:
Find the number that appears the most times.

### 💡 C Code:
```c
#include <stdio.h>

#define MAX 1000

int main() {
    int arr[] = {1, 3, 2, 3, 4, 3, 5};
    int n = sizeof(arr) / sizeof(arr[0]);
    int hash[MAX] = {0};

    for (int i = 0; i < n; i++) {
        hash[arr[i]]++;
    }

    int maxFreq = 0, element = -1;
    for (int i = 0; i < MAX; i++) {
        if (hash[i] > maxFreq) {
            maxFreq = hash[i];
            element = i;
        }
    }

    printf("Element with max frequency: %d (%d times)\n", element, maxFreq);

    return 0;
}
```

---

## ✅ 5. **Find Pairs with Given Sum**

### 🔹 Problem:
Given an array and a target sum, find all pairs of elements that add up to the target.

### 💡 C Code:
```c
#include <stdio.h>

#define MAX 1000

int main() {
    int arr[] = {1, 4, 5, 7, 3, 2};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 6;
    int hash[MAX] = {0};

    for (int i = 0; i < n; i++) {
        int complement = target - arr[i];
        if (complement >= 0 && hash[complement]) {
            printf("Pair found: (%d, %d)\n", arr[i], complement);
        }
        hash[arr[i]] = 1;
    }

    return 0;
}
```

---

## ✅ 6. **Find Missing Number in a Range**

### 🔹 Problem:
Given numbers from 1 to n with one missing, find the missing number.

### 💡 C Code:
```c
#include <stdio.h>

int main() {
    int arr[] = {1, 2, 4, 5, 6};
    int n = sizeof(arr) / sizeof(arr[0]) + 1; // One number is missing
    int total = n * (n + 1) / 2;
    int sum = 0;

    for (int i = 0; i < n - 1; i++) {
        sum += arr[i];
    }

    printf("Missing number is: %d\n", total - sum);

    return 0;
}
```

---

## ✅ 7. **Find All Elements That Appear More Than n/3 Times**

### 🔹 Problem:
In an array of size n, find all elements that appear more than n/3 times.

### 💡 C Code (Using Hash Array):
```c
#include <stdio.h>

#define MAX 1000

int main() {
    int arr[] = {1, 2, 3, 1, 2, 1, 1};
    int n = sizeof(arr) / sizeof(arr[0]);
    int hash[MAX] = {0};

    for (int i = 0; i < n; i++) {
        hash[arr[i]]++;
    }

    printf("Elements appearing more than n/3 times:\n");
    for (int i = 0; i < MAX; i++) {
        if (hash[i] > n / 3) {
            printf("%d\n", i);
        }
    }

    return 0;
}
```

---