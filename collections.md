# Python `collections` --- Interview Revision Notes

## Why `collections`?

Provides specialized, optimized data structures beyond built-ins
(`list`, `dict`, `set`, `tuple`). Common in DSA, frequency counting,
BFS, grouping, and caching.

------------------------------------------------------------------------

## 1. Counter

Counts frequency of elements.

``` python
from collections import Counter
c = Counter([1,2,2,3])  # {2:2, 1:1, 3:1}
```

### Common Methods

``` python
c.most_common(1)
c.elements()
c.update([2,2])
```

### Interview Uses

-   Frequency Map
-   Top K Frequent
-   Anagram Check

``` python
Counter(s) == Counter(t)
```

**Time Complexity:** Creation O(n)

------------------------------------------------------------------------

## 2. defaultdict

Avoids checking if key exists.
It only create an empty list when it accessed.
<img width="683" height="772" alt="{7511619E-7FC9-427B-975F-A831D5B74D10}" src="https://github.com/user-attachments/assets/1ac3954d-a100-46ac-822a-79911cac5480" />


``` python
from collections import defaultdict
d = defaultdict(list)
d['a'].append(10)
```

### Types

``` python
defaultdict(int)
defaultdict(list)
defaultdict(set)
```

### Use Cases

-   Grouping
-   Graph Adjacency List

``` python
graph = defaultdict(list)
```

------------------------------------------------------------------------

## 3. deque (Double Ended Queue)

Fast insertion/deletion from both ends.

``` python
from collections import deque
dq = deque([1,2])
dq.append(3)
dq.appendleft(0)
dq.pop()
dq.popleft()
```

**Time Complexity:** append/pop O(1)

### Use Cases

-   BFS
-   Sliding Window
-   Queue / Stack

``` python
queue = deque([start])
```

Extra:

``` python
dq.rotate(1)
```

------------------------------------------------------------------------

## 4. OrderedDict

Maintains insertion order (mainly pre-Python 3.7 relevance).

``` python
from collections import OrderedDict
d = OrderedDict()
```

### Special Methods

``` python
d.move_to_end('key')
d.popitem(last=False)
```

### Use Case

-   LRU Cache

------------------------------------------------------------------------

## 5. namedtuple

Tuple with named fields.

``` python
from collections import namedtuple
Student = namedtuple('Student', ['name','age'])
s = Student("Ram",21)
print(s.name)
```

**Use Case:** Lightweight structured records

------------------------------------------------------------------------

## 6. ChainMap

Combine multiple dictionaries.

``` python
from collections import ChainMap
c = ChainMap({'a':1}, {'b':2})
print(c['b'])
```

**Use Case:** Configuration merging, layered scopes

------------------------------------------------------------------------

## Rare (Low Priority)

-   UserDict
-   UserList
-   UserString

Used for customization of behavior.

------------------------------------------------------------------------

## Most Important Interview Patterns

### Frequency Counting

``` python
Counter(nums)
```

### Group Anagrams

``` python
from collections import defaultdict
d = defaultdict(list)
for s in strs:
    d[''.join(sorted(s))].append(s)
```

### BFS

``` python
from collections import deque
queue = deque([start])
```

### Graph Representation

``` python
graph = defaultdict(list)
```

------------------------------------------------------------------------

## Quick Comparison

  Structure     Best For
  ------------- ------------------
  Counter       Frequency
  defaultdict   Grouping
  deque         Queue/BFS
  OrderedDict   LRU Cache
  namedtuple    Structured tuple
  ChainMap      Merge dicts

------------------------------------------------------------------------

## Interview Tip: Why not normal dict?

-   `Counter` simplifies frequency logic\
-   `defaultdict` avoids key existence checks\
-   `deque` provides O(1) operations at both ends
