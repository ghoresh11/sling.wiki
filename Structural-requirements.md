The following structural requirements can be given to SLING


| Parameter             | Description                                                    | Note                                       | Default |
|-----------------------|----------------------------------------------------------------|--------------------------------------------|-----------------------------|
| `order `                | Order of partner genes relative to the hit.                    | Options: `[either, upstream, downstream, both]` | either |
| `max_distance`          | Maximum distance between a hit and its partner(s) in basepairs |                                            | 10000000 |
| `max_overlap `          | Maximum overlap between a hit and its partner(s) in basepairs  |                                            | 50 |
|` min_hit_length`        | Minimum length of a hit ORF in amino acids                                    |                                          |1  |
| `max_hit_length`        | Maximum length of a hit ORF in amino acids                                   |                                            |10000000|
| `min_downstream_length` | Minimum length of the downstream partner ORF in amino-acids    | Not required when using `[upstream]` order   | 1 |
| `max_downstream_length` | Maximum length of the downstream partner ORF in amino-acids    | Not required when using `[upstream]` order   | 10000000 |
| `min_upstream_length `  | Minimum length of the upstream partner ORF in amino-acids      | Not required when using `[downstream]` order | 1 |
| `max_upstream_length`   | Maximum length of the upstream partner ORF in amino-acids      | Not required when using `[downstream]` order | 10000000 |
| `max_diff_avg_length`   | Maximum difference from expected length of a hit               |                       | 10000000 |
