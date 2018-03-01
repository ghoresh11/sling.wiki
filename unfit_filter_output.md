# Unfit filter output


| Column | Name        | Description                              |
|--------|-------------|------------------------------------------|
| 1      | Strain      | Genome name                              |
| 2      | Domain      | Highest scoring profile in this hit      |
| 3      | HMMER_score | Score returned by hmmscan                |
| 4      | Contig      | The identifier of the contig of this hit |
| 5      | Strand      | Strand of the hit                        |
| 6      | Hit_length  | Length of the hit (aa)                   |
| 7      | Hit_start   | Start of hit sequence on the contig      |
| 8      | Hit_stop    | Stop of hit sequence on the contig       |
| 9      | Sequence    | Hit sequence                             |
| 10  | Reason1      | Reason hit was discarded / one partner gene did not fit                |
| 11  | Reason2      | Reason why second partner gene did not fit                |

Two reasons will appear when using order `either` or `both` if the hit was discarded because of both partners.