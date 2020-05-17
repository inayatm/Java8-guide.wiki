
A stream is represented by the **java.util.stream.Stream<T> interface**. This works with objects only.

There are also specializations to work with primitive types, such as **IntStream, LongStream, and DoubleStream**. Also, there are many ways to create a stream. Let's see the three most popular.

The first one is creating a stream from a java.util.Collection implementation using the stream() method:

1. List<String> words = Arrays.asList(new String[]{"hello", "hola", "hallo", "ciao"});

1. Stream<String> stream = words.stream();

The second one is creating a stream from individual values:

1. Stream<String> stream = Stream.of("hello","hola", "hallo", "ciao");

The third one is creating a stream from an array:

1. String[] words = {"hello", "hola", "hallo", "ciao"};

1. Stream<String> stream = Stream.of(words);

Intermediate Operations
You can easily identify intermediate operations; they always return a new stream. This allows the operations to be connected.

1
2
3
Stream<String> s = Stream.of("m", "k", "c", "t")
    .sorted()
    .limit(3)
java
An important feature of intermediate operations is that they don't process the elements until a terminal operation is invoked; in other words, they're lazy.

Intermediate operations are further divided into stateless and stateful operations.

Stateless operations retain no state from previous elements when processing a new element so each can be processed independently of operations on other elements.

Some examples are:

Stream<T> filter(Predicate<? super T> predicate)
Returns a stream of elements that match the given predicate.
<R> Stream<R> flatMap(Function<? super T,? extends Stream<? extends R>> mapper)
Returns a stream with the content produced by applying the provided mapping function to each element. There are versions for int, long and double also.
<R> Stream<R> map(Function<? super T,? extends R> mapper)
Returns a stream consisting of the results of applying the given function to the elements of this stream. There are versions for int, long and double also.
Stream<T> peek(Consumer<? super T> action)
Returns a stream with the elements of this stream, performing the provided action on each element.
Stateful operations, such as distinct and sorted, may incorporate state from previously seen elements when processing new elements.

Some examples are:

Stream<T> distinct(). Returns a stream consisting of the distinct elements.
Stream<T> limit(long maxSize). Returns a stream truncated to be no longer than maxSize in length.
Stream<T> skip(long n). Returns a stream with the remaining elements of this stream after discarding the first n elements.
Stream<T> sorted(). Returns a stream sorted according to the natural order of its elements.
Stream<T> sorted(Comparator<? super T> comparator). Returns a stream with the sorted according to the provided Comparator.
Terminal Operations
You can also easily identify terminal operations because they always return something other than a stream.

After the terminal operation is performed, the stream pipeline is consumed and can't be used anymore. For example:

1
2
3
4
int[] digits = {0, 1, 2, 3, 4 , 5, 6, 7, 8, 9};
IntStream s = IntStream.of(digits);
long n = s.count();
System.out.println(s.findFirst()); // An exception is thrown
java
If you need to traverse the same stream again, you must return to the data source to get a new one. For example:

1
2
3
int[] digits = {0, 1, 2, 3, 4 , 5, 6, 7, 8, 9};
long n = IntStream.of(digits).count();
System.out.println(IntStream.of(digits).findFirst()); // OK
java
The following methods represent terminal operations:

boolean allMatch(Predicate<? super T> predicate)
Returns whether all elements of this stream match the provided predicate.
boolean anyMatch(Predicate<? super T> predicate)
Returns whether any elements of this stream match the provided predicate.
boolean noneMatch(Predicate<? super T> predicate)
Returns whether no elements of this stream match the provided predicate.
Optional<T> findAny()
Returns an Optional describing some element of the stream.
Optional<T> findFirst()
Returns an Optional describing the first element of this stream.
<R,A> R collect(Collector<? super T,A,R> collector)
Performs a mutable reduction operation on the elements of this stream using a Collector.
long count()
Returns the count of elements in this stream.
void forEach(Consumer<? super T> action)
Performs an action for each element of this stream.
void forEachOrdered(Consumer<? super T> action)
Performs an action for each element of this stream, in the encounter order of the stream if the stream has a defined encounter order.
Optional<T> max(Comparator<? super T> comparator)
Returns the maximum element of this stream according to the provided Comparator.
Optional<T> min(Comparator<? super T> comparator)
Returns the maximum element of this stream according to the provided Comparator.
T reduce(T identity, BinaryOperator<T> accumulator)
Performs a reduction on the elements of this stream, using the provided identity value and an associative accumulation function, and returns the reduced value.
Object[] toArray()
Returns an array containing the elements of this stream.
<A> A[] toArray(IntFunction<A[]> generator)
Returns an array containing the elements of this stream, using the provided generator function to allocate the returned array.
Iterator<T> iterator()
Returns an iterator for the elements of the stream.
Spliterator<T> spliterator()
Returns a Spliterator for the elements of the stream.
Operations on Collections
Usually, when you have a list, you'd want to iterate over its elements. A common way is to use a for block.

Either with an index:

1
2
3
4
List<String> words = ...
for(int i = 0; i < words.size(); i++) {
    System.out.println(words.get(i));
}
java
Or with an iterator:

1
2
3
4
List<String> words = ...
for(Iterator<String> it = words.iterator(); it.hasNext();) {
    System.out.println(it.next());
}
java
Or with the so-called for-each loop:

1
2
3
4
List<String> words = ...
for(String w : words) {
    System.out.println(w);
}
java
The Stream interface provides a corresponding forEach method:

1
void forEach(Consumer<? super T> action)
java
Since this method doesn't return a stream, it is a terminal operation.

Using it is not different from using the other methods:

1
2
3
4
5
6
7
8
9
Stream<String> stream = words.stream();
// As an anonymous class
stream.forEach((new Consumer<String>() {
    public void accept(String t) {
        System.out.println(t);
    }
});
// As a lamba expression
stream.forEach(t -> System.out.println(t));
java
Of course, the advantage of using streams is that you can chain operations.

1
2
3
words.sorted()
    .limit(2)
    .forEach(System.out::println);
java
Remember that because this is a terminal operation, you cannot do things like this:

1
2
words.forEach(t -> System.out.println(t.length()));
words.forEach(System.out::println);
java
If you want to do something like that, either create a new stream each time:

1
2
Stream.of(wordList).forEach(t -> System.out.println(t.length()));
Stream.of(wordList).forEach(System.out::println);
java
Or wrap the code inside one lambda:

1
2
3
4
5
Consumer<String> print = t -> {
    System.out.println(t.length());
    System.out.println(t);
};
words.forEach(print);
java
Also, you can't use return, break or continue to terminate an iteration either. break and continue will generate a compilation error since they cannot be used outside of a loop and return doesn't make sense when we see that the foreach method is implemented basically as:

1
2
3
4
for (T t : this) {
   // Inside accept, return has no effect
   action.accept(t);
}
java
Another common requirement is to filter (or remove) elements from a collection that don't match a particular condition.

You normally do this either by copying the matching elements to another collection:

1
2
3
4
5
6
7
List<String> words = ...
List<String> nonEmptyWords = new ArrayList<String>();
for(String w : words) {
    if(w != null && !w.isEmpty()) {
        nonEmptyWords.add(w);
    }
}
java
Or by removing the non-matching elements in the collection itself with an iterator (only if the collection supports removal):

1
2
3
4
5
6
7
8
List<String> words = new ArrayList<String>();
// ... (add some strings)
for (Iterator<String> it = words.iterator(); it.hasNext();) {
    String w = it.next();
    if (w == null || w.isEmpty()) {
        it.remove();
    }
}
java
For these cases, you can use the filter method of the Stream interface:

1
Stream<T> filter(Predicate<? super T> predicate)
java
That returns a new stream consisting of the elements that satisfy the given predicate.

Since this method returns a stream, it represents an intermediate operation, which basically means that you can chain any number of filters or other intermediate operations:

1
2
3
4
5
List<String> words = Arrays.asList("hello", null, "");
words.stream()
    .filter(t -> t != null) // ["hello", ""]
    .filter(t -> !t.isEmpty()) // ["hello"]
    .forEach(System.out::println);
java
Of course, the result of executing this code is:

1
hello
Data Search
Searching is a common operation for when you have a set of data.

The Stream API has two types of operation for searching.

Methods starting with Find:

1
2
Optional<T> findAny()
Optional<T> findFirst()
java
find methods search for an element in a stream. Since there's a possibility that an element can't be found (if the stream is empty, for example), find methods return an Optional.

The other way to search is through methods ending with Match:

1
2
3
boolean allMatch(Predicate<? super T> predicate)
boolean anyMatch(Predicate<? super T> predicate)
boolean noneMatch(Predicate<? super T> predicate)
java
match methods indicate whether a certain element matches the given predicate. They return a boolean.

Since all these methods return a type different than a stream, they are considered terminal operations.

findAny() and findFirst() practically do the same, they return the first element they find in a stream:

1
2
3
4
5
6
7
IntStream stream = IntStream.of(1, 2, 3, 4, 5, 6, 7);
stream.findFirst()
    .ifPresent(System.out::println); // 1

IntStream stream2 = IntStream.of(1, 2, 3, 4, 5, 6, 7);
stream2.findAny()
    .ifPresent(System.out::println); // 1
java
Again, if the stream is empty, these return an empty Optional:

1
2
3
4
Stream<String> stream = Stream.empty();
System.out.println(
    stream.findAny().isPresent()
); // false
java
java.util.Optional<T> is a new class also introduced in Java 8. (If you want to know more about it, check out my tutorial here.)

When to use findAny() and when to use findFirst()?

When working with parallel streams, it's harder to find the first element. In this case, it's better to use findAny() if you don't really mind which element is returned.

On the other hand, we have the *Match methods.

anyMatch() returns true if any of the elements in a stream matches the given predicate:

1
2
3
4
IntStream stream = IntStream.of(1, 2, 3, 4, 5, 6, 7);
System.out.println(
    stream.anyMatch(i -> i%3 == 0)
); // true
java
If the stream is empty or if there's no matching element, this method returns false:

1
2
3
4
5
6
7
8
9
IntStream stream = IntStream.empty();
System.out.println(
    stream.anyMatch(i -> i%3 == 0)
); // false

IntStream stream2 = IntStream.of(1, 2, 3, 4, 5, 6, 7);
System.out.println(
    stream2.anyMatch(i -> i%10 == 0)
); // false
java
allMatch() returns true only if all elements in the stream match the given predicate:

1
2
3
4
5
6
7
8
9
IntStream stream = IntStream.of(1, 2, 3, 4, 5, 6, 7);
System.out.println(
    stream.allMatch(i -> i > 0)
); // true

IntStream stream2 = IntStream.of(1, 2, 3, 4, 5, 6, 7);
System.out.println(
    stream2.allMatch(i -> i%3 == 0)
); // false
java
If the stream is empty, this method returns true without evaluating the predicate:

1
2
3
4
IntStream stream = IntStream.empty();
System.out.println(
    stream.allMatch(i -> i%3 == 0)
); // true
java
noneMatch() is the opposite of allMatch(), it returns true if none of the elements in the stream match the given predicate:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
IntStream stream = IntStream.of(1, 2, 3, 4, 5, 6, 7);
System.out.println(
    stream.noneMatch(i -> i > 0)
); // false

IntStream stream2 = IntStream.of(1, 2, 3, 4, 5, 6, 7);
System.out.println(
    stream2.noneMatch(i -> i%3 == 0)
); // false

IntStream stream3 = IntStream.of(1, 2, 3, 4, 5, 6, 7);
System.out.println(
    stream3.noneMatch(i -> i > 10)
); // true
java
If the stream is empty, this method returns also true without evaluating the predicate:

1
2
3
4
IntStream stream = IntStream.empty();
System.out.println(
    stream.noneMatch(i -> i%3 == 0)
); // true
java
An important thing to consider is that all of these operations use something similar to the short-circuiting of && and || operators.

Short-circuiting means that the evaluation stops once a result is found. Thus find* operations stop at the first found element.

With *Match operations, however, why would you evaluate all the elements of a stream when, by evaluating the third element (for example), you can know if all or none (again for example) of the elements will match?

Sorting a Stream
Sorting a stream is simple.

1
Stream<T> sorted()
java
The method above returns a stream with the elements sorted according to their natural order. For example:

1
2
3
4
List<Integer> list = Arrays.asList(57, 38, 37, 54, 2);
list.stream()
    .sorted()
    .forEach(System.out::println);
java
Will print:

1
2
3
4
5
2
37
38
54
57
The only requirement is that the elements of the stream implement java.lang.Comparable (that way, they are sorted in natural order). Otherwise, a ClassCastException may be thrown.

If we want to sort using a different order, there's another version of this method that takes a java.util.Comparator (this version is not available for primitive stream like IntStream):

1
Stream<T> sorted(Comparator<? super T> comparator)
java
For example:

1
2
3
4
5
List<String> strings =
    Arrays.asList("Stream","Operations","on","Collections");
strings.stream()
    .sorted( (s1, s2) -> s2.length() - s1.length() )
    .forEach(System.out::println);
java
This method will print the following on execution:

1
2
3
4
Collections
Operations
Stream
on
Data and Calculation Methods
The Stream interface provides the following data and calculation methods:

1
2
3
long count()
Optional<T> max(Comparator<? super T> comparator)
Optional<T> min(Comparator<? super T> comparator)
java
The primitive versions of the Stream interface have the following methods:

IntStream

1
2
3
4
5
OptionalDouble average()
long count()
OptionalInt max()
OptionalInt min()
int sum()
java
LongStream

1
2
3
4
5
OptionalDouble average()
long count()
OptionalLong max()
OptionalLong min()
long sum()
java
DoubleStream

1
2
3
4
5
OptionalDouble average()
long count()
OptionalDobule max()
OptionalDouble min()
double sum()
java
count() returns the number of elements in the stream or zero if the stream is empty:

1
2
List<Integer> list = Arrays.asList(57, 38, 37, 54, 2);
System.out.println(list.stream().count()); // 5
java
min() returns the minimum value in the stream wrapped in an Optional or an empty one if the stream is empty.

max() returns the maximum value in the stream wrapped in an Optional or an empty one if the stream is empty.

When we talk about primitives, it is easy to know which the minimum or maximum value is. But when we are talking about objects (of any kind), Java needs to know how to compare them to know which one is the maximum and the minimum. That's why the Stream interface needs a Comparator for max() and min():

1
2
3
4
5
6
List<String> strings =
    Arrays.asList("Stream","Operations","on","Collections");
strings.stream()
    .min( Comparator.comparing(
                 (String s) -> s.length())
    ).ifPresent(System.out::println); // on
java
sum() returns the sum of the elements in the stream or zero if the stream is empty:

1
2
3
System.out.println(
    IntStream.of(28,4,91,30).sum()
); // 153
java
average() returns the average of the elements in the stream wrapped in an OptionalDouble or an empty one if the stream is empty:

1
2
3
System.out.println(
    IntStream.of(28,4,91,30).average()
); // 38.25
java
Conclusion
That's it for now. As you saw, the Stream interface is powerful and not very complicated.

In the second part, I'll cover more advanced methods like map(), merge() and flatMap(), and take a look at parallel streams.