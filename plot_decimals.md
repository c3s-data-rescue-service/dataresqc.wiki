This function plots the distribution of decimals for each year. It is particularly suited for temperature data, but it can be used with any variable (some pre-processing might be necessary for bounded variables, e.g. removing the zeros in precipitation data).

The distribution of the decimals can provide precious hints on the actual instrumental resolution, changes of observer, transcription errors, etc.

The function produces a pdf that looks like the following:

![Output of plot_decimals](https://github.com/c3s-data-rescue-service/dataresqc/blob/master/data-raw/wiki/Manual.png)

Note that if the record is longer than 30 years, the plot is split over multiple panels.

This function was developed in the framework of the [DECADE](http://www.geography.unibe.ch/research/climatology_group/research_projects/decade/index_eng.html) project. Further information on frequent systematic errors can be found here:

Hunziker, S., Gubler, S., Calle, J., Moreno, I., Andrade, M., Velarde, F., Ticona, L., Carrasco, G., Castellón, Y., Oria, C., Croci-Maspoli, M., Konzelmann, T., Rohrer, M., and Brönnimann, S.: Identifying, attributing, and overcoming common data quality issues of manned station observations, International Journal of Climatology, 37, 4131-4145, 2017. DOI: [10.1002/joc.5037](https://doi.org/10.1002/joc.5037).

Hunziker, S., Brönnimann, S., Calle, J., Moreno, I., Andrade, M., Ticona, L., Huerta, A., and Lavado-Casimiro, W.: Effects of undetected data quality issues on climatological analyses, Climate of the Past, 14, 1-20, 2018. DOI: [10.5194/cp-14-1-2018](https://doi.org/10.5194/cp-14-1-2018).