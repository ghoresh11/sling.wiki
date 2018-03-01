# Unfit clusters output

File name: `<unfit_cluster>UNFIT.txt` 

If the cluster is mapped back to one of the hit clusters, the hit cluster ID appears in the file name in brackets: `<unfit_cluster>UNFIT(<hit_cluster>).txt` 

Comment lines begin with `##` presenting summary information.

| Column | Name               | Description                                                  |                        
|--------|--------------------|--------------------------------------------------------------|
| 1      | Strain             | Name of genome                                               |                                   
| 2      | Unfit_Cluster   | Unfit Cluster ID of this  hit           |  |
| 3      | Hit_Clusters | Hit cluster IDs that map back to this hit         |   |
| 4      | Domain             | Highest scoring HMM profile in this hit                      |                                   
| 5      | HMMER_score        | Score returned by hmmscan                                    |                                   
| 6      | Contig             | The identifier of the contig of this hit                     |                                   
| 7      | Strand             | Strand of the hit                                            |                                   
| 8      | Hit_length         | Length of the hit (aa)                                       |                                   
| 9      | Hit_start          | Start of hit sequence on the contig                          |                                   
| 10     | Hit_stop           | Stop of hit sequence on the contig                           |                                   
| 11     | Sequence               | Hit sequence                                                 |
| 12     | Reason1          | Reason why this hit was discarded                            |     
| 13     | Reason2          | Second reason why hit was discarded                             |     
