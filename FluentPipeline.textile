!https://github.com/tinkerpop/pipes/raw/master/doc/images/duck-plumber.jpg!

The @FluentPipeline@ class extends @Pipeline@. It is an extremely useful utility for constructing pipelines in a "fluent":http://en.wikipedia.org/wiki/Fluent_interface style. @FluentPipeline@ provides most of the functionality that is provided by "Gremlin":http://gremlin.tinkerpop.com, but in a pure Java syntax.

h2. @FluentPipeline@ Methods

For every pipe distributed with Pipes, there is a respective @FluentPipeline@ method. Moreover, in many cases, there are multiple @FluentPipeline@ methods. In general, these methods have the following signature:

```java
public FluentPipeline pipeName(Object pipeConstructionArgument)
```

The method @pipeName()@ (only in this example) will update the current state of the @this@ @FluentPipeline@ by appending a new pipe (as reference by @pipeName()@) to @this@ @FluentPipeline@ and then return the @FluentPipeline@. Given that each method of @FluentPipeline@ returns a @FluentPipeline@, it is possible to chain method calls together and thus, construct a pipeline.

h2. @FluentPipeline@ Construction

The example below demonstrates how to use @FluentPipeline@'s chaining/combinator approach.

```java
g = ... // a reference to a Blueprints graph
FluentPipeline pipe = new FluentPipeline();
pipe.start(g.getVertex(1)).out('knows').property('name');
```

At the end of line 3, @pipe@ is @FluentPipeline@ that will determine the name of the vertice's that vertex 1 know. Beyond, being able to construct pipelines, there are various utility methods that accomodate the fluent style. For example, give the @pipe@ constructed in the previous example:

```java
pipe.next() // the next String name in the pipe
pipe.next(5) // the next 5 String names in the pipe
pipe.iterate() // while(true) { pipe.next() } (useful when only side-effects are desired)
pipe.toList() // fill a list of all the elements in the pipe
pipe.count() // the number of objects in the pipe
...
```

h2. Using @PipeClosures@ with @FluentPipeline@

Many of the pipes in Pipes make use of @PipeClosure@. Unfortunately, the way in which "anonymous functions":http://en.wikipedia.org/wiki/Anonymous_function are expressed in Java is through "inner-classes":http://en.wikipedia.org/wiki/Inner_class which can be quite verbose. An example below is presented that uses the @FilterClosurePipe@ to find all the vertices that vertex 1 knows whose name starts with 'j'.

```java
pipeline.start(g.getVertex(1)).out("knows").property("name").filter(new AbstractPipeClosure<Boolean, Pipe>() {
  public Boolean compute(Object... objects) {
    return ((String) objects[0]).startsWith("j");
  }
});
```

In short, an @AbstractPipeClosure@ is constructed on the fly with the abstract @compute()@ method defined inline. Of course, the last statement simply returns the @FluentPipeline@ and thus, more pipes can be appended as demonstrated below which determines what was created by vertex 1's friends whose names start with 'j'.

```java
pipeline.start(g.getVertex(1)).out("knows").property("name").filter(new AbstractPipeClosure<Boolean, Pipe>() {
  public Boolean compute(Object... objects) {
    return ((String) objects[0]).startsWith("j");
  }
}).back(2).outE('created');
```

h2. Conclusion

@FluentPipeline@ makes it easy to construct complicated pipelines using the fluent pattern. Pipes-based languages like "Gremlin":http://gremlin.tinkerpop.com make heavy use of this class. For developers wanting a pure Java environment for constructing and evaluating pipeline expressions, @FluentPipeline@ is a great utility. However, given the verbosity of the in-line @PipeClosure@ construction, making use of a JVM language that has anonymous/lambda functions or closures makes good sense.
