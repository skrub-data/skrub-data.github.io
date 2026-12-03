<a id="encoders-ref"></a>

# Encoding a column

See [encoding](../column_level_featurizing.md#user-guide-encoders-index) for further details.

| [`CatEncoder`](generated/skrub.CatEncoder.md#skrub.CatEncoder)                      | Encode a single categorical column combining OneHotEncoder and TargetEncoder.                               |
|-------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| [`StringEncoder`](generated/skrub.StringEncoder.md#skrub.StringEncoder)             | Encode string columns as a numeric array using Latent Semantic Analysis (LSA).                              |
| [`LLMEncoder`](generated/skrub.LLMEncoder.md#skrub.LLMEncoder)                      | Encode string features by applying a pretrained language model         downloaded from the HuggingFace Hub. |
| [`MinHashEncoder`](generated/skrub.MinHashEncoder.md#skrub.MinHashEncoder)          | Encode string categorical features by applying the MinHash method to n-gram     decompositions of strings.  |
| [`GapEncoder`](generated/skrub.GapEncoder.md#skrub.GapEncoder)                      | Encode string columns by constructing latent topics.                                                        |
| [`SimilarityEncoder`](generated/skrub.SimilarityEncoder.md#skrub.SimilarityEncoder) | Encode string categories to a similarity matrix, to capture fuzziness across a few categories.              |
| [`ToCategorical`](generated/skrub.ToCategorical.md#skrub.ToCategorical)             | Convert a string column to Categorical dtype.                                                               |
| [`DatetimeEncoder`](generated/skrub.DatetimeEncoder.md#skrub.DatetimeEncoder)       | Extract temporal features such as month, day of the week, … from a datetime column.                         |
| [`SessionEncoder`](generated/skrub.SessionEncoder.md#skrub.SessionEncoder)          | Add a session ID column to a dataframe based on time gaps and other columns.                                |
| [`ToDatetime`](generated/skrub.ToDatetime.md#skrub.ToDatetime)                      | Parse datetimes represented as strings and return `Datetime` columns.                                       |
| [`ToFloat`](generated/skrub.ToFloat.md#skrub.ToFloat)                               | Convert a column to 32-bit floating-point numbers.                                                          |
