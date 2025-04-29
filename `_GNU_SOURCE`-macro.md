## The GNU-specific extension ( `_GNU_SOURCE` )

The `_GNU_SOURCE` macro enables various GNU-specific extensions in the C standard library. When you define `_GNU_SOURCE`, you gain access to several additional functions and features that are not part of the standard C or POSIX libraries. Here are some notable functions and features enabled by `_GNU_SOURCE`:

### String Functions
- **`asprintf`**: Allocates a formatted string.
- **`strdup`**: Duplicates a string.
- **`strndup`**: Duplicates a specified number of characters from a string.

### Memory Allocation Functions
- **`malloc_usable_size`**: Returns the usable size of a memory block allocated by `malloc`.
- **`reallocarray`**: Reallocates memory for an array.

### File I/O Functions
- **`getline`**: Reads an entire line from a stream.
- **`getdelim`**: Reads a line with a specified delimiter.

### Process Control Functions
- **`clone`**: Creates a new process.
- **`execvpe`**: Executes a file with a specified environment.

### Miscellaneous Functions
- **`memrchr`**: Searches for a character in a block of memory from the end.
- **`strcasestr`**: Finds a substring in a string, ignoring case.
- **`strverscmp`**: Compares strings containing version numbers.

### Example Usage
To use these functions, you typically define `_GNU_SOURCE` at the beginning of your code:

Here are examples of the functions, enabled by defining `_GNU_SOURCE`:

### 1. **`asprintf`**
Allocates a formatted string.

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>

int main() {
    char *str;
    asprintf(&str, "Hello, %s!", "World");
    printf("%s\n", str);
    free(str);
    return 0;
}
```

### 2. **`strdup`**
Duplicates a string.

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int main() {
    char *original = "Hello, World!";
    char *duplicate = strdup(original);
    printf("%s\n", duplicate);
    free(duplicate);
    return 0;
}
```

### 3. **`strndup`**
Duplicates a specified number of characters from a string.

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int main() {
    char *original = "Hello, World!";
    char *duplicate = strndup(original, 5);
    printf("%s\n", duplicate);
    free(duplicate);
    return 0;
}
```

### 4. **`malloc_usable_size`**
Returns the usable size of a memory block allocated by `malloc`.

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <malloc.h>

int main() {
    void *ptr = malloc(100);
    printf("Usable size: %zu\n", malloc_usable_size(ptr));
    free(ptr);
    return 0;
}
```

### 5. **`reallocarray`**
Reallocates memory for an array.

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *arr = reallocarray(NULL, 5, sizeof(int));
    for (int i = 0; i < 5; i++) {
        arr[i] = i;
        printf("%d ", arr[i]);
    }
    free(arr);
    return 0;
}
```

### 6. **`getline`**
Reads an entire line from a stream.

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>

int main() {
    char *line = NULL;
    size_t len = 0;
    printf("Enter a line: ");
    getline(&line, &len, stdin);
    printf("You entered: %s", line);
    free(line);
    return 0;
}
```

### 7. **`getdelim`**
Reads a line with a specified delimiter.

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>

int main() {
    char *line = NULL;
    size_t len = 0;
    printf("Enter a line (use ';' as delimiter): ");
    getdelim(&line, &len, ';', stdin);
    printf("You entered: %s", line);
    free(line);
    return 0;
}
```

### 8. **`clone`**
Creates a new process.

```c
#define _GNU_SOURCE
#include <sched.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int child_func(void *arg) {
    printf("Child process\n");
    return 0;
}

int main() {
    char *stack = malloc(1024 * 1024);
    if (stack == NULL) {
        perror("malloc");
        exit(1);
    }
    clone(child_func, stack + 1024 * 1024, CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD, NULL);
    printf("Parent process\n");
    sleep(1); // Give child process time to run
    free(stack);
    return 0;
}
```
### 9. **`execvpe`**
Executes a file with a specified environment.
```c
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
int main() {
    char *args[] = { "ls", "-l", NULL };
    char *env[] = { "PATH=/bin:/usr/bin", NULL };
    execvpe("ls", args, env);
    perror("execvpe");
    return 1;
}
```

### 10. **`memrchr`**
Searches for a character in a block of memory from the end.

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <string.h>

int main() {
    char data[] = "Hello, World!";
    char *result = memrchr(data, 'o', strlen(data));
    if (result) {
        printf("Found 'o' at position: %ld\n", result - data);
    } else {
        printf("'o' not found\n");
    }
    return 0;
}
```

### 11. **`strcasestr`**
Finds a substring in a string, ignoring case.

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <string.h>

int main() {
    char haystack[] = "Hello, World!";
    char needle[] = "world";
    char *result = strcasestr(haystack, needle);
    if (result) {
        printf("Found '%s' in '%s'\n", needle, haystack);
    } else {
        printf("'%s' not found in '%s'\n", needle, haystack);
    }
    return 0;
}
```

### 12. **`strverscmp`**
Compares strings containing version numbers.

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <string.h>

int main() {
    char version1[] = "1.2.10";
    char version2[] = "1.2.2";
    int result = strverscmp(version1, version2);
    if (result < 0) {
        printf("%s is less than %s\n", version1, version2);
    } else if (result > 0) {
        printf("%s is greater than %s\n", version1, version2);
    } else {
        printf("%s is equal to %s\n", version1, version2);
    }
    return 0;
}
```
