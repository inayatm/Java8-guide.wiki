
First of all, streams are **not collections**.

A simple definition is that streams are **wrappers for collections and arrays**. They wrap an existing collection (or another data source) to support operations expressed with lambdas, so** you specify what you want to do, not how to do it.**

### Characteristics of streams

1. Streams work perfectly with lambdas.

1. Streams don't store their elements.

1. Streams are immutable.

1. Streams are not reusable.

1. Streams don't support indexed access to their elements.

1. Streams are easily parallelizable.

1. Stream operations are lazy when possible.

One thing that allows this laziness is the way their operations are designed. Most of them return a new stream, allowing operations to be chained and form a pipeline that enables this kind of optimizations.

**To set up this pipeline you:**

1. Create the stream.

1. Apply zero or more intermediate operations to transform the initial stream into new streams.

1. Apply a terminal operation to generate a result or a side-effect.