## Sets vs Arrays / Lists
### Overview
* **Sets**: Use for fast lookups, uniqueness, and when order doesn’t matter. Typically, choose a set for tasks like filtering, membership testing, or enforcing uniqueness
* **Lists**: Use when order and indexing matter, or when you need to allow duplicates. Lists are generally better for ordered collections and scenarios where you need to frequently access elements by position

| Feature              | **Set**                                | **Array / List**                               |
|----------------------|----------------------------------------|----------------------------------------|
| **Time Complexity**   | **O(1)** for membership checking, adding, and removing (average case). | **O(n)** for membership checking and removal. **O(1)** for appending. |
| **Space Complexity**  | Requires more memory due to hashing.    | Requires less memory compared to sets, as no hashing is involved. |
| **When to Use**       | When uniqueness and fast lookups are important (e.g., membership tests). | When order matters, or you need to maintain duplicates or access elements by index. |
| **Common Operations** | - Add: O(1)                           - Remove: O(1) (average)                - Membership check: O(1) | - Add: O(1) (for append)                - Remove: O(n)                - Membership check: O(n) |
| **Mutability**        | Mutable (can add/remove elements).     | Mutable (can add/remove/modify elements). |
