The [Station Exchange Format](https://github.com/c3s-data-rescue-service/dataresqc/wiki) (SEF) is a newly defined format that facilitates exchange and use of rescued data and metadata. The use of the tools in this package is much easier when the data is read from SEF files.

This function makes the creation of SEF files easier and reduces the chances of mistakes. However, it can only read an R data frame, which means that most of the conversion coding is still responsibility of the data rescuers (this job can range from trivial to very complex depending on the native data format).

SEF files look like this:

```
SEF	0.2.0
ID	Rosario_Santa_Fe
Name	Rosario de Santa Fe
Lat	-32.945
Lon	-60.333
Alt	36
Source	C3S_SouthAmerica
Link	https://data-rescue.copernicus-climate.eu/lso/1086330
Vbl	p
Stat	point
Units	hPa
Meta	Alias=Rosario|PTC=T|PGC=T|Data policy=GNU GPL v3.0|QC software=dataresqc v0.1.0
Year	Month	Day	Hour	Minute	Period	Value	Meta
1886	3	18	12	17	0	1005.14	orig=758.2mm|atb=24.8C|orig.time=8am
1886	3	18	22	17	0	866.94	orig=653.3mm|atb=25.6C|orig.time=6pm|qc=outlier
1886	3	19	12	17	0	1006.28	orig=758.6mm|atb=21.5C|orig.time=8am
1886	3	19	22	17	0	1005.43	orig=758.1mm|atb=22.9C|orig.time=6pm
1886	3	20	12	17	0	1010.00	orig=761mm|atb=18.6C|orig.time=8am
1886	3	20	22	17	0	1008.62	orig=760.5mm|atb=22.5C|orig.time=6pm
```

However, the quality controls tools currently require only SEF version, station ID, latitude, variable code, statistic, and units to be specified in the header (the other fields can be left blank). Moreover, the `Meta` column can also be left empty. The current version of the package supports only SEF v0.2.0.

SEF files can be opened in a spreadsheet (Excel and similar) with a simple double-click. For very simple data, it is in principle possible to fill them in manually (for instance, by copying data from a digitisation template).