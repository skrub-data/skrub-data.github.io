<a id="joining-ref"></a>

# Joining dataframes

| [`Joiner`](generated/skrub.Joiner.md#skrub.Joiner)                                        | Augment features in a main table by fuzzy-joining an auxiliary table to it.                                |
|-------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| [`AggJoiner`](generated/skrub.AggJoiner.md#skrub.AggJoiner)                               | Aggregate an auxiliary dataframe before joining it on a base dataframe.                                    |
| [`MultiAggJoiner`](generated/skrub.MultiAggJoiner.md#skrub.MultiAggJoiner)                | Extension of the [`AggJoiner`](generated/skrub.AggJoiner.md#skrub.AggJoiner) to multiple auxiliary tables. |
| [`AggTarget`](generated/skrub.AggTarget.md#skrub.AggTarget)                               | Aggregate a target `y` before joining its aggregation on a base dataframe.                                 |
| [`InterpolationJoiner`](generated/skrub.InterpolationJoiner.md#skrub.InterpolationJoiner) | Join with a table augmented by machine-learning predictions.                                               |
| [`fuzzy_join`](generated/skrub.fuzzy_join.md#skrub.fuzzy_join)                            | Perform a fuzzy (approximate) join between the left and right tables.                                      |
