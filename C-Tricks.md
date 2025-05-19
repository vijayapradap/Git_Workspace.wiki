# Hidden C tricks: [Link1](https://jorenar.com/blog/less-known-c) and [Link2](https://techbeamers.com/top-c-programming-tips-and-tricks-for-you/)

## **1. Comma Operator** (Evaluating multiple expressions in a single statement)
```c
#include <stdio.h>

int main() {
    int x = 0, y = 10;

    while (x++, y--) {  // Both x and y are updated in the same loop
        printf("x: %d, y: %d\n", x, y);
    }

    return 0;
}
```
**Conventional Approach:**
```c
int x = 0, y = 10;
while (x < 10 && y > 0) {
    x++;   // Separate increment
    y--;   // Separate decrement
}
```
**Using Comma Operator:**
```c
int x = 0, y = 10;
while (x++, y--) { // Both variables update in a single statement
}
```
🔹 The comma operator allows multiple expressions in a single statement, making loops cleaner.

**Pros**: Allows multiple expressions in a single statement. \
**Cons**: Can reduce readability, making debugging harder.

## **2. Compound Literals** (Creating unnamed objects on the fly)
```c
#include <stdio.h>

struct Point {
    int x, y;
};

int main() {
    struct Point p = (struct Point){10, 20}; // Creating a temporary struct

    printf("Point: (%d, %d)\n", p.x, p.y);

    return 0;
}
```
**Conventional Approach:**
```c
struct Point p;
p.x = 10;
p.y = 20;
```
**Using Compound Literals:**
```c
struct Point p = (struct Point){10, 20};
```
🔹 Compound literals simplify initialization without extra variable assignments.

**Pros**: Enables temporary objects without extra variables. \
**Cons**: Not widely supported in older compilers.

## **3. Flexible Array Members** (Defining dynamic-sized arrays in structures)
```c
#include <stdio.h>
#include <stdlib.h>

struct Data {
    int size;
    int values[]; // Flexible array member
};

int main() {
    int n = 5;
    struct Data* d = malloc(sizeof(struct Data) + n * sizeof(int)); // Allocate enough memory
    d->size = n;

    for (int i = 0; i < n; i++) d->values[i] = i * 10; 

    for (int i = 0; i < d->size; i++) printf("%d ", d->values[i]);

    free(d);
    return 0;
}
```
**Conventional Approach:**
```c
struct Data {
    int size;
    int values[100];  // Fixed array, wasting memory if fewer elements are needed
};
```
**Using Flexible Array Members:**
```c
struct Data* d = malloc(sizeof(struct Data) + n * sizeof(int));
```
🔹 Saves memory by dynamically allocating just the required space.

**Pros**: Saves memory by dynamically allocating space. \
**Cons**: Requires manual memory management, increasing risk of memory leaks.

## **4. Designated Initializers** (Initializing specific structure members)
```c
#include <stdio.h>

struct Config {
    int width;
    int height;
    int fullscreen;
};

int main() {
    struct Config settings = {.width = 1920, .fullscreen = 1}; // Partial initialization

    printf("Width: %d, Fullscreen: %d\n", settings.width, settings.fullscreen);

    return 0;
}
```
**Conventional Approach:**
```c
struct Config settings = {1920, 1080, 1}; // Must follow the order
```
**Using Designated Initializers:**
```c
struct Config settings = {.width = 1920, .fullscreen = 1}; // More readable
```
🔹 Allows skipping members while keeping clarity.

**Pros**: Improves readability and avoids unnecessary assignments. \
**Cons**: Not available in older C standards (before C99).

## **5. Statement Expressions** (Defining expressions inside blocks, GCC extension)
```c
#include <stdio.h>

#define SQUARE(x) ({ int _tmp = (x); _tmp * _tmp; }) // Statement expression

int main() {
    int num = 4;
    printf("Square of %d: %d\n", num, SQUARE(num));

    return 0;
}
```
**Conventional Approach:**
```c
int square(int x) {
    return x * x;
}
printf("%d", square(4));
```
**Using Statement Expressions:**
```c
#define SQUARE(x) ({ int _tmp = (x); _tmp * _tmp; })
printf("%d", SQUARE(4));
```
🔹 Provides inline function-like behavior without function overhead.

**Pros**: Allows inline function-like behavior. \
**Cons**: Not portable—works only with GCC.

## **6. Multi-character Constants** (Packing multiple characters into an integer)
```c
#include <stdio.h>

int main() {
    int code = 'ABCD'; // Stored as a single integer

    printf("Multi-character constant: %d\n", code);

    return 0;
}
```
**Conventional Approach:**
```c
char code[] = "ABCD";  // Stored as a character array
```
**Using Multi-character Constants:**
```c
int code = 'ABCD'; // Stored as an integer
```
🔹 Useful for low-level encoding or compression.

**Pros**: Useful for encoding multiple characters into an integer. \
**Cons**: Behavior is compiler-dependent and not always predictable.

## **7. Bit Fields** (Optimizing memory usage with precise bit allocations)
```c
#include <stdio.h>

struct Flags {
    unsigned int isOnline : 1;
    unsigned int isAdmin : 1;
    unsigned int hasMessages : 1;
};

int main() {
    struct Flags user = {1, 0, 1};

    printf("Online: %s\n", user.isOnline ? "Yes" : "No");
    printf("Admin: %s\n", user.isAdmin ? "Yes" : "No");
    printf("Messages: %s\n", user.hasMessages ? "Yes" : "No");

    return 0;
}
```
**Conventional Approach:**
```c
struct Flags {
    int isOnline;
    int isAdmin;
    int hasMessages;
};  // Takes up extra memory
```
**Using Bit Fields:**
```c
struct Flags {
    unsigned int isOnline : 1;
    unsigned int isAdmin : 1;
    unsigned int hasMessages : 1;
};
```
🔹 Reduces memory usage, especially beneficial in embedded systems.

**Pros**: Saves memory by using precise bit allocations. \
**Cons**: Bit field sizes are compiler-dependent, making portability tricky.

## **8. X-Macros** (Generating repetitive code efficiently)
```c
#include <stdio.h>

// Define macro for items
#define ITEM_LIST \
    X(Apple) \
    X(Banana) \
    X(Cherry)

// Generate an enum using macro
#define X(name) ITEM_##name,
typedef enum { ITEM_LIST } ItemType;
#undef X

// Generate string array using macro
#define X(name) #name,
const char* ItemNames[] = { ITEM_LIST };
#undef X

int main() {
    for (int i = 0; i < 3; i++) {
        printf("Item %d: %s\n", i, ItemNames[i]);
    }
    return 0;
}
```
**Conventional Approach:**
```c
enum ItemType { Apple, Banana, Cherry };
const char* ItemNames[] = { "Apple", "Banana", "Cherry" };
```
**Using X-Macros:**
```c
#define ITEM_LIST \
    X(Apple) \
    X(Banana) \
    X(Cherry)

#define X(name) ITEM_##name,
enum ItemType { ITEM_LIST };
#undef X
```
🔹 Automates repetitive definitions, reducing errors.

**Pros**: Automates repetitive code generation. \
**Cons**: Can be difficult to debug and maintain.

## **9. Using `scanf()` Return Value for EOF Detection**
Instead of checking for EOF manually, you can use:
```c
while (~scanf("%d", &n)) { 
    printf("Read: %d\n", n);
}
```
🔹 The `~scanf()` trick works because `scanf()` returns `-1` on EOF, and bitwise negation (`~`) flips it to `0`, terminating the loop.

## **10. Printing "Success" Using `%m` in `printf()`**
```c
#include <stdio.h>
#include <errno.h>

int main() {
    errno = 0;
    printf("%m\n"); // Prints "Success" when errno == 0
    return 0;
}
```
🔹 `%m` prints the last error message, but when `errno == 0`, it prints `"Success"`.

## **11. Calling Functions at Program Termination (`atexit()`)**
```c
#include <stdio.h>
#include <stdlib.h>

void goodbye() {
    printf("Program is exiting...\n");
}

int main() {
    atexit(goodbye); // Registers function to run at exit
    printf("Hello, World!\n");
    return 0;
}
```
🔹 Ensures cleanup functions run before the program exits.

## **12. Using `offsetof()` to Get Structure Member Offset**
```c
#include <stdio.h>
#include <stddef.h>

struct Data {
    int id;
    char name[20];
    double salary;
};

int main() {
    printf("Offset of 'salary': %zu\n", offsetof(struct Data, salary));
    return 0;
}
```
🔹 Helps in **low-level memory manipulation**.

## **13. Using `__builtin_popcount()` to Count Set Bits (GCC)**
```c
#include <stdio.h>

int main() {
    int num = 29; // Binary: 11101
    printf("Set bits: %d\n", __builtin_popcount(num));
    return 0;
}
```
🔹 **Efficiently counts** the number of `1`s in a binary representation.

## **14. Using `assert()` for Debugging**
```c
#include <stdio.h>
#include <assert.h>

int main() {
    int x = 5;
    assert(x > 0); // If false, program terminates
    printf("Assertion passed!\n");

    return 0;
}
```
🔹 **Helps catch bugs** during development.

## **15. Using `va_list` for Variable Arguments in Functions**
```c
#include <stdio.h>
#include <stdarg.h>

void printNumbers(int count, ...) {
    va_list args;
    va_start(args, count);

    for (int i = 0; i < count; i++) {
        printf("%d ", va_arg(args, int));
    }

    va_end(args);
}

int main() {
    printNumbers(3, 10, 20, 30);
    return 0;
}
```
🔹 **Handles multiple arguments dynamically**.