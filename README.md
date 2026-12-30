# Dominating sets in directed graphs

How many vertices do you need to reach every other vertex in one step? On a directed graph, the answer depends on which way you follow the edges.

In the [four-vertex example](src/main/resources/graphs/test/a.txt), vertex 0 has an edge to each of the other three vertices. In **source** mode, selecting vertex 0 covers the entire graph. In **sink** mode, each of the three leaves needs to be selected because it has no outgoing edge to another vertex.

## Try both directions

Use a JDK with JShell and Maven. The project targets Java 17. Run the following from the directory where you want to clone the repository.

```sh
git clone https://github.com/joszamama/mds-in-digraphs.git
cd mds-in-digraphs
mvn -q compile
jshell --class-path target/classes <<'JAVA'
import com.upo.Graph;
import com.upo.utils.enums.Compute;
import java.util.Set;
var source = new Graph("test/a.txt", Compute.SOURCE);
var sink = new Graph("test/a.txt", Compute.SINK);
System.out.println(source.isDominatingSet(Set.of(0)));
System.out.println(sink.isDominatingSet(Set.of(0)));
System.out.println(sink.isDominatingSet(Set.of(1, 2, 3)));
/exit
JAVA
```

The checks print `true`, `false` and `true`. Try another matrix from [the test directory](src/main/resources/graphs/test) to see how changing the edges affects the result.

## How the search works

- [Graph](src/main/java/com/upo/Graph.java) stores incoming and outgoing edges and checks whether a candidate covers all vertices.
- [GRASP](src/main/java/com/upo/phases/Grasp.java) builds candidate sets and removes redundant vertices.
- [Fixed-set search](src/main/java/com/upo/phases/FSS.java) retains selected vertices from previous solutions and rebuilds the rest of the set.

The [Gurobi notebooks](gurobi) model the two directions separately. The repository also contains [results for both modes](src/main/resources/results). Some Java entry points refer to random graph files outside this checkout. The example above uses only the included matrix.

[License](LICENSE) · [Issues](https://github.com/joszamama/mds-in-digraphs/issues)
