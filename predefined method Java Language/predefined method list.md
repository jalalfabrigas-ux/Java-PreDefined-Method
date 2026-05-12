Here are the most common **Java predefined methods / shortcuts** beginners use, especially for **String, Math, Scanner, Arrays, and utility functions**.

---

# 1. STRING METHODS (`String`)

Used for text manipulation.

```java
String name = "Jalal";
```

| Method               | Function                    | Example                          |
| -------------------- | --------------------------- | -------------------------------- |
| `equals()`           | Checks exact text           | `name.equals("Jalal")`           |
| `equalsIgnoreCase()` | Ignores uppercase/lowercase | `name.equalsIgnoreCase("jalal")` |
| `toUpperCase()`      | Converts to uppercase       | `name.toUpperCase()`             |
| `toLowerCase()`      | Converts to lowercase       | `name.toLowerCase()`             |
| `length()`           | Counts characters           | `name.length()`                  |
| `charAt(index)`      | Gets character at position  | `name.charAt(0)`                 |
| `contains()`         | Checks if text exists       | `name.contains("la")`            |
| `startsWith()`       | Checks beginning            | `name.startsWith("Ja")`          |
| `endsWith()`         | Checks ending               | `name.endsWith("al")`            |
| `substring()`        | Cuts part of string         | `name.substring(1,3)`            |
| `replace()`          | Replaces characters/text    | `name.replace("a","o")`          |
| `trim()`             | Removes spaces              | `" hi ".trim()`                  |
| `isEmpty()`          | Checks if empty             | `name.isEmpty()`                 |
| `indexOf()`          | Finds position              | `name.indexOf("a")`              |
| `lastIndexOf()`      | Finds last occurrence       | `name.lastIndexOf("a")`          |
| `concat()`           | Combines strings            | `name.concat(" Fabrigas")`       |
| `repeat()`           | Repeats string              | `"Hi".repeat(3)`                 |
| `split()`            | Splits text                 | `"a,b,c".split(",")`             |

---

# 2. MATH METHODS (`Math`)

Used for calculations.

| Method          | Function       | Example           |
| --------------- | -------------- | ----------------- |
| `Math.max(a,b)` | Bigger number  | `Math.max(5,10)`  |
| `Math.min(a,b)` | Smaller number | `Math.min(5,10)`  |
| `Math.sqrt()`   | Square root    | `Math.sqrt(25)`   |
| `Math.pow(a,b)` | Exponent/power | `Math.pow(2,3)`   |
| `Math.random()` | Random decimal | `Math.random()`   |
| `Math.abs()`    | Absolute value | `Math.abs(-5)`    |
| `Math.round()`  | Rounds number  | `Math.round(4.6)` |
| `Math.ceil()`   | Rounds up      | `Math.ceil(4.1)`  |
| `Math.floor()`  | Rounds down    | `Math.floor(4.9)` |

---

# 3. SCANNER METHODS (`Scanner`)

Used for user input.

```java
Scanner sc = new Scanner(System.in);
```

| Method          | Function          |
| --------------- | ----------------- |
| `next()`        | One word input    |
| `nextLine()`    | Whole sentence    |
| `nextInt()`     | Integer input     |
| `nextDouble()`  | Decimal input     |
| `nextFloat()`   | Float input       |
| `nextBoolean()` | true/false input  |
| `nextLong()`    | Long number input |

Example:

```java
int age = sc.nextInt();
String name = sc.nextLine();
```

---

# 4. ARRAY METHODS (`Arrays`)

Need:

```java
import java.util.Arrays;
```

| Method              | Function        |
| ------------------- | --------------- |
| `Arrays.sort()`     | Sorts array     |
| `Arrays.toString()` | Prints array    |
| `Arrays.equals()`   | Compares arrays |
| `Arrays.fill()`     | Fills array     |

Example:

```java
int[] num = {3,1,2};

Arrays.sort(num);
System.out.println(Arrays.toString(num));
```

---

# 5. CHARACTER METHODS (`Character`)

| Method                    | Function           |
| ------------------------- | ------------------ |
| `Character.isLetter()`    | Checks letter      |
| `Character.isDigit()`     | Checks number      |
| `Character.isUpperCase()` | Checks uppercase   |
| `Character.isLowerCase()` | Checks lowercase   |
| `Character.toUpperCase()` | Converts uppercase |
| `Character.toLowerCase()` | Converts lowercase |

Example:

```java
Character.isDigit('5');
```

---

# 6. RANDOM CLASS

```java
Random rand = new Random();
```

Need:

```java
import java.util.Random;
```

| Method          | Function          |
| --------------- | ----------------- |
| `nextInt()`     | Random integer    |
| `nextDouble()`  | Random decimal    |
| `nextBoolean()` | Random true/false |

Example:

```java
rand.nextInt(100);
```

---

# 7. COMMON SYSTEM METHODS

| Method                 | Function             |
| ---------------------- | -------------------- |
| `System.out.println()` | Prints with new line |
| `System.out.print()`   | Prints same line     |
| `System.out.printf()`  | Formatted output     |

Example:

```java
System.out.printf("Age: %d", age);
```

---

# 8. TYPE CONVERSION METHODS

| Method                 | Function           |
| ---------------------- | ------------------ |
| `Integer.parseInt()`   | String → int       |
| `Double.parseDouble()` | String → double    |
| `String.valueOf()`     | Any value → String |

Example:

```java
int num = Integer.parseInt("123");
```

---

# 9. STRING BUILDER METHODS

```java
StringBuilder sb = new StringBuilder("Hello");
```

| Method      | Function      |
| ----------- | ------------- |
| `append()`  | Adds text     |
| `insert()`  | Inserts text  |
| `delete()`  | Removes text  |
| `reverse()` | Reverses text |

Example:

```java
sb.append(" World");
```

---

# 10. COLLECTION METHODS (`ArrayList`)

```java
ArrayList<String> list = new ArrayList<>();
```

Need:

```java
import java.util.ArrayList;
```

| Method       | Function     |
| ------------ | ------------ |
| `add()`      | Adds item    |
| `remove()`   | Removes item |
| `get()`      | Gets item    |
| `set()`      | Changes item |
| `size()`     | Counts items |
| `contains()` | Checks item  |
| `clear()`    | Removes all  |

---

# MOST IMPORTANT BEGINNER METHODS

These are the ones you will use almost every day:

```java
equals()
equalsIgnoreCase()
toUpperCase()
toLowerCase()
length()
charAt()
contains()
substring()
nextInt()
nextLine()
Math.random()
Math.max()
Arrays.sort()
add()
get()
size()
```

---

# Example Combining Methods

```java
import java.util.*;

public class Main{
    public static void main(String[] args){

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter name: ");
        String name = sc.nextLine();

        System.out.println(name.toUpperCase());
        System.out.println(name.length());

        if(name.equalsIgnoreCase("jalal")){
            System.out.println("Welcome!");
        }
    }
}
```
