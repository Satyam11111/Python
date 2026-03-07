# Hashing for Data Engineering — Q&A

This guide covers the essential hashing concepts frequently encountered in Data Engineering interviews, ranging from basic definitions to distributed system designs like Consistent Hashing and Bloom Filters.

---

## 1. What is Hashing?

**Answer:**
Hashing is the process of converting input data (of any size) into a fixed-size string or integer, called a **hash value**, using a **hash function**. In data engineering, it is the backbone of efficient data storage, retrieval, and partitioning.

**Example (Python):**

```python
# Simple modulo hashing
key = 1024
table_size = 10
hash_value = key % table_size  # Result: 4

```

---

## 2. Cryptographic vs. Non-Cryptographic Hashing

| Feature | Cryptographic | Non-Cryptographic |
| --- | --- | --- |
| **Primary Purpose** | Security & Integrity | Fast lookup & Partitioning |
| **Reversibility** | Extremely difficult (One-way) | Not secure; focus on speed |
| **Speed** | Slower (computationally heavy) | Very Fast |
| **Examples** | SHA-256, SHA-3, MD5 | MurmurHash, Java `hashCode()`, CityHash |
| **Use-case** | Password storage, Digital signatures | Hash joins, Spark partitioning, HashMaps |

---

## 3. How do Hash Joins work in Spark / SQL?

**Answer:**
A **Hash Join** is an efficient strategy used when joining two tables, particularly when one table is small enough to fit in memory.

**The Process:**

1. **Build Phase:** A hash table is created in memory for the smaller table using the join key.
2. **Probe Phase:** The engine iterates through the larger table, hashes its join keys, and "probes" the hash table for matches.
3. **Output:** Matches are combined into the final result set.

**Spark SQL Example:**

```python
# Spark internally optimizes this, often using a Broadcast Hash Join if df_small is tiny
joined_df = df_large.join(df_small, on="user_id", how="inner")

```

---

## 4. How do you handle Collisions?

**Answer:**
A collision occurs when two different keys generate the same hash index. There are two primary ways to handle this:

* **Chaining:** Each slot in the hash table points to a linked list of all items that hashed to that index.
* **Open Addressing:** The system looks for the next available "empty" slot using:
* **Linear Probing:** Checking the very next slot ($index + 1$).
* **Quadratic Probing:** Increasing the step size quadratically ($1, 4, 9...$).
* **Double Hashing:** Using a second hash function to find the step size.



**Visualizing Chaining:**

```text
Index 0 -> [Item A] -> [Item B]
Index 1 -> [Item C]
Index 2 -> [Item D] -> [Item E]

```

---

## 5. What is Consistent Hashing?

**Answer:**
Consistent Hashing is a technique used in distributed systems (like **Cassandra** or **Redis**) to distribute data across multiple nodes.

Unlike simple modulo hashing ($key \pmod n$), where adding a node changes almost every mapping, Consistent Hashing maps keys and nodes to a **logical ring**.

* **The Benefit:** When a node is added or removed, only $K/n$ keys need to be remapped (where $K$ is the number of keys and $n$ is the number of slots).

---

## 6. Bloom Filters

**Answer:**
A Bloom Filter is a **probabilistic** data structure used to check if an element is a member of a set.

* **Key Traits:**
* **Space Efficient:** Uses very little memory compared to a Hash Set.
* **No False Negatives:** If it says "Not Present," it is definitely not there.
* **Possible False Positives:** If it says "Present," it *might* be there.


* **Application:** Used in **HBase** or **Cassandra** to avoid scanning every SSTable on disk if the key doesn't exist.

**Python Example:**

```python
from pybloom_live import BloomFilter

bf = BloomFilter(capacity=1000, error_rate=0.01)
bf.add("user_123")

# Membership check
if "user_123" in bf:
    print("Possibly present") 

```

---

## 7. Efficient Partitioning of 100M Records

**Answer:**
To distribute 100M records across 10 nodes, use **Hash Partitioning**. This ensures data is spread evenly and that specific keys always land on the same node (critical for shuffle-less joins).

**Implementation Logic:**

```python
num_partitions = 10
df = df.withColumn("partition_id", (hash(df.user_id) % num_partitions))

```

> **Note:** For skewed data, adding a "salt" (a random prefix) to the key before hashing can help prevent one node from being overloaded.

---

## 8. Pros & Cons of Hashing

### Pros

* **Speed:** $O(1)$ average time complexity for lookups.
* **Scalability:** Enables horizontal scaling via partitioning.
* **Deduplication:** High-speed identification of duplicate records.

### Cons

* **Collisions:** Requires overhead to manage (Chaining/Probing).
* **Data Skew:** Poor hash functions can lead to "hot partitions."
* **Memory Cost:** Hash tables require contiguous memory or pointers, which can be expensive at scale.

---

## 9. Common DE Use-Cases

1. **Shuffle Partitioning:** Distributing data during a `groupBy` or `join` in Spark.
2. **Idempotency:** Using hashes of source data to ensure the same record isn't processed twice.
3. **Data Integrity:** Validating files in a Data Lake using MD5/SHA checksums.
4. **SCD Type 2:** Using a "Row Hash" to quickly detect changes in source records compared to the target table.

---
