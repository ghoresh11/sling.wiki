# Partner clusters output

File name: `<partner_cluster>P.txt` when `order` is `either`, otherwise, `<upstream_cluster>U.txt` and `<downstream_cluster>D.txt`

Comment lines begin with `##` presenting summary information.

| Column | Name               | Description                                                  | Notes                             |
|--------|--------------------|--------------------------------------------------------------|-----------------------------------|
| 1      | Strain             | Name of genome                                               |                                   |
| 2      | Hit_Cluster   | Cluster of the hit ORF associated with this partner            |  |
| 3      | Domain             | Highest scoring HMM profile in this hit                      |                                   |
| 4      | HMMER_score        | Score returned by hmmscan                                    |                                   |
| 5      | Order        | Location of this partner relative to the hit                                    |                                   |
| 6      | Contig             | The identifier of the contig of this hit                     |                                   |
| 7      | Strand             | Strand of the hit                                            |                                   |
| 8      | Partner_length         | Length of the partner (aa)                                       |                                   |
| 9      | Delta         |  Distance/overlap between partner ORF and hit(bp)              |                                   |
| 10      | Partner_start          | Start of partner sequence on the contig                          |                                   |
| 11     | Partner_stop           | Stop of partner sequence on the contig                           |                                   |
| 12     | Hit_length         | Length of the hit (aa)                                       |                                   |
| 13      | Hit_start          | Start of hit sequence on the contig                          |                                   |
| 14     | Hit_stop           | Stop of hit sequence on the contig                           |                                   |
| 15     | Partner               | Partner sequence                                                  |                                       |
| 16     | Sequence               | Hit sequence                                                  |                                       |
| 17     | Source            | Source of the hit ORF                                         | Options: sixframe, annotation or both |