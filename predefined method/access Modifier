//ACCESS MODEFIER

1. ACCESS MODIFIER
public
private
protected
default
Java has **4 Access Modifiers**.

# Java Access Modifiers

| Access Modifier          | Same Class | Same Package | Subclass | Other Package          |
| ------------------------ | ---------- | ------------ | -------- | ---------------------- |
| `public`                 | ✅          | ✅            | ✅        | ✅                      |
| `private`                | ✅          | ❌            | ❌        | ❌                      |
| `default` *(no keyword)* | ✅          | ✅            | ❌        | ❌                      |
| `protected`              | ✅          | ✅            | ✅        | ❌ *(unless inherited)* |

---

# 1. `public`

Accessible everywhere.

```java id="h8u1is"
public class Main{
    public int age = 18;
}
```

Can be used in:

* Any class
* Any package
* Any file

---

# 2. `private`

Accessible only inside the same class.

```java id="0a6bpk"
class Student{
    private int age = 18;

    void show(){
        System.out.println(age);
    }
}
```

Cannot be accessed outside the class.

---

# 3. `default`

No keyword written.

```java id="0lq7wn"
class Student{
    int age = 18; // default
}
```

Accessible only inside the same package.

---

# 4. `protected`

Accessible:

* Same class
* Same package
* Subclasses (inheritance)

```java id="9wquza"
class Animal{
    protected String name = "Dog";
}
```

Usually used in inheritance.

---

# Easy Memory Trick

| Modifier    | Meaning               |
| ----------- | --------------------- |
| `public`    | Everyone can access   |
| `private`   | Only this class       |
| `default`   | Package only          |
| `protected` | Package + inheritance |

---

# Example

```java id="l1fsgz"
class Person{

    public String name = "Jalal";
    private int age = 18;
    protected String course = "ICT";
    String city = "Iligan"; // default

    void show(){
        System.out.println(age);
    }
}
```

---

# Order from MOST OPEN → MOST RESTRICTED

```java id="5h2pvr"
public
protected
default
private
```
