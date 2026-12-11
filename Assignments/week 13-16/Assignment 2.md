# Assignment 2/2
```java
import java.util.concurrent.*;
import java.util.*;

public class Main {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(3);

        // Part A
        List<Callable<Integer>> tasks = List.of(
                () -> { Thread.sleep(3000); return 10; },
                () -> { Thread.sleep(1000); return 20; },
                () -> { Thread.sleep(2000); return 30; }
        );

        // Part B & E
        System.out.println("--- Part B & E: invokeAny ---");
        long startAny = System.currentTimeMillis();
        int fastestResult = executor.invokeAny(tasks);
        long endAny = System.currentTimeMillis();
        System.out.println("Fastest Result: " + fastestResult);
        System.out.println("Time (invokeAny): " + (endAny - startAny) + " ms\n");

        // Part C & E
        System.out.println("--- Part C & E: invokeAll ---");
        long startAll = System.currentTimeMillis();
        List<Future<Integer>> results = executor.invokeAll(tasks);

        int sum = 0;
        for (Future<Integer> f : results) {
            sum += f.get();
        }
        long endAll = System.currentTimeMillis();
        System.out.println("Sum of all results: " + sum);
        System.out.println("Time (invokeAll): " + (endAll - startAll) + " ms\n");

        // Part D
        System.out.println("--- Part D: CompletionService ---");
        CompletionService<Integer> service = new ExecutorCompletionService<>(executor);

        for (Callable<Integer> task : tasks) {
            service.submit(task);
        }

        System.out.println("Results in completion order:");
        for (int i = 0; i < tasks.size(); i++) {
            Future<Integer> result = service.take();
            System.out.println(result.get());
        }
        System.out.println();

        // Part F
        System.out.println("--- Part F: Real-World Simulation ---");
        List<Callable<String>> dataSources = List.of(
                () -> { Thread.sleep(3000); return "Database query result (3s)"; },
                () -> { Thread.sleep(1000); return "Cache lookup result (1s)"; },
                () -> { Thread.sleep(2000); return "API call result (2s)"; }
        );

        long simStartFast = System.currentTimeMillis();
        String firstSource = executor.invokeAny(dataSources);
        long simEndFast = System.currentTimeMillis();
        System.out.println("First available response: " + firstSource);
        System.out.println("Response time: " + (simEndFast - simStartFast) + " ms\n");

        long simStartAll = System.currentTimeMillis();
        List<Future<String>> allSources = executor.invokeAll(dataSources);
        System.out.println("All aggregated responses:");
        for (Future<String> source : allSources) {
            System.out.println("- " + source.get());
        }
        long simEndAll = System.currentTimeMillis();
        System.out.println("Total aggregation time: " + (simEndAll - simStartAll) + " ms");
        executor.shutdown();
    }
}
```
