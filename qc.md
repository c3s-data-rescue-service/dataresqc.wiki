This is a wrapper that executes sequentially the following functions:

* [climatic_outliers](climatic_outliers)
* [internal_consistency](internal_consistency)
* [temporal_coherence](temporal_coherence)
* [daily_repetition](daily_repetition)
* [duplicate_dates](duplicate_dates)
* [daily_out_of_range](daily_out_of_range)
* [subdaily_out_of_range](subdaily_out_of_range)
* [subdaily_repetition](subdaily_repetition)
* [duplicate_times](duplicate_times)
* [wmo_time_consistency](wmo_time_consistency)
* [impossible_values](impossible_values)
* [wmo_gross_errors](wmo_gross_errors)
* [duplicate_columns](duplicate_columns)

The input can consist of multiple stations with multiple variables. Which functions are actually executed depends on the input data (e.g., sub-daily functions will not be applied if only daily data are given); they are printed to the screen during the execution.

The functions are run with default parameters. It is not possible to change the parameters when using the function ``qc``. Moreover, no plots are produced.

