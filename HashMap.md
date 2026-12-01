Class: CS261 Data Structures

Taken at Oregon State University, Spring 2026

Grade received on assignment: 140/140 (100%)

*** This code is allowed to be shared privately to prospective employers. Please reach out via contact information provided in my application 
to request access.

### Instructions Provide by OSU's CS 261 Canvas "Assignment 6: HashMap": 

"In this assignment you will complete the implementation of a HashMap in two forms - using Separate Chaining, and again via Open Addressing 
with Quadratic Probing."

"Complete the HashMap implementation by using the skeleton code provided below. For this assignment you will use a dynamic array and singly 
linked list provided for you in the a6_include.py file below to implement both of the HashMap."

### Skeleton code provided:

- Basic testing for both HashMap implementations.
- File titled a6_include.py which included class implementions for various built-in python datastructures. Previous assignments required student
  implementation of these data structures and thus was not required of this assignment
- Both HashMap implementation starter code include basic class set up methods including __itin__ , __str__ , _next_prime , _is_prime , get_size , and
  get_capacity. The core functionality of both methods was implemented by myself utlizing provided starter code when necessary.

### Methods created for both implementations include:
- put: Inserts a key-val pair into a hash table/map.
- resize_table: Resizes the hash table.
- table_load: Calculates and returns the load factor of a HashMap.
- empty_buckets: Returns the number of empty buckets
- get: Finds the associated value of a provided key.
- contains_key: Determines if a key is in a hash table.
- remove: removes a given key from the has table.
- get_keys_and_values: Returns a dynamic array containing tuples of all key-value pairs in the hash table.
- clear: Clears the hash table without changing the capacity.

### Additional methods of the separate chaining implementation include:
- find_mode: Finds the mode(s) of a provided array.

### Additional methods of the open addressing implementation include:
- __iter__: Initiates an iterative process.
- __next__: Returns the next occupied array index's obj/value.
