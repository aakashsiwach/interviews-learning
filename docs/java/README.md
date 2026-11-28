# Java Interview Questions

## 1. How do you sort an array in Java?

For primitive arrays, use `Arrays.sort()`. For collections, use `Collections.sort()` or `List.sort()`.

```java
int[] numbers = {5, 2, 9, 1};
Arrays.sort(numbers);
System.out.println(Arrays.toString(numbers)); // [1, 2, 5, 9]
```

For custom objects, provide a `Comparator` that defines the required ordering.

## 2. Move all zeros to the left side of an array

Use a write pointer from the right, copying non-zero values backward, then fill the remaining positions with zero.

```java
static void moveZerosLeft(int[] arr) {
    int write = arr.length - 1;

    for (int read = arr.length - 1; read >= 0; read--) {
        if (arr[read] != 0) {
            arr[write--] = arr[read];
        }
    }

    while (write >= 0) {
        arr[write--] = 0;
    }
}
```

Time: O(n). Extra space: O(1). This preserves the relative order of non-zero elements.

## 3. Move all zeros to the right side of an array

Use a write pointer from the left, copy non-zero values forward, then fill the remainder with zero.

```java
static void moveZerosRight(int[] arr) {
    int write = 0;

    for (int value : arr) {
        if (value != 0) {
            arr[write++] = value;
        }
    }

    while (write < arr.length) {
        arr[write++] = 0;
    }
}
```

Time: O(n). Extra space: O(1). This preserves the relative order of non-zero elements.

## 4. Print non-repeating characters in a String

Use a frequency map while preserving insertion order.

```java
static void printNonRepeatingChars(String input) {
    Map<Character, Integer> counts = new LinkedHashMap<>();

    for (char ch : input.toCharArray()) {
        counts.put(ch, counts.getOrDefault(ch, 0) + 1);
    }

    counts.forEach((ch, count) -> {
        if (count == 1) System.out.print(ch + " ");
    });
}
```

## 5. Find the first non-repeating character using Java 8 Streams

```java
static Optional<Character> firstNonRepeating(String input) {
    Map<Character, Long> counts = input.chars()
        .mapToObj(ch -> (char) ch)
        .collect(Collectors.groupingBy(
            Function.identity(),
            LinkedHashMap::new,
            Collectors.counting()
        ));

    return input.chars()
        .mapToObj(ch -> (char) ch)
        .filter(ch -> counts.get(ch) == 1L)
        .findFirst();
}
```

This keeps character encounter order and returns an `Optional`, which is empty when every character repeats.

## 6. Core Java and Java 8 topics to revise

- OOP: encapsulation, inheritance, polymorphism, abstraction.
- Collections: List, Set, Map, HashMap, ConcurrentHashMap.
- Java 8: lambda expressions, functional interfaces, Stream API, Optional, default methods.
- Multithreading: Thread, Runnable, ExecutorService, synchronization, concurrent collections.
- Exception handling: checked vs unchecked exceptions, custom exceptions, try-with-resources.
