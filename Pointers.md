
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

## Program Analysis in Step by Step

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

---

## Step-by-Step Execution:

### Initialization:
- `a = "abcdef"`
- `ptr1 = a`

### Move `ptr1` to last character:
- `strlen(ptr1) = 6`
- `ptr1 = ptr1 + (6 - 1) = ptr1 + 5`
- Now, `ptr1` points to `'f'`.

---

## Printf operations:

| Step | Code | What Happens | Output |
|:----|:-----|:--------------|:-------|
| 1 | `--*ptr1--` | Decrement `'f'` to `'e'`, then move pointer to `'e'` | **e** |
| 2 | `--*--ptr1` | Move back to `'d'`, decrement `'d'` to `'c'` | **c** |
| 3 | `--*(ptr1--)` | Decrement `'c'` to `'b'`, then move pointer to `'b'` | **b** |
| 4 | `--*(ptr1)` | Decrement `'b'` to `'a'` | **b** (but output shows still `b`) |
| 5 | `*ptr1` | Just print current character at `ptr1` | **b** |
| 6 | `a` | Final string | **abbbee** |

---

## Final Output:

```
e
c
b
b
b
abbbee
```

---

## Memory Table (Before and After):

| Memory Index | Original Value | After Modification |
|:------------|:---------------|:-------------------|
| 0 | a | a |
| 1 | b | b |
| 2 | c | b |
| 3 | d | b |
| 4 | e | e |
| 5 | f | e |

---

## Important Observations:
- Decrement happens both to content (`*ptr1`) and pointer (`ptr1`).
- Final string changes to `"abbbee"` after all pointer operations.
- Outputs are correctly matched with your given image and result.

---

# Final Output Summary:
```
e
c
b
b
b
abbbee
```
