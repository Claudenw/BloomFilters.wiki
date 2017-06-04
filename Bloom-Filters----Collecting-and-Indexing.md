Previously I described how to construct Bloom Filters and how to use them to quickly determine if an object is not in a bucket.  But what happens when there is a collection of buckets?  How do we search among them?

Most applications use a simple list of Bloom Filters and iterate through it for each test.  Strange as it sounds, this is often the most efficient way to perform the search.  

There are several factors that work against indexing in its various forms:
* The speed of the Bloom Filter check
* The rise in false positives when filters are overloaded.
* The overhead of indexing strategies.

## Bloom Filter Speed
The Bloom Filter comparison function (a logical "and" followed by an equals) is blazingly fast.  It extremely difficult to make the process of searching a list (increment a pointer, lookup a memory location, execute the filter check) any faster.  It is effectively four (4) instructions.  So any index that takes an additional four instructions will have to eliminate 1/2 the population. (Numbers are approximate)

## The Rise in False Positives
Several indexing techniques utilize the fact that bloom filters can be combined to produce new filters with the same structure.  However, these techniques overlook the problem of overloaded filters.  Back when the filter was defined the number of items to be placed in the filter was used in the calculation.  Exceeding that number results in an "overloaded" filter.  Overloaded filters will respond with more false positives.  The greater the overloading the higher the rate of false positives.  Using our example of the buckets, if each bucket contains 1000 entries and the bloom filters are constructed to expect 1000 items, then combining the filters from two full buckets produces a filter that contains 2000 items but is only intended to hold 1000 items.  By using filters intended for gate-keeping the buckets to gate-keep the collection of buckets we overload the collection Bloom Filter and yield degraded results.

## Indexing Strategy Overhead
All indexing strategies involve overhead.  B-Tree searches require a number of comparisons to determine the location of the nodes that contain the data.  On the other hand using a B-Tree in the normal way is not possible with Bloom Filters as there is no inherent order to the filters.  A B-Tree like structures has been developed by Adina Crainiceanu in her <a href="https://www.usna.edu/Users/cs/adina/research/Bloofi%20_CloudI2013.pdf">"Bloofi: A Hierarchical Bloom Filter Index with Applications to Distributed Data Provenance</a>" paper.  This structure uses a property called a hamming distance to group filters together for quick search.  Other strategies include decomposing the Bloom Filter into bytes or multi-byte segments and using them to store the data in a B-Tree structure or using hamming size and log<sub>2</sub> values in a standard index.

# Hamming Distance Overview
The hamming distance between any two Bloom Filters is the number of bits that need to be flipped to convert one to the other.  Many Bloom Filter usage strategies hamming distances are used to identify filters that are "close" to each other.  This is often done to determine which bucket to add an object to.

# Key Space Coverage

Unlike an index into an array, a single bloom filter may cover several candidates, and those candidates may be in disparate locations in the solution space. It is important to realize that the zeros in the bloom filter are critical to determining how much of the key space a filter covers. When performing a search, a bit that is on yields a single result, whereas a bit that is off yields two results. As an example if you are looking for the bit pattern “10” then the first digit “1” will only match other “1” digits. However, the second digit “0” will match both “1” and “0” and so leads to 2 possible solutions: “11” and “10”. We call this property the “solution space expansion”. The value for solution space expansion (**c**) is the number of bits in the filter (**w**), minus its hamming value (**h**): **c = w-h**

For any given Bloom Filter the percentage of the key space that must be searched for a match is **2c/2w**

# Evaluation of Strategies
## Bloofi
Bloofi is a B+Tree style index in which each leaf contains a Bloom Filter that is the Logical-OR of all child leaves.  When inserting a filters the hamming distance to each child node is assessed and the "closest" child is selected.  The filter for the child is updated by performing a logical-OR with the filter being inserted and the process starts again with the children of the selected node.  When a leaf node is located the object is added and the filter updated.  When searching for a match each leaf filter is checked for a match with the target filter.  if there is a match the children of the leaf nods are checked.

This strategy works well for small data sets. However as more items are added to the index the Bloom Filters at the top of the tree become severly overloaded.  This means that more and more of them will return "true" when checking for a match with a target, even if they do not contain the target filter.

## Hamming and Log<sub>2</sub> Index
This index utilizes a couple of principles of Bloom Filter structure to reduce the search space when looking for matches.  First, bloom filters with higher hamming values can never match bloom filters with lower values.  So we can use the hamming value of the target filter to eliminate all indexed filters that have a lower hamming value.  Second, if the bit vectors are considered as unsigned integers, target filters with higher values can not match indexed filters  can never match filters with lower values.  The problem here is that the integer value would take as many bytes to represent as the filter is long.  To solve this problem Log<sub>2</log> of the filter is quickly estimated using an iterative approximation.  The result is that a compound index comprising the hamming value and the Log<sub>2</sub>, only indexed values greater than the index of the target filter need to be checked.

This strategy works well if the nodes in the index have roughly the same overloading as the target nodes and is easily implementable in a database search or other implementation where multi-segmented keys are supported.

## Decomposed Filter
This index uses a B+Tree comprising pages with 256 buckets and having a depth equal to the number of bytes comprising the filter.  To insert a filter in the tree the filter is decomposed into bytes and each byte is used at each layer of the tree to determine which node to select once the leaf node is reached the object is inserted.  Searching the tree is performed much the same way except that a Bloom Filter match is performed for each byte held on the node.  if a match is found page is explored further.

### Limited Decomposed Filter 
The decomposed filter suffers from the overhead of B+Tree searching as compared to the linear search of a list of filters, it is only more efficient when

**N > 2c * logbN**

When performing a search **c**, **b** and **N** are constant for the searches, **h** however varies with each target bloom filter. solving the above equation for **h** yields

**h > w-log2(N/logbN)**

So when **h > w-log2(N/logbN)** is true then the decomposed filter method is faster, otherwise the linear search is faster.

# Experimental Results
> _The difference between theory and reality is that in theory there is no difference._
> _– Anonymous_

We created five (5) bloom filter indexes: linear, a Bloofi implementation, Decomposed, Hamming, and Limited Decomposed. In order to produce bloom filters that reflected real world data we used the <a href="http://download.geonames.org/export/dump/allCountries.zip">GeoNames all countries</a> text and extracted the name, feature_code, and country_code for each entry. These values then hashed 17 times using the 128 bit murmur3 hash algorithm and a key size of 72 bits to create a single bloom filter with the properties of n=3, p=1.0E-5, m=72 and k=17. The first million 10<super>6</super>) entries were used to create the population. From this one (1) in every one-thousand (1000) entries were sampled for later use.

We recognised that bloom filter queries will often be for subsets of the bloom filter data, so our tests look to query the data using a complete entry with all three (3) properties, a high cardinality fractional filter using only the GenNames provided name, and a low cardinality fractional filter using the GeoNames provided country code.

In addition we recognized that applications often merge multiple filters together to create filters that represent entire sets of filters. To simulate this we constructed filters with densities from one (1) to nine (9). Where a density of one is a simple complete bloom filter constructed as described above, and a density of nine comprises nine simple filters “OR”ed together. In constructing the higher density filters no duplicate filters were used as there are slightly over 9 million entries in the GenNames data.

Our test suite consisted of loading the index, and then querying it with the complete and both fractional filters constructed from the 1000 sampled entries. The tests were run five times and the average time in milliseconds taken. We constructed all of the data before running the tests. We only counted the number of entries returned so as to remove the overhead of creating or populating lists of entries. All attempts we made to restrict recorded activity to load times and query times only.

We ran the test suites on indexes with populations of 10<super>2</super>, 10<super>3</super>, 10<super>4</super>, 10<super>5</super>, and 10<super>6</super> filters to get a complete picture of the performance characteristics of the various indexing strategies. Since we are only interested in how well the indexes perform relative to the linear search all times were subtracted from the linear times for the same search.

Our first statistical pass of the results was to average the runs across all the populations. In the table below we list the average results across the nine (9) densities, for each index type. The only index that performs better than linear on average is the Limited Decomposed index.

We note that the Decomposed index works well when searching with complete filters but falls off for larger indexes and that Bloofi performs well in the 100 to 1000 filter index size though not when searching with high cardinality fractional filters. The Hamming search starts off close to linear and increases at a lower rate than Bloofi until the 10<super>6</super> tests.
