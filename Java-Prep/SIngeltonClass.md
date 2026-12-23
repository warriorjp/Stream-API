**Singleton Design Pattern: Breaking It and Protecting It**

**What is Singleton**

Singleton ensures a class has only one instance in the entire JVM and provides a single global point of access to it. Common real world use cases are logger classes, configuration managers, thread pools, cache objects, and driver/connection managers.

Types of Singleton implementations
There are several ways to implement Singleton in Java.

A. Lazy Initialization Singleton

In this approach, the object is created only when it is needed for the first time.

 ``` 
 public class Singleton {

    private static Singleton instance;

    private Singleton() {}

    public static Singleton getInstance() {

        if (instance == null) {
            instance = new Singleton();
        }

        return instance;
    }
}
```


Advantages:
- Object is created only when required.
- Simple implementation.
Disadvantage:

- Not thread-safe.

If two threads enter getInstance() simultaneously, both might see instance == null and create separate objects.
Not thread-safe

B. Eager Initialization Singleton

Here, the object is created when the class is initialized.

``` 
public class Singleton {

    private static final Singleton instance =
            new Singleton();

    private Singleton() {}

    public static Singleton getInstance() {
        return instance;
    }
}
```


Advantages:
- Thread-safe through Java class initialization.
- Simple implementation.
- No explicit synchronization required.
Disadvantage:

- Object is created even if nobody uses it.
Thread-safe

C. Synchronized Method Singleton

To solve the thread-safety issue in lazy initialization, we can use synchronized.
```
public class Singleton {

    private static Singleton instance;

    private Singleton() {}

    public static synchronized Singleton getInstance() {

        if (instance == null) {
            instance = new Singleton();
        }

        return instance;
    }
}
```


How does synchronized work?
Only one thread at a time can execute the synchronized method for the class-level lock.

So, if two threads call getInstance():
1. Thread 1 acquires the lock.
2. Thread 1 checks and creates the object.
3. Thread 1 releases the lock.
4. Thread 2 acquires the lock and sees the existing object.
5. Thread 2 returns the same object.
   
Disadvantage: Every call requires acquiring the lock, even after the object is created.
Thread-safe

D. Double-Checked Locking Singleton

This approach improves performance by avoiding synchronization after the instance has been created.
```
public class Singleton {

    private static volatile Singleton instance;

    private Singleton() {}

    public static Singleton getInstance() {

        if (instance == null) {

            synchronized (Singleton.class) {

                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }

        return instance;
    }
}
```


Why two null checks?
First check:
if (instance == null)


Checks whether the object already exists. If it exists, there is no need to acquire the lock.

Second check:
if (instance == null)


After acquiring the lock, checks again because another thread might have created the object while the current thread was waiting.

Why volatile?

private static volatile Singleton instance;


volatile provides:
1. Visibility of the instance reference across threads.
2. Memory-ordering guarantees that prevent unsafe publication of an incompletely initialized object.
Without volatile, another thread could potentially observe a non-null reference before object initialization is safely visible.

Important: volatile alone does not prevent two threads from creating objects. Synchronization handles mutual exclusion.
Thread-safe

**Basic Version**

```java
public class SingletonDemo {
    public static void main(String[] args) {
        Singleton obj1 = Singleton.getInstance();
        System.out.println("HashCode Value : " + obj1.hashCode());

        Singleton obj2 = Singleton.getInstance();
        System.out.println("HashCode Value : " + obj2.hashCode());
    }
}

class Singleton {
    private static Singleton instance = null;

    private Singleton() {
    }

    public static synchronized Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

Both hash codes print the same value, confirming a single shared instance.

**Ways to Break a Singleton**

There are three common ways to break Singleton, not just two. Your notes covered serialization and cloning, but reflection is an important third one that interviewers frequently ask about.

- **Reflection**: reflection can call the private constructor directly and create a second instance
- **Serialization and deserialization**: deserializing a saved object creates a brand new instance bypassing the constructor entirely
- **Cloning**: if the class implements `Cloneable`, calling `clone()` produces a new object without going through `getInstance()`

**1. Breaking via Reflection**

```java
import java.lang.reflect.Constructor;

public class ReflectionBreakDemo {
    public static void main(String[] args) throws Exception {
        Singleton obj1 = Singleton.getInstance();

        Constructor<Singleton> constructor = Singleton.class.getDeclaredConstructor();
        constructor.setAccessible(true);
        Singleton obj2 = constructor.newInstance();

        System.out.println("obj1 hashCode: " + obj1.hashCode());
        System.out.println("obj2 hashCode: " + obj2.hashCode());
        // Different hash codes, singleton is broken
    }
}
```

**Fix for reflection**: throw an exception from the constructor if an instance already exists.

```java
private Singleton() {
    if (instance != null) {
        throw new IllegalStateException("Instance already created, use getInstance()");
    }
}
```

**2. Breaking via Serialization**

```java
import java.io.*;

class Singleton implements Serializable {
    private static Singleton instance = null;

    private Singleton() {
    }

    public static synchronized Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}

public class SerializationBreakDemo {
    public static void main(String[] args) throws Exception {
        Singleton obj1 = Singleton.getInstance();

        ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("singleton.ser"));
        out.writeObject(obj1);
        out.close();

        ObjectInputStream in = new ObjectInputStream(new FileInputStream("singleton.ser"));
        Singleton obj2 = (Singleton) in.readObject();
        in.close();

        System.out.println("obj1 hashCode: " + obj1.hashCode());
        System.out.println("obj2 hashCode: " + obj2.hashCode());
        // Different hash codes, singleton is broken
    }
}
```

**Fix for serialization**

```java
// Java calls this automatically during deserialization if present;
// whatever it returns replaces the newly created object
protected Object readResolve() {
    return getInstance();
}
```

**3. Breaking via Cloning**

```java
class Singleton implements Cloneable {
    private static Singleton instance = null;

    private Singleton() {
    }

    public static synchronized Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }

    @Override
    public Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}
```

Calling `obj1.clone()` here returns a new object with a different hash code, breaking the singleton.

**Fix for cloning**: override `clone()` and throw an exception instead of calling `super.clone()`.

```java
@Override
protected Object clone() throws CloneNotSupportedException {
    throw new CloneNotSupportedException("Cloning not supported for singleton");
}
```

```java
// Cleanest fix: don't implement Cloneable at all on a Singleton.
// Override only if a parent class already implements Cloneable.
```

**Fully Protected Singleton**

```java
import java.io.Serializable;

public class Singleton implements Serializable, Cloneable {

    private static volatile Singleton instance = null;

    private Singleton() {
        if (instance != null) {
            throw new IllegalStateException("Instance already created, use getInstance()");
        }
    }

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }

    // Protect against serialization
    protected Object readResolve() {
        return getInstance();
    }

    // Protect against cloning
    @Override
    protected Object clone() throws CloneNotSupportedException {
        throw new CloneNotSupportedException("Cloning not supported for singleton");
    }
}
```

```java
// Double-checked locking + volatile: lock only acquired on first creation
```

**Best Practice: Enum Singleton**

Joshua Bloch recommends the Enum approach in Effective Java as the most robust way to implement Singleton, since Java guarantees enum constants are instantiated only once, and the JVM handles serialization and reflection protection automatically without any extra code.

```java
public enum SingletonEnum {
    INSTANCE;

    public void doSomething() {
        System.out.println("Doing work in singleton enum");
    }
}
```

Usage: `SingletonEnum.INSTANCE.doSomething();`

Enum singletons cannot be broken by reflection because the JVM does not allow calling `newInstance()` on an enum constructor, and they cannot be broken by serialization because enum deserialization always resolves to the existing constant by name.

**Interview Questions and Answers**

**Q: What is the Singleton design pattern and where have you used it?**

A: Singleton restricts a class to a single instance and provides a global access point to it. I have used it for shared resources like a Kafka producer factory and a Splunk logging client wrapper, where creating multiple instances would waste connections or cause inconsistent state.

**Q: What are the different ways to implement Singleton in Java?**

A: Eager initialization, lazy initialization with synchronized method, double-checked locking with a volatile field, the Bill Pugh static inner helper class approach, and the Enum approach.

**Q: What is double-checked locking and why is the field marked volatile?**

A: Double-checked locking checks if the instance is null before and after acquiring the lock, so synchronization only happens on the first call. The field must be volatile to prevent instruction reordering during object construction, which could otherwise let another thread see a partially constructed object.

**Q: What are the three ways to break a Singleton, and how do you prevent each one?**

A: Reflection, which is prevented by throwing an exception in the constructor if an instance already exists. Serialization, which is prevented by implementing `readResolve()` to return the existing instance. Cloning, which is prevented by overriding `clone()` to throw `CloneNotSupportedException`.

**Q: Why is the Enum singleton considered the best approach?**

A: It is inherently thread-safe, the JVM guarantees a single instance per enum constant, and it is automatically protected against both reflection and serialization attacks without needing any extra defensive code.

**Q: What is the Bill Pugh Singleton implementation?**

A: It uses a private static inner class to hold the instance. The inner class is not loaded into memory until `getInstance()` is called for the first time, giving lazy initialization without any synchronization overhead.

```java
public class BillPughSingleton {
    private BillPughSingleton() {
    }

    private static class Holder {
        private static final BillPughSingleton INSTANCE = new BillPughSingleton();
    }

    public static BillPughSingleton getInstance() {
        return Holder.INSTANCE;
    }
}
```
