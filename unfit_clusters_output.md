# Unfit clusters output

File name: `<unfit_cluster>UNFIT.txt`

Comment lines begin with `#` presenting summary information.

| Column | Name               | Description                                                  |                        
|--------|--------------------|--------------------------------------------------------------|
| 1      | Strain             | Name of genome                                               |                                   
|   2   | Hit_Clusters | Hit cluster IDs that map back to this hit         |   |
|   3   | Domain             | Highest scoring HMM profile in this hit                      |                                   
| 4      | HMMER_score        | Score returned by hmmscan                                    |                                   
| 5      | Contig             | The identifier of the contig of this hit                     |                                   
| 6      | Strand             | Strand of the hit                                            |                                   
| 7      | Hit_length         | Length of the hit (aa)                                       |                                   
| 8      | Hit_start          | Start of hit sequence on the contig                          |                                   
| 9      | Hit_stop           | Stop of hit sequence on the contig                           |                                   
| 10     | Sequence               | Hit sequence                                                 |
| 11     | Reasons          | Reasons why this hit was discarded                            |     
