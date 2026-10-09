# REmatch-Java Tutorial

This tutorial explains how to use REmatch in Java.

## Maven Integration

Requirements:

- Java 17 or newer
- Maven 3

The recommended way to use this project is through Maven. REmatch has native dependencies that are resolved automatically based on the build platform.

To use the library, add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>cl.rematch</groupId>
    <artifactId>rematch-platform</artifactId>
    <version>0.1.3</version>
    <type>pom</type>
</dependency>
```

Gradle is not currently supported as a first-class installation method. Maven is the recommended approach to resolve the native dependencies.

## Usage

### Query

The `Query` class compiles a REQL query.

We can use the `findIter` method to iterate over matches:

```java
import cl.rematch.Match;
import cl.rematch.Query;

public class App {
    public void main() {
        String document = "cperez@gmail.com\npvergara@ing.uc.cl\njuansoto@uc.cl";
        String pattern = "@!domain{(\\w+\\.)+\\w+}(\\n|$)";

        Query query = new Query(pattern);

        for (Match match : query.findIter(document)) {
            System.out.println(match);
        }
    }
}
```

The `findOne` method returns the first match found or `null` otherwise:

```java
import cl.rematch.Match;
import cl.rematch.Query;

public class App {
    public void main() {
        String document = "cperez@gmail.com\npvergara@ing.uc.cl\njuansoto@uc.cl";
        String pattern = "@!domain{(\\w+\\.)+\\w+}(\\n|$)";

        Query query = new Query(pattern);

        Match match = query.findOne(document);

        if (match != null) {
            System.out.println(match);
        }
    }
}
```

The `check` method returns `true` if a match is found and `false` otherwise:

```java
import cl.rematch.Match;
import cl.rematch.Query;

public class App {
    public void main() {
        String document = "cperez@gmail.com\npvergara@ing.uc.cl\njuansoto@uc.cl";
        String pattern = "@!domain{(\\w+\\.)+\\w+}(\\n|$)";

        Query query = new Query(pattern);

        boolean hasMatch = query.check(document);

        if (hasMatch) {
            System.out.println("Match found");
        } else {
            System.out.println("No match found");
        }
    }
}
```

The `findAll` method returns a list containing all the matches:

```java
List<Match> matches = query.findAll(document);
```

The `findMany` method works similarly but accepts a `limit` parameter to restrict the number of matches returned:

```java
List<Match> matches = query.findMany(document, 10);
```

The `variables` method returns a list of the variables defined in the query:

```java
List<String> variables = query.variables();
```

### Match

The `Match` object represents a result of a query. It has these methods:

- `span(String variable)`: Returns the `Span` object associated to the specified variable.
- `start(String variable)`: Returns the start index of the span.
- `end(String variable)`: Returns the end index of the span.
- `group(String variable)`: Returns the string captured by the specified variable.
- `groupdict()`: Returns a map containing the variables and their spans.
- `variables()`: Returns a list containing the variables present in the query.
- `empty():` Returns true if the match is empty, meaning it does not have any variables. Returns false otherwise.

### Parameters

These parameters can be passed to the query constructor.

- `flags`: Currently we have the flag `lineByLine`. When this flag is true, the matches are found in a line.
- `maxMempoolDuplications`: Limits the number of duplications of the memory pool used to store the nodes in the evaluation module. If a query requires a large amount of memory during evaluation (for example, when there many overlapping matches) you may need to increase this parameter.
- `maxDeterministicStates`: Limits the number of deterministic states used in the evaluation algorithm. If the determinization of the automaton produces too many states, you may need to increase this parameter.
- `bufferSize`: The size of the buffer used when reading files in [streaming mode](#streaming).

You can pass these values or use the default ones like this:

```java
import cl.rematch.Constants;
import cl.rematch.Flags;
import cl.rematch.Query;

var query = new Query(
    pattern,
    Flags.lineByLine(),
    Constants.MAX_MEMPOOL_DUPLICATIONS,
    Constants.MAX_DETERMINISTIC_STATES,
    Constants.BUFFER_SIZE
);
```

### Exceptions

REmatch may throw `REmatchException` when an error occurs during query compilation or evaluation. For example:

```java
try {
    var query = new Query(pattern);
    var match = query.findOne(document);

    if (match != null) {
        System.out.println(match.group("domain"));
    }
} catch (REmatchException e) {
    System.err.println(e.getMessage());
}
```

This exception is thrown in these cases:

- **Syntax error**: The REQL query contains invalid syntax.
- **Memory error**: The evaluation uses too much memory. The number of memory pool duplications exceeds the `maxMempoolDuplications` parameter.
- **Complexity error**: The query is too complex. The number of deterministic states exceeds the `maxDeterministicStates` parameter.
- **Stream memory error**: A match (or a group of overlapping matches) does not fit in the stream buffer.
- **Variable not found**: A match attempts to access a variable that is not in the query. For example, `match.span("noExists")`.

## MultiMatch

The `MultiQuery` object is used to compile a multi REQL query. The `MultiMatch` object allows a variable to map to multiple spans rather than a single span.

For example, here we call `findOne` to get the first match and then iterate over the spans associated to the variable `subdomains`:

```java
import cl.rematch.MultiMatch;
import cl.rematch.MultiQuery;
import cl.rematch.Span;

public class App {
    public void main() {
        String document = "cperez@gmail.com\npvergara@ing.uc.cl\njuansoto@uc.cl";
        String pattern = "@(!domain{\\w+}\\.)?!subdomains{\\w+}\\.!subdomains{\\w+}(\\n|$)";

        MultiQuery query = new MultiQuery(pattern);

        MultiMatch multiMatch = query.findOne(document);

        if (multiMatch != null) {
            for (Span span : multiMatch.spans("subdomains")) {
                System.out.println(span);
            }
        }
    }
}
```

The `MultiMatch` has these methods:

- `spans(String variable)`: Returns the spans associated with a variable.
- `variables()`: Returns a list containing the variables present in the multi query.
- `groups()`: Returns a list containing the strings captured by the match.

## Streaming

REmatch supports streaming. This allows you to find matches in a file without loading the entire file in memory.

To use streaming, you can pass the document as a `Reader` instead of a `String`. For example, if the document is stored in `data/my_document.txt`, you can find matches like this:

```java
import java.nio.file.Path;

import cl.rematch.Match;
import cl.rematch.Query;
import cl.rematch.Reader;

public class App {
    public void main() {
        Reader reader = new Reader(Path("data/my_document.txt"));
        String pattern = "@!domain{(\\w+\\.)+\\w+}(\\n|$)";

        Query query = new Query(pattern);

        for (Match match : query.findIter(reader)) {
            System.out.println(match);
        }
    }
}
```
