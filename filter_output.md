# Filter output 


| Column | Name              | Description                                                   | Note                                  |
|--------|-------------------|---------------------------------------------------------------|---------------------------------------|
| 1      | Domain            | The highest scoring HMM profile found in this hit          |                                       |
| 2      | HMMER_score       | Score return by hmmscan                                       |                                       |
| 3      | Contig            | The identifier of the contig of this hit                      |                                       |
| 4      | Strand            | Strand of the hit                                             |                                       |
| 5      | Hit_length        | Length of the hit (aa)                                        |                                       |
| 6      | Hit_start         | Start of hit sequence on the contig                           |                                       |
| 7      | Hit_stop          | Stop of hit sequence on the contig                            |                                       |
| 8      | Upstream_length   | Length of upstream ORF if found (aa)                          | Missing if using order `downstream`     |
| 9      | Upstream_delta    | Distance/overlap between hit and upstream ORF if found (bp)   | Missing if using order `downstream`     |
| 10     | Upstream_start    | Start of upstream ORF on the contig if found                  | Missing if using order `downstream`     |
| 11     | Upstream_stop     | Stop of upstream ORF on the contig if found                   | Missing if using order `downstream `    |
| 12     | Downstream_length | Length of downstream ORF if found (aa)                        | Missing if using order `upstream `      |
| 13     | Downstream_delta  | Distance/overlap between hit and downstream ORF if found (bp) | Missing if using order `upstream `      |
| 14     | Downstream_start  | Start of downstream ORF on the contig if found                | Missing if using order `upstream`       |
| 15     | Downstream_stop   | Stop of downstream ORF on the contig if found                 | Missing if using order `upstream`       |
| 16     | Hit               | Hit sequence                                                  |                                       |
| 17     | Upstream          | Upstream ORF sequence (if found)                              | Missing if using order `downstream`     |
| 18     | Downstream        | Downstream ORF sequence (if found)                            | Missing if using order `upstream `      |
| 19     | Source            | Source of the hit ORF                                         | Options: sixframe, annotation or both |