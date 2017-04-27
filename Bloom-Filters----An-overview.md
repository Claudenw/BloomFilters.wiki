A Bloom filter is a space-efficient probabilistic data structure, conceived by Burton Howard Bloom in 1970, that is used to test whether an element is a member of a set. False positive matches are possible, but false negatives are not – in other words, a query returns either "possibly in set" or "definitely not in set". Elements can be added to the set, but not removed (though this can be addressed with a "counting" filter); the more elements that are added to the set, the larger the probability of false positives. ([Wikipedia](https://en.wikipedia.org/wiki/Bloom_filter))

In effect the Bloom Filter tells you where things are not.  Why do you want to know where they are not?  Consider the case where you have lots of items that you place in lots of bins.  Now you want to find and item that was previously placed in a bin.  The bloom filter can tell you which bins do not contain the item, thus reducing the search space significantly.

Bloom filters are defined by 4 interdependent values:
* n - Number of items in the filter
* p - Probability of false positives, float between 0 and 1 or a number indicating 1-in-p
* m - Number of bits in the filter
* k - Number of hash functions 

The values are interdependent as shown in the following calculations:
* m = ceil((n * log(p)) / log(1.0 / (pow(2.0, log(2.0)))));
* k = round(log(2.0) * m / n);

There are a number of [bloom filter calculators](http://hur.st/bloomfilter?n=4&p=1.0E-20) available on the web.

I find that when constructing a filter I know the approximate number of items in the filter and an acceptable level of false positives, from this I calculate the number of bits in the filter and the number of hash functions.  

