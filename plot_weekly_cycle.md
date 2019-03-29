This function applies a [binomial test](https://en.wikipedia.org/wiki/Binomial_test) to daily precipitation data in order to detect significant weekly cycles in the precipitation frequency. This can happen for manual rain gauges, for example, when the observers do not measure on weekends: in this case, there will be an anomalous low number of wet Saturdays and/or Sundays and often a high number of wet Sundays/Mondays.

The function produces two types of plots. The first plot is referred to a single station and shows the frequency of wet days for each weekday. Frequencies that are significantly different from what expected in a random distribution are plotted in red:

![Weekly cycle](https://github.com/c3s-data-rescue-service/dataresqc/blob/master/data-raw/wiki/weekly.png)

The second plot gives an overview for the whole dataset on an annual scale:

![Weekly cycle overview](https://github.com/c3s-data-rescue-service/dataresqc/blob/master/data-raw/wiki/weekly2.png)

This function was developed in the framework of the [DECADE](http://www.geography.unibe.ch/research/climatology_group/research_projects/decade/index_eng.html) project. Further information on frequent systematic errors can be found here:

Hunziker, S., Gubler, S., Calle, J., Moreno, I., Andrade, M., Velarde, F., Ticona, L., Carrasco, G., Castellón, Y., Oria, C., Croci-Maspoli, M., Konzelmann, T., Rohrer, M., and Brönnimann, S.: Identifying, attributing, and overcoming common data quality issues of manned station observations, International Journal of Climatology, 37, 4131-4145, 2017. DOI: [10.1002/joc.5037](https://doi.org/10.1002/joc.5037).

Hunziker, S., Brönnimann, S., Calle, J., Moreno, I., Andrade, M., Ticona, L., Huerta, A., and Lavado-Casimiro, W.: Effects of undetected data quality issues on climatological analyses, Climate of the Past, 14, 1-20, 2018. DOI: [10.5194/cp-14-1-2018](https://doi.org/10.5194/cp-14-1-2018).