Differences between arrays and dynamically allocated memory in C.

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