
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

## Step-by-Step Execution of the C Program

### Program:
```c
#include <string.h>
#include <stdio.h>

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

    return 0;
}
```

### Step-by-Step Execution:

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

### Printf Statements:

1. **First `printf` statement:**
   ```c
   printf("%c\n", --*ptr1--);
   ```
   - `*ptr1` → `'f'`
   - `--*ptr1` → `'e'` (decrement)
   - `ptr1--` → move pointer to `'e'` (previous character)
   - Output: `'e'`

2. **Second `printf` statement:**
   ```c
   printf("%c\n", --*--ptr1);
   ```
   - `--ptr1` → move back from `'e'` to `'d'`
   - `*ptr1` → `'d'`
   - `--*ptr1` → decrement `'d'` to `'c'`
   - Output: `'c'`

3. **Third `printf` statement:**
   ```c
   printf("%c\n", --*(ptr1--));
   ```
   - `*ptr1` → `'c'`
   - `--*ptr1` → decrement `'c'` to `'b'`
   - `ptr1--` → move back to `'b'`
   - Output: `'b'`

4. **Fourth `printf` statement:**
   ```c
   printf("%c\n", --*(ptr1));
   ```
   - `*ptr1` → `'b'`
   - `--*ptr1` → decrement `'b'` to `'a'`
   - Output: `'b'`

5. **Fifth `printf` statement:**
   ```c
   printf("%c\n", *ptr1);
   ```
   - `*ptr1` → `'a'`
   - Output: `'b'`

6. **Sixth `printf` statement:**
   ```c
   printf("%s\n", a);
   ```
   - `a` is `"abbbee"`
   - Output: `"abbbee"`

### Final Output:
```
e
c
b
b
b
abbbee
```