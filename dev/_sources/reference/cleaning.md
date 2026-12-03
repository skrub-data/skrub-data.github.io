<a id="cleaning-ref"></a>

# Cleaning a dataframe

| [`SquashingScaler`](generated/skrub.SquashingScaler.md#skrub.SquashingScaler)       | Perform robust centering and scaling followed by soft clipping.                                                |
|-------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| [`Cleaner`](generated/skrub.Cleaner.md#skrub.Cleaner)                               | Column-wise consistency checks and sanitization of dtypes, null values and dates.                              |
| [`DropUninformative`](generated/skrub.DropUninformative.md#skrub.DropUninformative) | Drop column if it is found to be uninformative according to various criteria.                                  |
| [`DropSimilar`](generated/skrub.DropSimilar.md#skrub.DropSimilar)                   | Drop columns found too redundant to the rest of the dataframe, according to association defined by Cramér's V. |
| [`DurationToFloat`](generated/skrub.DurationToFloat.md#skrub.DurationToFloat)       | Convert duration columns to seconds.                                                                           |
| [`to_datetime`](generated/skrub.to_datetime.md#skrub.to_datetime)                   | Convert a dataframe or series to Datetime dtype.                                                               |
| [`deduplicate`](generated/skrub.deduplicate.md#skrub.deduplicate)                   | Deduplicate categorical data by hierarchically clustering similar strings.                                     |
