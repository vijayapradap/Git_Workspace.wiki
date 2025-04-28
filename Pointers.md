
### Example 1: `*++ptr`
```c
#include <stdio.h>

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    int *ptr = arr;

    // *++ptr: Increment the pointer, then dereference it
    printf("*++ptr: %d\n", *++ptr); // Points to arr[1], prints 20

    return 0;
}
```

### Example 2: `++*ptr`
```c
#include <stdio.h>

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    int *ptr = arr;

    // ++*ptr: Dereference the pointer, then increment the value
    printf("++*ptr: %d\n", ++*ptr); // Increments arr[0] to 11, prints 11

    return 0;
}
```

### Example 3: `++*ptr++`
```c
#include <stdio.h>

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    int *ptr = arr;

    // ++*ptr++: Dereference the pointer, increment the value, then increment the pointer
    printf("++*ptr++: %d\n", ++*ptr++); // Increments arr[0] to 11, prints 11, then moves to arr[1]

    // Print the updated array
    for (int i = 0; i < 5; i++) {
        printf("arr[%d]: %d\n", i, arr[i]);
    }

    return 0;
}
```

### Example 4: `*ptr++`
```c
#include <stdio.h>

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    int *ptr = arr;

    // *ptr++: Dereference the pointer, then increment the pointer
    printf("*ptr++: %d\n", *ptr++); // Prints arr[0] (10), then moves to arr[1]

    // Print the next element
    printf("Next element: %d\n", *ptr); // Prints arr[1] (20)

    return 0;
}
```

### Example 5: `*ptr--`
```c
#include <stdio.h>

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    int *ptr = arr + 4; // Point to the last element

    // *ptr--: Dereference the pointer, then decrement the pointer
    printf("*ptr--: %d\n", *ptr--); // Prints arr[4] (50), then moves to arr[3]

    // Print the previous element
    printf("Previous element: %d\n", *ptr); // Prints arr[3] (40)

    return 0;
}
```

### Example 6: `*--ptr`
```c
#include <stdio.h>

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    int *ptr = arr + 4; // Point to the last element

    // *--ptr: Decrement the pointer, then dereference it
    printf("*--ptr: %d\n", *--ptr); // Moves to arr[3], prints 40

    return 0;
}
```

### Example 7: `*ptr += 2`
```c
#include <stdio.h>

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    int *ptr = arr;

    // *ptr += 2: Dereference the pointer, then add 2 to the value
    *ptr += 2;
    printf("*ptr += 2: %d\n", *ptr); // Prints arr[0] (12)

    return 0;
}
```

### Example 8: `*(ptr + 2)`
```c
#include <stdio.h>

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    int *ptr = arr;

    // *(ptr + 2): Access the third element using pointer arithmetic
    printf("*(ptr + 2): %d\n", *(ptr + 2)); // Prints arr[2] (30)

    return 0;
}
```
### Code Explanation

```c
#include <string.h>
int main() {
    char a[] = "abcdef";
    char *ptr1 = a;
    ptr1 = ptr1 + (strlen(ptr1) - 1);
    printf("%c\n", --*ptr1--);
    printf("%c\n", --*--ptr1);
    printf("%c\n", --*(ptr1--));
    printf("%c\n", --*(ptr1));
    printf("%c\n", *ptr1);
    printf("%s\n", a);
}
```

### Step-by-Step Execution

1. **Initialization:**
   ```c
   char a[] = "abcdef";
   char *ptr1 = a;
   ```
   - `a` is an array of characters initialized to `"abcdef"`.
   - `ptr1` is a pointer pointing to the first element of `a`, i.e., `ptr1 = &a[0]`.

2. **Move `ptr1` to the last character:**
   ```c
   ptr1 = ptr1 + (strlen(ptr1) - 1);
   ```
   - `strlen(ptr1)` returns the length of the string `"abcdef"`, which is 6.
   - `ptr1 = ptr1 + (6 - 1)` moves `ptr1` to point to the last character `'f'`.

3. **First `printf` statement:**
   ```c
   printf("%c\n", --*ptr1--);
   ```
   - `--*ptr1--`:
     - `*ptr1` is `'f'`.
     - `--*ptr1` decrements `'f'` to `'e'`.
     - `ptr1--` moves `ptr1` to point to the previous character `'e'`.
   - Output: `'e'`.

4. **Second `printf` statement:**
   ```c
   printf("%c\n", --*--ptr1);
   ```
   - `--*--ptr1`:
     - `--ptr1` moves `ptr1` to point to `'d'`.
     - `*ptr1` is `'d'`.
     - `--*ptr1` decrements `'d'` to `'c'`.
   - Output: `'c'`.

5. **Third `printf` statement:**
   ```c
   printf("%c\n", --*(ptr1--));
   ```
   - `--*(ptr1--)`:
     - `*ptr1` is `'c'`.
     - `--*ptr1` decrements `'c'` to `'b'`.
     - `ptr1--` moves `ptr1` to point to the previous character `'b'`.
   - Output: `'b'`.

6. **Fourth `printf` statement:**
   ```c
   printf("%c\n", --*(ptr1));
   ```
   - `--*(ptr1)`:
     - `*ptr1` is `'b'`.
     - `--*ptr1` decrements `'b'` to `'a'`.
   - Output: `'a'`.

7. **Fifth `printf` statement:**
   ```c
   printf("%c\n", *ptr1);
   ```
   - `*ptr1`:
     - `ptr1` is pointing to `'a'`.
   - Output: `'a'`.

8. **Sixth `printf` statement:**
   ```c
   printf("%s\n", a);
   ```
   - `a` is `"abcdea"`.
   - Output: `"abcdea"`.

### Final Output

```
e
c
b
a
a
abcdea
```

The pointer `ptr1` moves backward through the string, and each `printf` statement prints the decremented character. The final string `a` is modified to `"abcdea"` due to the decrements.