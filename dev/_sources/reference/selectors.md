<a id="selectors-ref"></a>

# Selectors

Contains method to select columns in a dataframe. See the [selectors](../modules/multi_column_operations/selectors.md#user-guide-selectors) section for further details.

| [`selectors.Selector`](generated/skrub.selectors.Selector.md#skrub.selectors.Selector)                            | Pattern for matching columns in a dataframe.                                                                     |
|-------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| [`selectors.all`](generated/skrub.selectors.all.md#skrub.selectors.all)                                           | Select all columns in a dataframe.                                                                               |
| [`selectors.any_date`](generated/skrub.selectors.any_date.md#skrub.selectors.any_date)                            | Select columns that have a Date or Datetime data type.                                                           |
| [`selectors.boolean`](generated/skrub.selectors.boolean.md#skrub.selectors.boolean)                               | Select columns that have a Boolean data type.                                                                    |
| [`selectors.cardinality_below`](generated/skrub.selectors.cardinality_below.md#skrub.selectors.cardinality_below) | Select columns whose cardinality (number of unique values) is (strictly)     below `threshold`.                  |
| [`selectors.categorical`](generated/skrub.selectors.categorical.md#skrub.selectors.categorical)                   | Select columns that have a Categorical (or polars Enum) data type.                                               |
| [`selectors.cols`](generated/skrub.selectors.cols.md#skrub.selectors.cols)                                        | Select columns by name.                                                                                          |
| [`selectors.drop`](generated/skrub.selectors.drop.md#skrub.selectors.drop)                                        | Select the columns of a dataframe that are NOT matched by the selector.                                          |
| [`selectors.filter`](generated/skrub.selectors.filter.md#skrub.selectors.filter)                                  | Select columns for which a custom predicate function returns `True`.                                             |
| [`selectors.filter_names`](generated/skrub.selectors.filter_names.md#skrub.selectors.filter_names)                | Select columns based only on their name.                                                                         |
| [`selectors.float`](generated/skrub.selectors.float.md#skrub.selectors.float)                                     | Select columns that have a floating-point data type (float32, float64, etc.)                                     |
| [`selectors.glob`](generated/skrub.selectors.glob.md#skrub.selectors.glob)                                        | Select columns by name with Unix shell style 'glob' pattern.                                                     |
| [`selectors.has_dtype`](generated/skrub.selectors.has_dtype.md#skrub.selectors.has_dtype)                         | Select columns whose dtype is equal to one of the provided dtypes.                                               |
| [`selectors.has_nulls`](generated/skrub.selectors.has_nulls.md#skrub.selectors.has_nulls)                         | Select columns that contain at least one null value, or a proportion of null     values above a given threshold. |
| [`selectors.integer`](generated/skrub.selectors.integer.md#skrub.selectors.integer)                               | Select columns that have an integer data type.                                                                   |
| [`selectors.inv`](generated/skrub.selectors.inv.md#skrub.selectors.inv)                                           | Invert a selector.                                                                                               |
| [`selectors.make_selector`](generated/skrub.selectors.make_selector.md#skrub.selectors.make_selector)             | Normalize a selector, column name, or list of names into a `Selector`    object.                                 |
| [`selectors.numeric`](generated/skrub.selectors.numeric.md#skrub.selectors.numeric)                               | Select columns that have a numeric data type.                                                                    |
| [`selectors.object`](generated/skrub.selectors.object.md#skrub.selectors.object)                                  | Select columns whose dtype is `object` (pandas) or `pl.Object` (polars).                                         |
| [`selectors.regex`](generated/skrub.selectors.regex.md#skrub.selectors.regex)                                     | Select columns by name with a regular expression.                                                                |
| [`selectors.select`](generated/skrub.selectors.select.md#skrub.selectors.select)                                  | Select the columns of a dataframe that are matched by the selector.                                              |
| [`selectors.string`](generated/skrub.selectors.string.md#skrub.selectors.string)                                  | Select columns that have a string data type.                                                                     |
