# Assignment 1/2
## Task 1
```java
class Counter {
    int value = 0;
}

public class Main {
    public static void main(String[] args) throws Exception {

        Counter counter = new Counter();

        // Runnable task
        Runnable task = () -> {
            for (int i = 0; i < 1000; i++) {
                counter.value++;   // critical section
            }
        };

        Thread t1 = new Thread(task);
        Thread t2 = new Thread(task);

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println("Final Counter: " + counter.value);
    }
}
```
Outputs,
1. 2000
2. 2000
3. 2000
4. 2000
5. 2000

## Task 2
```java
class Counter {
    int value = 0;

    synchronized void increment() {
        value++;
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        Counter counter = new Counter();

        Runnable task = () -> {
            for (int i = 0; i < 1000; i++) {
                counter.increment();
            }
        };

        Thread t1 = new Thread(task);
        Thread t2 = new Thread(task);

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println("Final Counter: " + counter.value);
    }
}
```
# Task 3
```java
class Counter {
    int value = 0;

    synchronized void increment() {
        value++;
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        Counter counter = new Counter();

        Runnable task = () -> {
            for (int i = 0; i < 1000; i++) {
                counter.increment();
            }
        };

        Thread[] threads = new Thread[5];
        for (int i = 0; i < threads.length; i++) {
            threads[i] = new Thread(task);
            threads[i].start();
        }

        for (Thread t : threads) {
            t.join();
        }

        System.out.println("Final Counter: " + counter.value);
    }
}
```
# Task 4
```java
public class Main {
    public static void main(String[] args) throws Exception {
        Runnable task = () -> {
            for (int i = 1; i <= 5; i++) {
                System.out.println(Thread.currentThread().getName() + " : " + i);
                try {
                    Thread.sleep(500);
                } catch (InterruptedException e) {}
            }
        };

        Thread t1 = new Thread(task);
        Thread t2 = new Thread(task);

        t1.start();
        t2.start();

        t1.join();
        t2.join();
    }
}
```
