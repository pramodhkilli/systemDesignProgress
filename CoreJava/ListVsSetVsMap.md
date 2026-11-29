# List vs Set vs Map

![alt text](DB/ListVsSetVsMap1.png)

List :
implementations - ArrayList,LinkedList,Vector
order - maintains the insertion order
duplicates - allows
null values - multiple null values are allowed
collections interface - implements
hashing - does not use

Set :
implementations - HashSet, TreeSet, LinkedHashSet
order - HashSet(random order), TreeSet(ascending order like BST), LinkedHashSet(insertion order)
duplicates - does not allow
null values - one null value is allowed but treeset does not allow even 1
collections interface - implements
hashing - uses

Map :
implementations - HashMap, TreeMap, LinkedHashMap
order - HashMap(random order), TreeMap(ascending order like BST), LinkedHashMap(insertion order)
duplicates - does not allow duplicate keys, but different keys can have the same value
null values - one null key is allowed, multiple null values are allowed, but treemap does not allow even 1 null key
collections interface - does not implement
hashing - uses
