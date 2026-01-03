## Test Case
### Now Supported 
```
(u)-[*2]->(v);(v)-[e]->(w)
(u)-[*3..5]->(v);(v)-[e]->(k)
(u)-[*3..5]-(v);(v)-[]->(k)
```

## Regression Test
### Variable length
```
(u)-[*3..5]->(v)
(u)-[*3..5]-(v)
```

### Named Edge
```
(u)-[e*1]->(v)
(u)-[e*3]->(v)
```

### Unanimous Edge
```
(u)-[*3]->(v)
(u)-[*5]->(v)
(u)-[*10]->(v)
```

### Reversed Edge
```
(u)<-[*5]-(v)
(u)<-[*5]->(v)
```

### Bidirectional Edge
```
(v1)<-[e*1..2]->(v2)
```

### Unsupported Exception
```
(u)-[*0]->(v)
(u)-[*]->(v)
```


sbt:graphframes> testOnly graphframes.pattern.PatternSuite
```
[info] PatternSuite:
[info] - good parses *** FAILED ***
[info]   org.graphframes.InvalidParseException: Failed to parse bad motif string: '(u)-[e*1]->(v)'.  Returned message: ']' expected but '*' found
[info]   at org.graphframes.pattern.Pattern$.parse(patterns.scala:87)
[info]   at org.graphframes.pattern.PatternSuite.$anonfun$new$1(PatternSuite.scala:34)
[info]   at org.scalatest.OutcomeOf.outcomeOf(OutcomeOf.scala:85)
[info]   at org.scalatest.OutcomeOf.outcomeOf$(OutcomeOf.scala:83)
[info]   at org.scalatest.OutcomeOf$.outcomeOf(OutcomeOf.scala:104)
[info]   at org.scalatest.Transformer.apply(Transformer.scala:22)
[info]   at org.scalatest.Transformer.apply(Transformer.scala:20)
[info]   at org.scalatest.funsuite.AnyFunSuiteLike$$anon$1.apply(AnyFunSuiteLike.scala:226)
[info]   at org.graphframes.SparkFunSuite.withFixture(SparkFunSuite.scala:40)
[info]   at org.scalatest.funsuite.AnyFunSuiteLike.invokeWithFixture$1(AnyFunSuiteLike.scala:224)
[info]   ...
[info] - good parses - undirected pattern
[info] - rewrite incomming edges
[info] - rewrite incomming edges and parse *** FAILED ***
[info]   org.graphframes.InvalidParseException: Failed to parse bad motif string: '(v)<-[*5]-(u)'.  Returned message: ']' expected but '*' found
[info]   at org.graphframes.pattern.Pattern$.parse(patterns.scala:87)
[info]   at org.graphframes.pattern.PatternSuite.$anonfun$new$4(PatternSuite.scala:131)
[info]   at scala.runtime.java8.JFunction0$mcZ$sp.apply(JFunction0$mcZ$sp.java:23)
[info]   at org.scalatest.OutcomeOf.outcomeOf(OutcomeOf.scala:85)
[info]   at org.scalatest.OutcomeOf.outcomeOf$(OutcomeOf.scala:83)
[info]   at org.scalatest.OutcomeOf$.outcomeOf(OutcomeOf.scala:104)
[info]   at org.scalatest.Transformer.apply(Transformer.scala:22)
[info]   at org.scalatest.Transformer.apply(Transformer.scala:20)
[info]   at org.scalatest.funsuite.AnyFunSuiteLike$$anon$1.apply(AnyFunSuiteLike.scala:226)
[info]   at org.graphframes.SparkFunSuite.withFixture(SparkFunSuite.scala:40)
[info]   ...
[info] - bad parses
[info] - unsupported parse on the fixed length patterns *** FAILED ***
[info]   Failed to catch parse error with graph frame unreachable Expected exception org.graphframes.GraphFramesUnreachableException to be thrown, but org.graphframes.InvalidParseException was thrown (PatternSuite.scala:222)
[info] - empty pattern should be parsable
[info] - findNamedVerticesOnlyInNegatedTerms: (u)-[]->(v); (v)-[]->(w); !(u)-[]->(w)
[info] - findNamedVerticesOnlyInNegatedTerms: (u)-[]->(v); (v)-[]->(w)
[info] - findNamedVerticesOnlyInNegatedTerms: !(u)-[]->(v)
[info] - findNamedVerticesOnlyInNegatedTerms: (u)-[]->(v); (v)-[]->(w); !(a)-[]->(b); !(v)-[]->(c)
[info] - testFindNamedElementsInOrder: (u)-[]->(v); (v)-[]->(w); !(u)-[]->(w)
[info] - testFindNamedElementsInOrder: (u)-[]->(v); ()-[vw]->()
[info] - testFindNamedElementsInOrder: (u)-[uv]->(v); (v)-[vw]->(w); !(u)-[]->(w); (x)
[info] Run completed in 2 seconds, 411 milliseconds.
[info] Total number of tests run: 14
[info] Suites: completed 1, aborted 0
[info] Tests: succeeded 11, failed 3, canceled 0, ignored 0, pending 0
[info] *** 3 TESTS FAILED ***
```
