# Java

## What's new in Java

### Java 14 - JEP 305 — Pattern Matching for instanceof

```
if(obj instanceof String s) {
  // s here is obj as a String
  System.out.println(s);
}
```

### Java 14 - JEP 358 — Helpful NullPointerExceptions

More information in nullPointerException messages:

```
a.i = b.j;

Exception in thread "main" java.lang.NullPointerException:
        Cannot read field "j" because "b" is null
    at Prog.main(Prog.java:5)
```

### Java 14 - JEP 359 — Records

**record** is a new kind of top level element in Java (like class, interface, enum class, etc.). Useful to declare small classes, whose purpose is to contain (almost) immutable data:

```
record Person(String name, Date birthday, String phoneNumber, float salary) {
  // Here comes the content of the class
}
```

The getters, the constructor, and the toString() implementation are automatically generated. All the fields in the description of the record are final fields.

This is a preview, so to make this work, you need to compile in preview mode:

```
javac --enable-preview --release 14 Person.java
```

See also [Records Come to Java](https://blogs.oracle.com/javamagazine/records-come-to-java).

### Java 14 - JEP 361 — Switch Expressions

This is a traditional switch block:

```
int numLetters;
switch (day) {
    case MONDAY:
    case FRIDAY:
    case SUNDAY:
        numLetters = 6;
        break;
    case TUESDAY:
        numLetters = 7;
        break;
    case THURSDAY:
    case SATURDAY:
        numLetters = 8;
        break;
    case WEDNESDAY:
        numLetters = 9;
        break;
    default:
        throw new IllegalStateException("Wat: " + day);
}
```

Java 14 has two main additions:

- **Arrow labels**: a better syntax to write the cases
- Considering switch as expressions, which means a switch will **return a value**
- New keyword **yield** whose purpose is to have the meaning of the return, but for a switch block

```
int numLetters = switch (day) {
    case MONDAY, FRIDAY, SUNDAY -> 6;
    case TUESDAY                -> 7;
    case THURSDAY, SATURDAY     -> 8;
    case WEDNESDAY              -> 9;
};
```

```
int j = switch (day) {
    case MONDAY  -> 0;
    case TUESDAY -> 1;
    default      -> {
        int k = day.toString().length();
        int result = f(k);
        yield result;
    }
};
```

### Java 14 - JEP 368 — Text Blocks

Traditional text block declaration:

```
String html = "<html>\n" +
              "    <body>\n" +
              "        <p>Hello, world</p>\n" +
              "    </body>\n" +
              "</html>\n";
```

In Java 14:

```
String html = """
              <html>
                  <body>
                      <p>Hello, world</p>
                  </body>
              </html>
              """;
```

### Java 14 - JJEP 370 — External Memory Access API

Possibility to allocate memory segments:

```
VarHandle intHandle = MemoryHandles.varHandle(int.class,
        ByteOrder.nativeOrder());

try (**MemorySegment segment = MemorySegment.allocateNative(100)**) {
    MemoryAddress base = segment.baseAddress();
    for (int i = 0; i < 25; i++) {
        intHandle.set(base.addOffset(i * 4), i);
    }
}
```

Thanks to the try-with-resources syntax, the MemorySegment will automatically be freed at the end of the block.


### Links

- [Java 14 Arrives with a Host of New Features](https://blogs.oracle.com/javamagazine/java-14-arrives-with-a-host-of-new-features)
- [What’s New for Developers in Java 14?](https://medium.com/swlh/whats-new-for-developers-in-java-14-54581d5f8ab8)
- [Records Come to Java](https://blogs.oracle.com/javamagazine/records-come-to-java)

