<a id="api-ref"></a>

# API

This is the class and function reference of skrub. Please refer to the
[full user guide](../documentation.md#user-guide) for further details, as the raw specifications of
classes and functions may not be enough to give full guidelines on their use.

## Building a pipeline

| [`tabular_pipeline`](generated/skrub.tabular_pipeline.md#skrub.tabular_pipeline)   | Get a simple machine-learning pipeline for tabular data.        |
|------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| [`TableVectorizer`](generated/skrub.TableVectorizer.md#skrub.TableVectorizer)      | Transform a dataframe to a numeric (vectorized) representation. |
| [`ApplyToCols`](generated/skrub.ApplyToCols.md#skrub.ApplyToCols)                  | Apply a transformer to selected columns in a dataframe.         |
| [`SelectCols`](generated/skrub.SelectCols.md#skrub.SelectCols)                     | Select a subset of a DataFrame's columns.                       |
| [`DropCols`](generated/skrub.DropCols.md#skrub.DropCols)                           | Drop a subset of a DataFrame's columns.                         |
| [`Drop`](generated/skrub.Drop.md#skrub.Drop)                                       | Drop the selected DataFrame's column unconditionally.           |

## Encoding a column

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

## Exploring a dataframe

| [`TableReport`](generated/skrub.TableReport.md#skrub.TableReport)                         | Summarize the contents of a dataframe.                                                                                    |
|-------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| [`patch_display`](generated/skrub.patch_display.md#skrub.patch_display)                   | Replace the default DataFrame HTML displays with [`skrub.TableReport`](generated/skrub.TableReport.md#skrub.TableReport). |
| [`unpatch_display`](generated/skrub.unpatch_display.md#skrub.unpatch_display)             | Undo the effect of `skrub.patch_display()`.                                                                               |
| [`column_associations`](generated/skrub.column_associations.md#skrub.column_associations) | Get measures of statistical associations between all pairs of columns.                                                    |

## Cleaning a dataframe

| [`SquashingScaler`](generated/skrub.SquashingScaler.md#skrub.SquashingScaler)       | Perform robust centering and scaling followed by soft clipping.                                                |
|-------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| [`Cleaner`](generated/skrub.Cleaner.md#skrub.Cleaner)                               | Column-wise consistency checks and sanitization of dtypes, null values and dates.                              |
| [`DropUninformative`](generated/skrub.DropUninformative.md#skrub.DropUninformative) | Drop column if it is found to be uninformative according to various criteria.                                  |
| [`DropSimilar`](generated/skrub.DropSimilar.md#skrub.DropSimilar)                   | Drop columns found too redundant to the rest of the dataframe, according to association defined by Cramér's V. |
| [`DurationToFloat`](generated/skrub.DurationToFloat.md#skrub.DurationToFloat)       | Convert duration columns to seconds.                                                                           |
| [`to_datetime`](generated/skrub.to_datetime.md#skrub.to_datetime)                   | Convert a dataframe or series to Datetime dtype.                                                               |
| [`deduplicate`](generated/skrub.deduplicate.md#skrub.deduplicate)                   | Deduplicate categorical data by hierarchically clustering similar strings.                                     |

## Selectors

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

## DataOps

| [`var`](generated/skrub.var.md#skrub.var)                      | Create a skrub variable.                                                                              |
|----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| [`X`](generated/skrub.X.md#skrub.X)                            | Create a skrub variable and mark it as being `X`.                                                     |
| [`y`](generated/skrub.y.md#skrub.y)                            | Create a skrub variable and mark it as being `y`.                                                     |
| [`as_data_op`](generated/skrub.as_data_op.md#skrub.as_data_op) | Create a DataOp [`DataOp`](generated/skrub.DataOp.md#skrub.DataOp) that evaluates to the given value. |
| [`deferred`](generated/skrub.deferred.md#skrub.deferred)       | Wrap function calls in a DataOp [`DataOp`](generated/skrub.DataOp.md#skrub.DataOp).                   |

| [`DataOp`](generated/skrub.DataOp.md#skrub.DataOp)   | Representation of a computation that can be used to build DataOps plans and learners.   |
|------------------------------------------------------|-----------------------------------------------------------------------------------------|

| [`choose_bool`](generated/skrub.choose_bool.md#skrub.choose_bool)    | A choice between `True` and `False`.                     |
|----------------------------------------------------------------------|----------------------------------------------------------|
| [`choose_float`](generated/skrub.choose_float.md#skrub.choose_float) | A choice of floating-point numbers from a numeric range. |
| [`choose_int`](generated/skrub.choose_int.md#skrub.choose_int)       | A choice of integers from a numeric range.               |
| [`choose_from`](generated/skrub.choose_from.md#skrub.choose_from)    | A choice among several possible outcomes.                |
| [`optional`](generated/skrub.optional.md#skrub.optional)             | A choice between `value` and `None`.                     |

| [`cross_validate`](generated/skrub.cross_validate.md#skrub.cross_validate)   | Cross-validate a learner built from a DataOp.                     |
|------------------------------------------------------------------------------|-------------------------------------------------------------------|
| [`eval_mode`](generated/skrub.eval_mode.md#skrub.eval_mode)                  | Return the mode in which the DataOp is currently being evaluated. |

| [`DataOp.skb.apply`](generated/skrub.DataOp.skb.apply.md#skrub.DataOp.skb.apply)                                                          | Apply an estimator that follows the scikit-learn API to a dataframe or numpy array.   |
|-------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| [`DataOp.skb.apply_func`](generated/skrub.DataOp.skb.apply_func.md#skrub.DataOp.skb.apply_func)                                           | Apply the given function.                                                             |
| [`DataOp.skb.clone`](generated/skrub.DataOp.skb.clone.md#skrub.DataOp.skb.clone)                                                          | Get an independent clone of the DataOp.                                               |
| [`DataOp.skb.concat`](generated/skrub.DataOp.skb.concat.md#skrub.DataOp.skb.concat)                                                       | Concatenate arrays or dataframes vertically or horizontally.                          |
| [`DataOp.skb.cross_validate`](generated/skrub.DataOp.skb.cross_validate.md#skrub.DataOp.skb.cross_validate)                               | Cross-validate the DataOp plan.                                                       |
| [`DataOp.skb.describe_defaults`](generated/skrub.DataOp.skb.describe_defaults.md#skrub.DataOp.skb.describe_defaults)                      | Describe the hyper-parameters used by the default learner.                            |
| [`DataOp.skb.describe_param_grid`](generated/skrub.DataOp.skb.describe_param_grid.md#skrub.DataOp.skb.describe_param_grid)                | Describe the hyper-parameters extracted from choices in the DataOp.                   |
| [`DataOp.skb.describe_steps`](generated/skrub.DataOp.skb.describe_steps.md#skrub.DataOp.skb.describe_steps)                               | Get a text representation of the computation graph.                                   |
| [`DataOp.skb.draw_graph`](generated/skrub.DataOp.skb.draw_graph.md#skrub.DataOp.skb.draw_graph)                                           | Get a drawing of the computation graph.                                               |
| [`DataOp.skb.drop`](generated/skrub.DataOp.skb.drop.md#skrub.DataOp.skb.drop)                                                             | Drop some columns.                                                                    |
| [`DataOp.skb.eval`](generated/skrub.DataOp.skb.eval.md#skrub.DataOp.skb.eval)                                                             | Evaluate the DataOp.                                                                  |
| [`DataOp.skb.find`](generated/skrub.DataOp.skb.find.md#skrub.DataOp.skb.find)                                                             | Find a node (DataOp or choice) in the computational graph.                            |
| [`DataOp.skb.find_X_y`](generated/skrub.DataOp.skb.find_X_y.md#skrub.DataOp.skb.find_X_y)                                                 | Find the nodes that have been marked with `mark_as_X()` and `mark_as_y()`.            |
| [`DataOp.skb.freeze_after_fit`](generated/skrub.DataOp.skb.freeze_after_fit.md#skrub.DataOp.skb.freeze_after_fit)                         | Freeze the result during learner fitting.                                             |
| [`DataOp.skb.get_choices`](generated/skrub.DataOp.skb.get_choices.md#skrub.DataOp.skb.get_choices)                                        | Get all the choices used in the DataOp.                                               |
| [`DataOp.skb.get_data`](generated/skrub.DataOp.skb.get_data.md#skrub.DataOp.skb.get_data)                                                 | Collect the values of the variables contained in the DataOp.                          |
| [`DataOp.skb.get_vars`](generated/skrub.DataOp.skb.get_vars.md#skrub.DataOp.skb.get_vars)                                                 | Get all the variables used in the DataOp.                                             |
| [`DataOp.skb.if_else`](generated/skrub.DataOp.skb.if_else.md#skrub.DataOp.skb.if_else)                                                    | Create a conditional DataOp.                                                          |
| [`DataOp.skb.iter_cv_splits`](generated/skrub.DataOp.skb.iter_cv_splits.md#skrub.DataOp.skb.iter_cv_splits)                               | Yield splits of an environment into training and testing environments.                |
| [`DataOp.skb.iter_learners_grid`](generated/skrub.DataOp.skb.iter_learners_grid.md#skrub.DataOp.skb.iter_learners_grid)                   | Get learners with different parameter combinations.                                   |
| [`DataOp.skb.iter_learners_randomized`](generated/skrub.DataOp.skb.iter_learners_randomized.md#skrub.DataOp.skb.iter_learners_randomized) | Get learners with different parameter combinations.                                   |
| [`DataOp.skb.make_grid_search`](generated/skrub.DataOp.skb.make_grid_search.md#skrub.DataOp.skb.make_grid_search)                         | Find the best parameters with grid search.                                            |
| [`DataOp.skb.make_learner`](generated/skrub.DataOp.skb.make_learner.md#skrub.DataOp.skb.make_learner)                                     | Get a skrub learner for this DataOp.                                                  |
| [`DataOp.skb.make_randomized_search`](generated/skrub.DataOp.skb.make_randomized_search.md#skrub.DataOp.skb.make_randomized_search)       | Find the best parameters with randomized search.                                      |
| [`DataOp.skb.mark_as_X`](generated/skrub.DataOp.skb.mark_as_X.md#skrub.DataOp.skb.mark_as_X)                                              | Mark this DataOp as being the `X` table.                                              |
| [`DataOp.skb.mark_as_y`](generated/skrub.DataOp.skb.mark_as_y.md#skrub.DataOp.skb.mark_as_y)                                              | Mark this DataOp as being the `y` table.                                              |
| [`DataOp.skb.match`](generated/skrub.DataOp.skb.match.md#skrub.DataOp.skb.match)                                                          | Select based on the value of a DataOp.                                                |
| [`DataOp.skb.preview`](generated/skrub.DataOp.skb.preview.md#skrub.DataOp.skb.preview)                                                    | Get the value computed for previews (shown when printing the DataOp).                 |
| [`DataOp.skb.report`](generated/skrub.DataOp.skb.report.md#skrub.DataOp.skb.report)                                                       | Generate a full report of the DataOp's evaluation.                                    |
| [`DataOp.skb.select`](generated/skrub.DataOp.skb.select.md#skrub.DataOp.skb.select)                                                       | Select a subset of columns.                                                           |
| [`DataOp.skb.set_data`](generated/skrub.DataOp.skb.set_data.md#skrub.DataOp.skb.set_data)                                                 | Get a new DataOp with the provided preview values set on the variables.               |
| [`DataOp.skb.set_description`](generated/skrub.DataOp.skb.set_description.md#skrub.DataOp.skb.set_description)                            | Give a description to this DataOp.                                                    |
| [`DataOp.skb.set_name`](generated/skrub.DataOp.skb.set_name.md#skrub.DataOp.skb.set_name)                                                 | Give a name to this DataOp.                                                           |
| [`DataOp.skb.subsample`](generated/skrub.DataOp.skb.subsample.md#skrub.DataOp.skb.subsample)                                              | Configure subsampling of a dataframe or numpy array.                                  |
| [`DataOp.skb.train_test_split`](generated/skrub.DataOp.skb.train_test_split.md#skrub.DataOp.skb.train_test_split)                         | Split an environment into training and testing environments.                          |
| [`DataOp.skb.with_scoring`](generated/skrub.DataOp.skb.with_scoring.md#skrub.DataOp.skb.with_scoring)                                     | Attach a scoring method to this DataOp.                                               |

| [`DataOp.skb.applied_estimator`](generated/skrub.DataOp.skb.applied_estimator.md#skrub.DataOp.skb.applied_estimator)   | Retrieve the estimator applied in the previous step, as a DataOp.                                                                 |
|------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| [`DataOp.skb.description`](generated/skrub.DataOp.skb.description.md#skrub.DataOp.skb.description)                     | A user-defined description or comment about the DataOp.                                                                           |
| [`DataOp.skb.id`](generated/skrub.DataOp.skb.id.md#skrub.DataOp.skb.id)                                                | A unique ID for this DataOp.                                                                                                      |
| [`DataOp.skb.is_X`](generated/skrub.DataOp.skb.is_X.md#skrub.DataOp.skb.is_X)                                          | Whether this DataOp has been marked with [`skb.mark_as_X()`](generated/skrub.DataOp.skb.mark_as_X.md#skrub.DataOp.skb.mark_as_X). |
| [`DataOp.skb.is_y`](generated/skrub.DataOp.skb.is_y.md#skrub.DataOp.skb.is_y)                                          | Whether this DataOp has been marked with [`skb.mark_as_y()`](generated/skrub.DataOp.skb.mark_as_y.md#skrub.DataOp.skb.mark_as_y). |
| [`DataOp.skb.name`](generated/skrub.DataOp.skb.name.md#skrub.DataOp.skb.name)                                          | A user-chosen name for the DataOp.                                                                                                |

| [`SkrubLearner`](generated/skrub.SkrubLearner.md#skrub.SkrubLearner)                | Learner that evaluates a skrub DataOp.                                  |
|-------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| [`ParamSearch`](generated/skrub.ParamSearch.md#skrub.ParamSearch)                   | Learner that evaluates a skrub DataOp with hyperparameter tuning.       |
| [`OptunaParamSearch`](generated/skrub.OptunaParamSearch.md#skrub.OptunaParamSearch) | Learner that evaluates a skrub DataOp with hyperparameter tuning.       |
| [`XySkrubLearner`](generated/skrub.XySkrubLearner.md#skrub.XySkrubLearner)          | Wrapper to expose a standard scikit-learn interface to a skrub learner. |

## Advanced topics

| [`core.SingleColumnTransformer`](generated/skrub.core.SingleColumnTransformer.md#skrub.core.SingleColumnTransformer)   | Base class for single-column transformers.                                    |
|------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| [`core.RejectColumn`](generated/skrub.core.RejectColumn.md#skrub.core.RejectColumn)                                    | Used by single-column transformers to indicate they do not apply to a column. |

## Configuration

| [`get_config`](generated/skrub.get_config.md#skrub.get_config)             | Retrieve current values for configuration set by [`set_config()`](generated/skrub.set_config.md#skrub.set_config).   |
|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| [`set_config`](generated/skrub.set_config.md#skrub.set_config)             | Set global skrub configuration.                                                                                      |
| [`config_context`](generated/skrub.config_context.md#skrub.config_context) | Context manager for global skrub configuration.                                                                      |

## Joining dataframes

| [`Joiner`](generated/skrub.Joiner.md#skrub.Joiner)                                        | Augment features in a main table by fuzzy-joining an auxiliary table to it.                                |
|-------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| [`AggJoiner`](generated/skrub.AggJoiner.md#skrub.AggJoiner)                               | Aggregate an auxiliary dataframe before joining it on a base dataframe.                                    |
| [`MultiAggJoiner`](generated/skrub.MultiAggJoiner.md#skrub.MultiAggJoiner)                | Extension of the [`AggJoiner`](generated/skrub.AggJoiner.md#skrub.AggJoiner) to multiple auxiliary tables. |
| [`AggTarget`](generated/skrub.AggTarget.md#skrub.AggTarget)                               | Aggregate a target `y` before joining its aggregation on a base dataframe.                                 |
| [`InterpolationJoiner`](generated/skrub.InterpolationJoiner.md#skrub.InterpolationJoiner) | Join with a table augmented by machine-learning predictions.                                               |
| [`fuzzy_join`](generated/skrub.fuzzy_join.md#skrub.fuzzy_join)                            | Perform a fuzzy (approximate) join between the left and right tables.                                      |

## Datasets

| [`datasets.fetch_bike_sharing`](generated/skrub.datasets.fetch_bike_sharing.md#skrub.datasets.fetch_bike_sharing)                                  | Fetch the bike sharing dataset (regression) available at         [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files)              |
|----------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`datasets.fetch_california_housing`](generated/skrub.datasets.fetch_california_housing.md#skrub.datasets.fetch_california_housing)                | Fetches the california housing dataset (regression), available at     [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files)         |
| [`datasets.fetch_country_happiness`](generated/skrub.datasets.fetch_country_happiness.md#skrub.datasets.fetch_country_happiness)                   | Fetch the happiness index dataset available at         [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files)                        |
| [`datasets.fetch_credit_fraud`](generated/skrub.datasets.fetch_credit_fraud.md#skrub.datasets.fetch_credit_fraud)                                  | Fetch the credit fraud dataset.                                                                                                                                                |
| [`datasets.fetch_drug_directory`](generated/skrub.datasets.fetch_drug_directory.md#skrub.datasets.fetch_drug_directory)                            | Fetches the drug directory dataset (classification), available at         [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files)     |
| [`datasets.fetch_electricity_forecasting`](generated/skrub.datasets.fetch_electricity_forecasting.md#skrub.datasets.fetch_electricity_forecasting) | Fetches the electricity usage dataset (forecasting), available at         [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files)     |
| [`datasets.fetch_employee_salaries`](generated/skrub.datasets.fetch_employee_salaries.md#skrub.datasets.fetch_employee_salaries)                   | Fetches the employee salaries dataset (regression), available at         [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files)      |
| [`datasets.fetch_flight_delays`](generated/skrub.datasets.fetch_flight_delays.md#skrub.datasets.fetch_flight_delays)                               | Fetch the flight delays dataset available at         [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files)                          |
| [`datasets.fetch_medical_charge`](generated/skrub.datasets.fetch_medical_charge.md#skrub.datasets.fetch_medical_charge)                            | Fetches the medical charge dataset (regression), available at         [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files)         |
| [`datasets.fetch_midwest_survey`](generated/skrub.datasets.fetch_midwest_survey.md#skrub.datasets.fetch_midwest_survey)                            | Fetches the midwest survey dataset (classification), available at         [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files)     |
| [`datasets.fetch_movielens`](generated/skrub.datasets.fetch_movielens.md#skrub.datasets.fetch_movielens)                                           | Fetch the movielens dataset available at         [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files)                              |
| [`datasets.fetch_open_payments`](generated/skrub.datasets.fetch_open_payments.md#skrub.datasets.fetch_open_payments)                               | Fetches the open payments dataset (classification), available at         [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files)      |
| [`datasets.fetch_toxicity`](generated/skrub.datasets.fetch_toxicity.md#skrub.datasets.fetch_toxicity)                                              | Fetch the toxicity dataset available at     [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files)                                   |
| [`datasets.fetch_traffic_violations`](generated/skrub.datasets.fetch_traffic_violations.md#skrub.datasets.fetch_traffic_violations)                | Fetches the traffic violations dataset (classification), available at         [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files) |
| [`datasets.fetch_videogame_sales`](generated/skrub.datasets.fetch_videogame_sales.md#skrub.datasets.fetch_videogame_sales)                         | Fetch the videogame sales dataset available at         [https://github.com/skrub-data/skrub-data-files](https://github.com/skrub-data/skrub-data-files)                        |
| [`datasets.get_data_dir`](generated/skrub.datasets.get_data_dir.md#skrub.datasets.get_data_dir)                                                    | Returns the directory in which skrub looks for data.                                                                                                                           |
| [`datasets.make_deduplication_data`](generated/skrub.datasets.make_deduplication_data.md#skrub.datasets.make_deduplication_data)                   | Duplicates examples with spelling mistakes.                                                                                                                                    |
| [`datasets.toy_orders`](generated/skrub.datasets.toy_orders.md#skrub.datasets.toy_orders)                                                          | Create a toy dataframe and corresponding targets for examples.                                                                                                                 |
| [`datasets.toy_products`](generated/skrub.datasets.toy_products.md#skrub.datasets.toy_products)                                                    | Generate a synthetic dataframe example of a mock product catalog.                                                                                                              |
| [`datasets.toy_cities`](generated/skrub.datasets.toy_cities.md#skrub.datasets.toy_cities)                                                          | Generate a synthetic dataframe example with a variety of column types.                                                                                                         |
| [`datasets.make_retail_events`](generated/skrub.datasets.make_retail_events.md#skrub.datasets.make_retail_events)                                  | Generate a synthetic e-commerce clickstream dataset for classification.                                                                                                        |
