## Things Useful to know
 1. The TF.IDF measure of word importance.
 2. Hash functions and their use.
 3. Secondary storage (disk) and its effect on running time of algorithms.
 4. The base e of natural logarithms and identities involving that constant.
 5. Power laws.

### 1. Importance of Words in Documents
Topics are identified by finding the special words that **characterize documents** about
that topic.
#### Learn how to find the Important Words
 - the most frequently words are not the most important, for they always are "the" and "and" and so on.
 - the most important words are always the relatively rare words--**TF.IDF**

#### TF.IDF
TF.IDF(Term Frequency times In-verse Document Frequency): reference from...

### 2. Hash Functions

### 3. Indexes
An *index* is a **data structure** that makes it efficient to retrieve objects given the value of one or more elements of those objects. For example, we could have a file of (name, address, phone) triples, and an index on the phone field. Given a phone number, the index allows us to find quickly the record or records with that phone number.
Approaches:
 1. bibliographic notes: give suggestions for further reading
 2. hash table: simple
 3. bucket: could be a list of records in main-memory, or a disk block

### 4. Secondary Storage
**Remember to store the initial data on disk.**
It is important, when dealing with large-scale data, that we have a good understanding of the difference in time taken to perform computations when the data is initially on disk, as opposed to the time needed if the data is initially in main memory.

### 5. The Base of Natural Logarithms
constant *e* = 2.7182818

### 6. Power Laws
Many phenomena obey a law that can be expressed as y = cx^a for some power a, often around −2. Such phenomena include the sales of the xth most popular book, or the number of in-links to the xth most popular page.

