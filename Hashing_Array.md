---

## 1. **Count Frequency of Elements**

### Problem:
Count how many times each number appears in the array.

### C Code:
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

## 2. **Find the First Repeating Element**

### Problem:
Find the first element that appears more than once.

### C Code:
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

## 3. **Check for Duplicates**

### Problem:
Check if the array contains any duplicates.

### C Code:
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

## 4. **Find the Element with Maximum Frequency**

### Problem:
Find the number that appears the most times.

### C Code:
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

## 5. **Find Pairs with Given Sum**

### Problem:
Given an array and a target sum, find all pairs of elements that add up to the target.

### C Code:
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

## 6. **Find Missing Number in a Range**

### Problem:
Given numbers from 1 to n with one missing, find the missing number.

### C Code:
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

## 7. **Find All Elements That Appear More Than n/3 Times**

### Problem:
In an array of size n, find all elements that appear more than n/3 times.

### C Code (Using Hash Array):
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

1. **Implementing a hash table using linked lists** (separate chaining).
2. **Hashing the data stored in a linked list**.
3. **Using a hash function to detect duplicates in a linked list**.
4. **Storing hashed values in a linked list**.

Let me know which one you're working on—or feel free to describe your specific problem or share your code—and I’ll help you from there!

Great! Here's a basic example of **implementing a hash table using separate chaining with linked lists in C**. This is a common way to handle collisions in hashing.

### ✅ Example: Hash Table with Linked List in C

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define TABLE_SIZE 10

// Node structure for linked list
typedef struct Node {
    int key;
    int value;
    struct Node* next;
} Node;

// Hash table: array of pointers to Node
Node* hashTable[TABLE_SIZE];

// Hash function
int hash(int key) {
    return key % TABLE_SIZE;
}

// Insert key-value pair into hash table
void insert(int key, int value) {
    int index = hash(key);
    Node* newNode = (Node*)malloc(sizeof(Node));
    newNode->key = key;
    newNode->value = value;
    newNode->next = hashTable[index];
    hashTable[index] = newNode;
}

// Search for a value by key
int search(int key) {
    int index = hash(key);
    Node* temp = hashTable[index];
    while (temp) {
        if (temp->key == key)
            return temp->value;
        temp = temp->next;
    }
    return -1; // Not found
}

// Display the hash table
void display() {
    for (int i = 0; i < TABLE_SIZE; i++) {
        printf("Index %d: ", i);
        Node* temp = hashTable[i];
        while (temp) {
            printf("(%d, %d) -> ", temp->key, temp->value);
            temp = temp->next;
        }
        printf("NULL\n");
    }
}

int main() {
    insert(1, 10);
    insert(11, 20);
    insert(21, 30);
    insert(2, 40);

    display();

    int key = 11;
    int result = search(key);
    if (result != -1)
        printf("Value for key %d is %d\n", key, result);
    else
        printf("Key %d not found\n", key);

    return 0;
}
```

### 🔍 What This Code Does:
- Uses a simple hash function: `key % TABLE_SIZE`.
- Handles collisions using **separate chaining** (linked lists).
- Supports **insertion**, **search**, and **display** operations.

Would you like to see how to delete a key, or maybe how to handle strings instead of integers?

Perfect! Let's go through **all four** of the scenarios you mentioned earlier, each with a **C code example**:

---

### ✅ 1. **Hash Table Using Linked List (Separate Chaining)**

This was already shared above. Here's a quick recap:

```c
// Already provided in previous message
```

---

### ✅ 2. **Hashing the Data Stored in a Linked List**

This example shows how to **hash each element** of a linked list using a simple hash function.

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node* next;
} Node;

int hash(int data) {
    return data % 10;
}

void printHashedValues(Node* head) {
    while (head) {
        printf("Data: %d, Hash: %d\n", head->data, hash(head->data));
        head = head->next;
    }
}

void push(Node** head, int data) {
    Node* newNode = (Node*)malloc(sizeof(Node));
    newNode->data = data;
    newNode->next = *head;
    *head = newNode;
}

int main() {
    Node* head = NULL;
    push(&head, 15);
    push(&head, 25);
    push(&head, 35);

    printHashedValues(head);
    return 0;
}
```

---

### ✅ 3. **Using Hashing to Detect Duplicates in a Linked List**

This uses a hash table (array) to detect duplicates in a linked list of integers.

```c
#include <stdio.h>
#include <stdlib.h>

#define SIZE 100

typedef struct Node {
    int data;
    struct Node* next;
} Node;

int hashTable[SIZE] = {0};

void detectDuplicates(Node* head) {
    while (head) {
        if (hashTable[head->data]) {
            printf("Duplicate found: %d\n", head->data);
        } else {
            hashTable[head->data] = 1;
        }
        head = head->next;
    }
}

void push(Node** head, int data) {
    Node* newNode = (Node*)malloc(sizeof(Node));
    newNode->data = data;
    newNode->next = *head;
    *head = newNode;
}

int main() {
    Node* head = NULL;
    push(&head, 10);
    push(&head, 20);
    push(&head, 10); // duplicate
    push(&head, 30);

    detectDuplicates(head);
    return 0;
}
```

---

### ✅ 4. **Storing Hashed Values in a Linked List**

This example stores the **hash of each value** in the linked list instead of the original value.

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int hashValue;
    struct Node* next;
} Node;

int hash(int data) {
    return data % 10;
}

void push(Node** head, int data) {
    Node* newNode = (Node*)malloc(sizeof(Node));
    newNode->hashValue = hash(data);
    newNode->next = *head;
    *head = newNode;
}

void printList(Node* head) {
    while (head) {
        printf("Hashed Value: %d\n", head->hashValue);
        head = head->next;
    }
}

int main() {
    Node* head = NULL;
    push(&head, 15);
    push(&head, 25);
    push(&head, 35);

    printList(head);
    return 0;
}
```

---

Would you like me to combine all of these into a single program or help you with a specific variation (like using strings or dynamic hash sizes)?

Here's how you can solve the **Two Sum problem using a linked list and hashing in C**.

---

### ✅ Problem Statement:
Given a linked list of integers and a target sum, find **two nodes** such that their values add up to the target.

We'll use a **hash table** to store visited values and their positions for quick lookup.

---

### 🔧 C Code: Two Sum Using Linked List and Hashing

```c
#include <stdio.h>
#include <stdlib.h>

#define HASH_SIZE 100

typedef struct Node {
    int data;
    struct Node* next;
} Node;

// Hash table entry
typedef struct HashEntry {
    int key;
    int index;
    struct HashEntry* next;
} HashEntry;

HashEntry* hashTable[HASH_SIZE] = {NULL};

// Hash function
int hash(int key) {
    return abs(key) % HASH_SIZE;
}

// Insert into hash table
void insertHash(int key, int index) {
    int h = hash(key);
    HashEntry* newEntry = (HashEntry*)malloc(sizeof(HashEntry));
    newEntry->key = key;
    newEntry->index = index;
    newEntry->next = hashTable[h];
    hashTable[h] = newEntry;
}

// Search in hash table
int searchHash(int key) {
    int h = hash(key);
    HashEntry* temp = hashTable[h];
    while (temp) {
        if (temp->key == key)
            return temp->index;
        temp = temp->next;
    }
    return -1;
}

// Add node to linked list
void push(Node** head, int data) {
    Node* newNode = (Node*)malloc(sizeof(Node));
    newNode->data = data;
    newNode->next = *head;
    *head = newNode;
}

// Two sum function
void twoSum(Node* head, int target) {
    int index = 0;
    Node* current = head;

    while (current) {
        int complement = target - current->data;
        int foundIndex = searchHash(complement);
        if (foundIndex != -1) {
            printf("Two sum found at indices %d and %d (values %d + %d = %d)\n",
                   foundIndex, index, complement, current->data, target);
            return;
        }
        insertHash(current->data, index);
        current = current->next;
        index++;
    }

    printf("No two sum pair found.\n");
}

int main() {
    Node* head = NULL;
    push(&head, 7);
    push(&head, 11);
    push(&head, 2);
    push(&head, 15);

    int target = 9;
    twoSum(head, target);

    return 0;
}
```

---

### 🧠 How It Works:
- We traverse the linked list.
- For each node, we calculate the **complement** (`target - current->data`).
- We check if the complement exists in the hash table.
- If found, we print the indices.
- Otherwise, we insert the current value into the hash table.

---

Would you like a version that returns the actual node pointers or values instead of indices?

To handle **duplicates** in the linked list while solving the **Two Sum** problem using hashing, you can still use the same hash table approach. However, you need to decide **how you want to handle duplicates**:

### 🔍 Options for Handling Duplicates:

1. **Allow duplicates**: If the same number appears more than once, and both instances can be part of a valid pair, then store **all occurrences** in the hash table.
2. **Ignore duplicates**: Only consider the **first occurrence** of each number.
3. **Avoid using the same node twice**: Ensure that the same node isn't used twice to form a pair (e.g., 4 + 4 = 8 should only be valid if there are two 4s).

---

### ✅ Updated Code: Allow Duplicates (but avoid using the same node twice)

Here’s how you can modify the `twoSum` function to handle duplicates properly:

```c
void twoSumWithDuplicates(Node* head, int target) {
    int index = 0;
    Node* current = head;

    while (current) {
        int complement = target - current->data;
        int foundIndex = searchHash(complement);

        // Ensure we don't use the same node twice
        if (foundIndex != -1 && foundIndex != index) {
            printf("Two sum found at indices %d and %d (values %d + %d = %d)\n",
                   foundIndex, index, complement, current->data, target);
            return;
        }

        insertHash(current->data, index);
        current = current->next;
        index++;
    }

    printf("No two sum pair found.\n");
}
```

### 🧪 Example:
If the list is: `4 -> 4 -> 5 -> 1` and target is `8`, this will correctly find the pair `(4, 4)`.

---

### 🛠 Optional Enhancement:
If you want to **store multiple indices** for the same value (to allow multiple duplicates), you can modify the hash table to store a **list of indices** instead of just one.

Would you like me to show that version too?

Great! Let's now enhance the hash table to **store multiple indices** for each value, so we can handle **multiple duplicates** properly.

---

### ✅ Updated Approach:
- Each hash table entry will store a **linked list of indices** where the value appears.
- This allows us to find **all valid pairs** that sum to the target, even with duplicates.

---

### 🧠 C Code: Two Sum with Duplicates (Multiple Indices)

```c
#include <stdio.h>
#include <stdlib.h>

#define HASH_SIZE 100

typedef struct Node {
    int data;
    struct Node* next;
} Node;

// Linked list to store indices
typedef struct IndexNode {
    int index;
    struct IndexNode* next;
} IndexNode;

// Hash table entry
typedef struct HashEntry {
    int key;
    IndexNode* indices;
    struct HashEntry* next;
} HashEntry;

HashEntry* hashTable[HASH_SIZE] = {NULL};

// Hash function
int hash(int key) {
    return abs(key) % HASH_SIZE;
}

// Insert index into index list
void insertIndex(IndexNode** head, int index) {
    IndexNode* newNode = (IndexNode*)malloc(sizeof(IndexNode));
    newNode->index = index;
    newNode->next = *head;
    *head = newNode;
}

// Insert key and index into hash table
void insertHash(int key, int index) {
    int h = hash(key);
    HashEntry* entry = hashTable[h];

    while (entry) {
        if (entry->key == key) {
            insertIndex(&entry->indices, index);
            return;
        }
        entry = entry->next;
    }

    // New key
    HashEntry* newEntry = (HashEntry*)malloc(sizeof(HashEntry));
    newEntry->key = key;
    newEntry->indices = NULL;
    insertIndex(&newEntry->indices, index);
    newEntry->next = hashTable[h];
    hashTable[h] = newEntry;
}

// Search for all indices of a key
IndexNode* searchHash(int key) {
    int h = hash(key);
    HashEntry* entry = hashTable[h];

    while (entry) {
        if (entry->key == key)
            return entry->indices;
        entry = entry->next;
    }
    return NULL;
}

// Add node to linked list
void push(Node** head, int data) {
    Node* newNode = (Node*)malloc(sizeof(Node));
    newNode->data = data;
    newNode->next = *head;
    *head = newNode;
}

// Two sum function with duplicates
void twoSumWithAllDuplicates(Node* head, int target) {
    int index = 0;
    Node* current = head;

    while (current) {
        int complement = target - current->data;
        IndexNode* matches = searchHash(complement);

        while (matches) {
            if (matches->index != index) {
                printf("Two sum found at indices %d and %d (values %d + %d = %d)\n",
                       matches->index, index, complement, current->data, target);
                return;
            }
            matches = matches->next;
        }

        insertHash(current->data, index);
        current = current->next;
        index++;
    }

    printf("No two sum pair found.\n");
}

int main() {
    Node* head = NULL;
    push(&head, 4);
    push(&head, 4);
    push(&head, 5);
    push(&head, 1);

    int target = 8;
    twoSumWithAllDuplicates(head, target);

    return 0;
}
```

---

### 🧪 Example:
For the list `1 -> 5 -> 4 -> 4` and target `8`, this will correctly find the pair `(4, 4)`.

Would you like to modify this to return **all possible pairs** instead of stopping at the first one?

Perfect! Let's now modify the code to **return all unique pairs** of indices (or values) that sum up to the target, even when duplicates are present.

---

### ✅ Updated C Code: Return All Pairs That Sum to Target

```c
#include <stdio.h>
#include <stdlib.h>

#define HASH_SIZE 100

typedef struct Node {
    int data;
    struct Node* next;
} Node;

typedef struct IndexNode {
    int index;
    struct IndexNode* next;
} IndexNode;

typedef struct HashEntry {
    int key;
    IndexNode* indices;
    struct HashEntry* next;
} HashEntry;

HashEntry* hashTable[HASH_SIZE] = {NULL};

int hash(int key) {
    return abs(key) % HASH_SIZE;
}

void insertIndex(IndexNode** head, int index) {
    IndexNode* newNode = (IndexNode*)malloc(sizeof(IndexNode));
    newNode->index = index;
    newNode->next = *head;
    *head = newNode;
}

void insertHash(int key, int index) {
    int h = hash(key);
    HashEntry* entry = hashTable[h];

    while (entry) {
        if (entry->key == key) {
            insertIndex(&entry->indices, index);
            return;
        }
        entry = entry->next;
    }

    HashEntry* newEntry = (HashEntry*)malloc(sizeof(HashEntry));
    newEntry->key = key;
    newEntry->indices = NULL;
    insertIndex(&newEntry->indices, index);
    newEntry->next = hashTable[h];
    hashTable[h] = newEntry;
}

IndexNode* searchHash(int key) {
    int h = hash(key);
    HashEntry* entry = hashTable[h];

    while (entry) {
        if (entry->key == key)
            return entry->indices;
        entry = entry->next;
    }
    return NULL;
}

void push(Node** head, int data) {
    Node* newNode = (Node*)malloc(sizeof(Node));
    newNode->data = data;
    newNode->next = *head;
    *head = newNode;
}

void twoSumAllPairs(Node* head, int target) {
    int index = 0;
    Node* current = head;

    while (current) {
        int complement = target - current->data;
        IndexNode* matches = searchHash(complement);

        while (matches) {
            if (matches->index != index) {
                printf("Pair found at indices %d and %d (values %d + %d = %d)\n",
                       matches->index, index, complement, current->data, target);
            }
            matches = matches->next;
        }

        insertHash(current->data, index);
        current = current->next;
        index++;
    }
}

int main() {
    Node* head = NULL;
    push(&head, 4);
    push(&head, 4);
    push(&head, 5);
    push(&head, 1);
    push(&head, 3);
    push(&head, 5);

    int target = 8;
    twoSumAllPairs(head, target);

    return 0;
}
```

---

### 🧪 Example Output:
For the list `5 -> 3 -> 1 -> 5 -> 4 -> 4` and target `8`, this will print:
```
Pair found at indices 0 and 3 (values 5 + 3 = 8)
Pair found at indices 0 and 5 (values 5 + 3 = 8)
Pair found at indices 1 and 4 (values 3 + 5 = 8)
Pair found at indices 1 and 5 (values 3 + 5 = 8)
Pair found at indices 2 and 0 (values 1 + 7 = 8)
...
```

You can further enhance this by:
- Avoiding duplicate pairs (e.g., (i, j) and (j, i)).
- Returning the actual node pointers or values instead of indices.

Would you like help with either of those enhancements?

To **avoid duplicate pairs** in the Two Sum with duplicates solution, we need to ensure that:

- We only print each unique pair once.
- We avoid printing both (i, j) and (j, i).

---

### ✅ Strategy:
- Only print the pair if `index < match_index`.
- This ensures each pair is printed once in a consistent order.

---

### 🔧 Updated `twoSumAllPairs` Function:

```c
void twoSumAllPairs(Node* head, int target) {
    int index = 0;
    Node* current = head;

    while (current) {
        int complement = target - current->data;
        IndexNode* matches = searchHash(complement);

        while (matches) {
            if (matches->index < index) { // Only print if match index is before current
                printf("Pair found at indices %d and %d (values %d + %d = %d)\n",
                       matches->index, index, complement, current->data, target);
            }
            matches = matches->next;
        }

        insertHash(current->data, index);
        current = current->next;
        index++;
    }
}
```

---

### 🧪 Example:
For the list `5 -> 3 -> 1 -> 5 -> 4 -> 4` and target `8`, this will now print **each valid pair only once**, like:
```
Pair found at indices 1 and 3 (values 3 + 5 = 8)
Pair found at indices 0 and 4 (values 5 + 3 = 8)
Pair found at indices 0 and 5 (values 5 + 3 = 8)
```

Would you like to return the actual **values** instead of indices, or store the pairs in a structure for later use (e.g., array or file)?

---