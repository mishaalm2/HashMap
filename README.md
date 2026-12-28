# HashMap

A hash map written from scratch in Java with generics, without using `java.util.HashMap`.

## Files

| File | What it does |
|---|---|
| [`Map.java`](src/Map.java) | Interface with the map operations |
| [`Entry.java`](src/Entry.java) | Interface for one key and its value |
| [`HashMap.java`](src/HashMap.java) | The map, stored in an array |
| [`Driver.java`](src/Driver.java) | Demo with student names and grades |

## How it works

The index of a key is `Math.abs(key.hashCode()) % capacity`. This lets `get`, `put` and `remove` go straight to one slot, so they take O(1) time. `keySet`, `values` and `entrySet` visit every slot.

## Known issue

Collisions are not handled yet, so two keys with the same index overwrite each other. See [issue #1](https://github.com/mishaalm2/HashMap/issues/1).

## How to run

```
cd src
javac *.java
java Driver
```

The demo ends with an exception on purpose, because it removes a name that is not in the map.
