### Differences between arrays and dynamically allocated memory in C.

1. **`char arr[10]` vs. `char *arr = malloc(10);`**

   ```c
   #include <stdio.h>
   #include <stdlib.h>

   int main() {
       // Fixed-size array of 10 characters
       char arr[10] = "Hello";

       // Dynamically allocated memory for 10 characters
       char *arr_dyn = malloc(10);
       if (arr_dyn == NULL) {
           printf("Memory allocation failed\n");
           return 1;
       }
       strcpy(arr_dyn, "Hello");

       printf("Fixed array: %s\n", arr);
       printf("Dynamic array: %s\n", arr_dyn);

       free(arr_dyn); // Free the dynamically allocated memory
       return 0;
   }
   ```

2. **`char *arr[10]` vs. `char **arr = malloc(10 * sizeof(char *));`**

   ```c
   #include <stdio.h>
   #include <stdlib.h>

   int main() {
       // Array of 10 pointers to characters
       char *arr[10];
       arr[0] = "Hello";
       arr[1] = "World";

       // Dynamically allocated memory for 10 pointers to characters
       char **arr_dyn = malloc(10 * sizeof(char *));
       if (arr_dyn == NULL) {
           printf("Memory allocation failed\n");
           return 1;
       }
       arr_dyn[0] = "Hello";
       arr_dyn[1] = "World";

       printf("Fixed array of pointers: %s %s\n", arr[0], arr[1]);
       printf("Dynamic array of pointers: %s %s\n", arr_dyn[0], arr_dyn[1]);

       free(arr_dyn); // Free the dynamically allocated memory
       return 0;
   }
   ```

3. **`char **arr[10]` vs. `char ***arr = malloc(10 * sizeof(char **));`**

   ```c
   #include <stdio.h>
   #include <stdlib.h>

   int main() {
       // Array of 10 pointers to pointers to characters
       char *words1[] = {"Hello", "World"};
       char *words2[] = {"C", "Programming"};
       char **arr[10];
       arr[0] = words1;
       arr[1] = words2;

       // Dynamically allocated memory for 10 pointers to pointers to characters
       char ***arr_dyn = malloc(10 * sizeof(char **));
       if (arr_dyn == NULL) {
           printf("Memory allocation failed\n");
           return 1;
       }
       arr_dyn[0] = words1;
       arr_dyn[1] = words2;

       printf("Fixed array of pointers to pointers: %s %s\n", arr[0][0], arr[0][1]);
       printf("Dynamic array of pointers to pointers: %s %s\n", arr_dyn[0][0], arr_dyn[0][1]);

       free(arr_dyn); // Free the dynamically allocated memory
       return 0;
   }
   ```

4. **`char ***arr[10]` vs. `char ****arr = malloc(10 * sizeof(char ***));`**

   ```c
   #include <stdio.h>
   #include <stdlib.h>

   int main() {
       // Array of 10 pointers to pointers to pointers to characters
       char *words1[] = {"Hello", "World"};
       char *words2[] = {"C", "Programming"};
       char **wordArrays[] = {words1, words2};
       char ***arr[10];
       arr[0] = wordArrays;

       // Dynamically allocated memory for 10 pointers to pointers to pointers to characters
       char ****arr_dyn = malloc(10 * sizeof(char ***));
       if (arr_dyn == NULL) {
           printf("Memory allocation failed\n");
           return 1;
       }
       arr_dyn[0] = wordArrays;

       printf("Fixed array of pointers to pointers to pointers: %s %s\n", arr[0][0][0], arr[0][0][1]);
       printf("Dynamic array of pointers to pointers to pointers: %s %s\n", arr_dyn[0][0][0], arr_dyn[0][0][1]);

       free(arr_dyn); // Free the dynamically allocated memory
       return 0;
   }
   ```

### Bit Rotation in C

In assembly language, there are direct instructions for rotating bits left or right. However, in C, we can achieve this using bitwise operations. Here's how you can rotate an 8-bit variable:

### Example: Rotate Right

Consider the variable `val` with an initial value of `0x44` (binary `01000100`). We want to rotate its bits to the right by 1 position.

```c
#include <stdio.h>
#include <stdint.h>

int main()
{
    uint8_t val = 0x44;
    val = ( (val >> 1) | (val << 7) );
    printf("out : %x\n", val);

    return 0;
}
```

### Step-by-Step Explanation:

1. **Initial Value**:
   - `val = 0x44` (binary `01000100`).

2. **Right Shift**:
   - `val >> 1` shifts the bits of `val` one position to the right.
   - Result: `00100010`.

3. **Left Shift**:
   - `val << 7` shifts the bits of `val` seven positions to the left.
   - Result: `10000000`.

4. **Bitwise OR**:
   - Combine the results using the bitwise OR operator (`|`):
   - `00100010 | 10000000` results in `10100010` (binary), which is `0xA2` in hexadecimal.

### Output:
- The final value of `val` after rotation is `0xA2`.

### Example: Rotate Left

If you want to rotate the bits to the left, you can adjust the shifts accordingly. For an 8-bit variable, rotating left by 1 position can be done as follows:

```c
#include <stdio.h>
#include <stdint.h>

int main()
{
    uint8_t val = 0x44;
    val = ( (val << 1) | (val >> 7) );
    printf("out : %x\n", val);

    return 0;
}
```

### Step-by-Step Explanation:

1. **Initial Value**:
   - `val = 0x44` (binary `01000100`).

2. **Left Shift**:
   - `val << 1` shifts the bits of `val` one position to the left.
   - Result: `10001000`.

3. **Right Shift**:
   - `val >> 7` shifts the bits of `val` seven positions to the right.
   - Result: `00000010`.

4. **Bitwise OR**:
   - Combine the results using the bitwise OR operator (`|`):
   - `10001000 | 00000010` results in `10001010` (binary), which is `0x8A` in hexadecimal.

### Output:
- The final value of `val` after rotation is `0x8A`.

### Summary:
- **Rotate Right**: `val = ( (val >> 1) | (val << 7) );`
- **Rotate Left**: `val = ( (val << 1) | (val >> 7) );`

These operations effectively rotate the bits of an 8-bit variable. For a 16-bit variable, you would adjust the shifts accordingly (e.g., `val << 15` for left rotation).

### Duality of Array Names

In C, array names serve two purposes:
1. **Label for the group of elements**: An array name represents the entire array.
2. **Pointer to the base element**: An array name acts as a constant pointer to the first element of the array.

### Example:

Consider the following array declaration:
```c
#include <stdio.h>

int main() {
    int test_arr[5] = {1, 2, 3, 4, 5};

    // Accessing elements using array name as a pointer
    printf("First element: %d\n", *test_arr);         // Output: 1
    printf("Third element: %d\n", *(test_arr + 2));   // Output: 3

    // Accessing elements using array indexing
    printf("First element: %d\n", test_arr[0]);       // Output: 1
    printf("Third element: %d\n", test_arr[2]);       // Output: 3

    return 0;
}
```

### Explanation:

1. **Array Declaration**:
   ```c
   int test_arr[5] = {1, 2, 3, 4, 5};
   ```
   Here, `test_arr` is an array of 5 integers.

2. **Pointer to the Base Element**:
   - `test_arr` acts as a pointer to the first element of the array.
   - `*test_arr` dereferences this pointer, giving the value of the first element (`1`).

3. **Pointer Arithmetic**:
   - `*(test_arr + 2)` uses pointer arithmetic to access the third element of the array.
   - `test_arr + 2` points to the third element, and dereferencing it (`*`) gives the value (`3`).

4. **Array Indexing**:
   - `test_arr[0]` directly accesses the first element of the array.
   - `test_arr[2]` directly accesses the third element of the array.

### Summary:
- **Array Name as Pointer**: `test_arr` is a constant pointer to the first element.
- **Pointer Arithmetic**: You can perform arithmetic on `test_arr` to access other elements.
- **Array Indexing**: You can use the array indexing notation to access elements.

This duality allows you to use array names both as labels for the entire array and as pointers to individual elements, providing flexibility in how you access and manipulate array data.

### Duality of Array Names

### Explanation:

In C, the expression `arr[i]` is equivalent to `*(arr + i)`. This means that `arr[i]` accesses the element at index `i` of the array `arr`.

Similarly, `i[arr]` is equivalent to `*(i + arr)`, which accesses the element at index `i` of the array `arr`. Since addition is commutative, `arr + i` is the same as `i + arr`.

### Example:

Here's a simple example to illustrate this:

```c
#include <stdio.h>

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    int i = 2;
    int j = 7;

    // Using traditional array indexing
    arr[i] = j;
    printf("arr[%d] = %d\n", i, arr[i]); // Output: arr[2] = 7

    // Using swapped array name and index
    i[arr] = j;
    printf("i[arr] = %d\n", i[arr]); // Output: i[arr] = 7

    return 0;
}
```

### Output:
```
arr[2] = 7
i[arr] = 7
```

### Summary:
- `arr[i]` and `i[arr]` are interchangeable in C.
- Both expressions access the same element in the array.