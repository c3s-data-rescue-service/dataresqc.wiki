Data to be digitized has often a tabular structure, so one of the most common errors when keying data manually is to copy from the wrong column or row. This usually results in a duplication of the data that can be detected by the ```duplicate_columns``` function.

The following figure shows an example of a keying error resulting in a duplicated column:

![](https://github.com/c3s-data-rescue-service/dataresqc/blob/master/data-raw/wiki/duplicate_columns.png)

This test makes sense when different observation times are organized in different columns/rows (for sub-daily data), or when each column/row represents a different month (for daily data).
