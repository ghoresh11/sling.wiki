The custom requirement file should be a plain text, tab delimited file consisting of the following parameters ([example](https://github.com/ghoresh11/sling/blob/master/sling/data/toxins.txt)):


| Parameter             | Description                                                    | Note                                       |
|-----------------------|----------------------------------------------------------------|--------------------------------------------|
| `order `                | Order of partner genes relative to the hit.                    | Options: `[either, upstream, downstream, both]` |
| `max_distance`          | Maximum distance between a hit and its partner(s) in basepairs |                                            |
| `max_overlap `          | Maximum overlap between a hit and its partner(s) in basepairs  |                                            |
|` min_hit_length`        | Minimum length of a hit ORF in amino acids                                    |                                            |
| `max_hit_length`        | Maximum length of a hit ORF in amino acids                                   |                                            |
| `min_downstream_length` | Minimum length of the downstream partner ORF in amino-acids    | Not required when using `[upstream]` order   |
| `max_downstream_length` | Maximum length of the downstream partner ORF in amino-acids    | Not required when using `[upstream]` order   |
| `min_upstream_length `  | Minimum length of the upstream partner ORF in amino-acids      | Not required when using `[downstream]` order |
| `max_upstream_length`   | Maximum length of the upstream partner ORF in amino-acids      | Not required when using `[downstream]` order |
| `max_diff_avg_length`   | Maximum difference from expected length of a hit               |                       |

**Note:** The order of the parameters in the file does not matter.