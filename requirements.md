# Structural Requirement (options)

| Name                    | Flag                        | Description                                                                               | Flexible defaults |
|-------------------------|-----------------------------|-------------------------------------------------------------------------------------------|-------------------|
| order                   | -t, --order                 | Order of partner genes relative to the hit. Options: [either, upstream, downstream, both] | either            |
| maximum overlap         | -Mo, --max_overlap          | Maximum overlap between a hit and its partner(s) in basepairs                             | 300               |
| maximum distance        | -Md, --max_distance         | Maximum distance between a hit and its partner(s) in basepairs                            |    10000000               |
| minimum hit length      | -mhl, --min_hit_length      | Minimum length of a hit ORF in amino acids                                                |             1      |
| maximum hit length      | -Mhl, --max_hit_length      | Maximum length of a hit ORF in amino acids                                                |        10000000           |
| minimum upstream length | -mul, --min_upstream_length | Minimum length of the upstream partner ORF in amino-acids                                 |        1           |
| maximum upstream length | -Mul, --max_upstream_length | Maximum length of the upstream partner ORF in amino-acids                                 |        10000000           |
| minimum downstream length | -mdl, --min_downstream_length | Minimum length of the downstream partner ORF in amino-acids                                 |             1      |
| maximum downstream length | -Mdl, --max_downstream_length | Maximum length of the downstream partner ORF in amino-acids                                 |        10000000           |
| maximum difference from average length | -Mda, --max_diff_avg_length |Maximum difference from expected length of a hit (if given)                                 |         10000000          |