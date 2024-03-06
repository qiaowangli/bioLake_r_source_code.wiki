## RAW RNA EXPRESSION DATA: tabular format where column index is sampleID and row index is gene

Reminder: 
The input file has to obtains a header and the header of the column has to be named "sample"

Example: 
|  sample   |    sampleID1 |  sampleID2   |
| --- | --- | --- |
| gene1 | 1 | 2|
| gene2| 2 | 2|
| gene3 | 5 | 8 |

***

## Z SCORE RNA EXPRESSION DATA: tabular format where column index is sampleID and row index is gene

Reminder: 
The input file has to obtains a header and the header of the column has to be named "sample"
The input data is expected to be distributed using Z score and bioLake will apply the correlation calculation for input data

Example: 
|  sample   |    sampleID1 |  sampleID2   |
| --- | --- | --- |
| gene1 | 1 | 2|
| gene2| 2 | 2|
| gene3 | 5 | 8 |

***

## CLINICAL DATA: tabular format where column index is sampleID and row index is clinical feature

Reminder: 
The input file has to obtains a header and the header of the column has to be named "sampleID"

Example: 
|  sampleID   |    sampleID1 |  sampleID2 |  
| --- | --- | --- |
| clinical_T | T1 | T2|
| clinical_M| M1 | M2|
| gleason score | 5 | 8 |

***

## SURVIVAL DATA: tabular format where column index is survival feature and row index is sampleID

Reminder: 
The input file has to obtains a header and the header of the column has to be named "sample"

Example: 
|  sample   |    OS.time |  DSS.time |  
| --- | --- | --- |
| sampleID1 | T1 | T2|
| sampleID2| M1 | M2|
| sampleID3 | 5 | 8 |




