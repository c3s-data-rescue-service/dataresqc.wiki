This function produces a monthly boxplot for daily maximum and minimum temperatures, sub-daily instantaneous temperature, daily precipitation and daily or sub-daily snow cover, snow depth or fresh snow and a list of suspicious values. 

Considers as outliers all values falling outside a range with p25 - n interquartile ranges (IQR, lower bound) and p75 + n interquartile ranges (upper bound). n depends on the variable and can be modified by the user.

![](https://github.com/c3s-data-rescue-service/dataresqc/blob/master/data-raw/wiki/climatic_outliers.png)

It is recommended to open the text file together with the pdf file to easily identify the outliers.

