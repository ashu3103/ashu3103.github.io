---
draft: false
date: 2026-12-06T17:57:58+05:30
title: "Unpackaging Java Packages"
authors: ["ashu3103"]
tags: []
categories: ["Technology", "Java"]
---

### Java Packages and Directory Structure

There are plenty of tutorials and articles explaining Java packages and
their role in grouping related logic, resolving naming conflicts, and
defining accessibility rules. One common notion propagated across almost
all these resources is that the project directory structure should
follow the package declarations.

To understand this better, let's look at how Java conventionally expects
us to organize our code.

Consider two files:

``` java
// Network.java
package com.example.network;

public class Network {
    public void Connect(String host, int port) {
        System.out.println("Connection established!");
    }
}
```

And:

``` java
// Main.java
package com.example.main;

import com.example.network.Network;

public class Main {
    public static void main(String[] args) {
        Network net = new Network();
        net.Connect("localhost", 8000);
        System.out.println("Hello World!");
    }
}
```

The conventional project directory structure would look something like
this:

``` text
src
└── com
    └── example
        ├── main
        │   └── Main.java
        └── network
            └── Network.java
```

You'll start appreciating this convention once we compile our code using
`javac` and try to run it using `java`.

Let's generate the bytecode (`.class` files) by executing:

``` bash
javac src/com/example/main/Main.java \\
    src/com/example/network/Network.java
```

Our project directory now has a few new members:

``` text
src
└── com
    └── example
        ├── main
        │   ├── Main.class
        │   └── Main.java
        └── network
            ├── Network.class
            └── Network.java
```

Notice that a `.class` file has been generated alongside each
corresponding `.java` file.

Now, let's try running the `main()` method of our `Main` class:

``` bash
java src/com/example/main/Main
```

And we get:

``` text
Error: Could not find or load main class src.com.example.main.Main
Caused by: java.lang.NoClassDefFoundError: src/com/example/main/Main (wrong name: com/example/main/Main)
```

Oops! This might seem a little odd until we understand how the class
loader locates classes.

The JVM expects a fully qualified class name, and the conventional
classpath-based class loader searches for the corresponding `.class`
file relative to a classpath root.

In our case, the fully qualified name is `com.example.main.Main`.
However, we haven't specified that `src/` is the classpath root.
Instead, our command has effectively treated the supplied path as a
class name, which is why things go wrong.

> Try running the following command from inside `src/`. (Spoiler alert:
> *It works!*)

``` bash
cd src
java com.example.main.Main
```

Java provides a better way to tackle this: the `-cp` (classpath) option.
We can explicitly tell the class loader where to look for our compiled
classes. In this case, our classpath root is `src/`.

``` bash
java -cp src/ com.example.main.Main
```

Output:

``` text
Connection established!
Hello World!
```

Voila! Now that we've understood the conventional arrangement, let's
twist things a little.

What if we flatten the `src/` directory instead of maintaining the
deeply nested structure?

``` text
src
├── Main.java
└── Network.java
```

Let's keep the package declarations in both files exactly as they were.

Compile them:

``` bash
javac src/Main.java src/Network.java
```

Our updated directory tree looks like this:

``` text
src
├── Main.java
├── Main.class
├── Network.java
└── Network.class
```

You might have guessed by now that although the compiler successfully
generated the bytecode, the JVM won't be able to load these classes
using the conventional classpath mechanism.

Let's try:

``` bash
java -cp src Main
```

And we get:

``` text
Error: Could not find or load main class Main
Caused by: java.lang.NoClassDefFoundError: Main (wrong name: com/example/main/Main)
```

The reason is that the class file still identifies itself as
`com.example.main.Main`, whereas the class loader is looking for a class
named `Main` directly under the classpath root.

Let's try recovering the directory structure expected by the class
loader synthetically.

Create the following directory structure:

``` text
.
├── out
│   └── com
│       └── example
│           ├── main/
│           └── network/
└── src
    ├── Main.java
    ├── Main.class
    ├── Network.java
    └── Network.class
```

Now move the compiled class files into their respective subdirectories,
following the package names:

``` text
.
├── out
│   └── com
│       └── example
│           ├── main
│           │   └── Main.class
│           └── network
│               └── Network.class
└── src
    ├── Main.java
    └── Network.java
```

Now, if we run:

``` bash
java -cp out com.example.main.Main
```

It works!

The Java compiler provides a much cleaner way to achieve this without
manually creating directories and moving class files around. That's
where the `-d` flag comes in.

Let's revert our experiment, go back to the flattened source directory,
and execute:

``` bash
javac -d out src/Main.java src/Network.java
```

The compiler automatically creates the required package directory
hierarchy under `out/` and places the generated class files in their
respective locations.

Essentially, we've achieved the same arrangement as our synthetic
experiment, but this time the compiler has done all the work for us.

### Conclusion

So, does Java really require us to maintain a directory structure that
mirrors our package declarations?

Not strictly!

As we've seen, the compiler can successfully compile source files even
when their physical locations don't correspond to their declared
packages. The package declaration determines the class's logical
identity, while the directory structure is primarily a convention used
by tools to locate source and compiled class files.

However, the story changes when it comes to loading compiled classes.
The conventional classpath-based class loader expects the compiled
classes to reside in a directory hierarchy corresponding to their fully
qualified names, relative to a classpath root.

This is why the `-d` flag is useful: it allows us to keep our source
files organized however we want while letting the compiler generate the
appropriate directory structure for the resulting bytecode.

In short, **packages define logical organization, directory structures
help tools locate classes, and the classpath tells the JVM where to
start looking.**
