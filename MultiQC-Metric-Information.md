In this document information regarding the different MultiQC metrics can be found. The different metrics are described and their thresholds are explained. Meanings of several terms can be found in the [[Ontology]](Ontology). 

# FastQC

### Sequence Quality Histograms

Uses the [Phred](https://en.wikipedia.org/wiki/Phred_quality_score) score to determine the “quality” of a DNA sample. The Phred score is a logarithmic scale, that links the error probability to a certain value.
  
##### Warning
A warning will be issued if the lower quartile for any base is less than 10, or if the median for any base is less than 25.  
##### Failure
This module will raise a failure if the lower quartile for any base is less than 5 or if the median for any base is less than 20.  

### Per Sequence Quality Scores  

The number of reads with average quality (Phred) scores. Shows if a subset of reads has poor quality.  

##### Warning
A warning is raised if the most frequently observed mean quality is below 27 - this equates to a 0.2% error rate.   

##### Failure
An error is raised if the most frequently observed mean quality is below 20 - this equates to a 1% error rate.

### Per Base Sequence Content

For a specific base pair the percentage for which each of the four regular bases (ATCG) is called. The relative amount of each base should reflect the overall amount of these bases in the genome, if they are very unbalanced however, warnings or failures might be thrown. 

##### Warning
If for any base pair, the difference between (A and T) or (C and G) is between 10% and 20%, it will throw a warning. 

##### Failure
If the difference between these is >20%, it will throw a failure. 

### Per Sequence GC Content

The average GC content of reads. In a normal random library you would expect to see a roughly normal distribution of GC content where the central peak corresponds to the overall GC content of the underlying genome. An unusually shaped distribution could indicate a contaminated library or some other kinds of biased subset.

##### Warning

A warning is raised if the sum of the deviations from the normal distribution represents more than 15% of the reads.

##### Failure

This module will indicate a failure if the sum of the deviations from the normal distribution represents more than 30% of the reads.

### Per Base N Content 

If a sequencer is unable to make a confident call about a base pair, it will substitute it with an N instead. This module plots out the percentage of base calls at each position for which an N was called.

##### Warning
This module raises a warning if any position shows an N content of >5%.

##### Failure
This module will raise an error if any position shows an N content of >20%.

### Sequence Length Distribution

The amount of samples encountered with a certain sequence length (amount of base pairs). Some high throughput sequencers generate sequence fragments of uniform length, but others can contain reads of wildly varying lengths. Even within uniform length libraries some pipelines will trim sequences to remove poor quality base calls from the end.

##### Warning
This module will raise a warning if all sequences are not the same length.

##### Failure
This module will raise an error if any of the sequences have zero length.

### Sequence Duplication Levels

In a diverse library most sequences will occur only once in the final set. A low level of duplication may indicate a very high level of coverage of the target sequence, but a high level of duplication is more likely to indicate some kind of enrichment bias (e.g. PCR over amplification).
This module counts the degree of duplication for every sequence in a library and creates a plot showing the relative number of sequences with different degrees of duplication.

##### Warning
This module will issue a warning if non-unique sequences make up more than 20% of the total.

##### Failure
This module will issue a error if non-unique sequences make up more than 50% of the total.

### Overrepresented sequences

A normal high-throughput library will contain a diverse set of sequences, with no individual sequence making up a tiny fraction of the whole. Finding that a single sequence is very overrepresented in the set either means that it is highly biologically significant, or indicates that the library is contaminated, or not as diverse as you expected.

##### Warning
This module will issue a warning if any sequence is found to represent more than 0.1% of the total.

##### Failure
This module will issue an error if any sequence is found to represent more than 1% of the total.

### Adapter Content

When sequencing DNA certain "adapters" are used to identify the DNA. You do not want these adapters to contaminate the actual data. Hence this metric measures the cumulative percentage count of the proportion of your library which has seen each of the adapter sequences at each position.

##### Warning

This module will issue a warning if any sequence is present in more than 5% of all reads.

##### Failure

This module will issue a warning if any sequence is present in more than 10% of all reads.
