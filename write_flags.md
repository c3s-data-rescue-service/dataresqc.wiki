This function adds quality flags into a SEF file. The flags are read from the text files produced by the quality tests.

For instance, given this SEF file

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
Meta	Alias=Rosario|PTC=T|PGC=T|Data policy=GNU GPL v3.0
Year	Month	Day	Hour	Minute	Period	Value	Meta
1886	3	18	12	17	0	1005.14	
1886	3	18	22	17	0	866.94	
1886	3	19	12	17	0	1006.28	
1886	3	19	22	17	0	1005.43	
1886	3	20	12	17	0	1010.00	
1886	3	20	22	17	0	1008.62	
```

and this file produced by the function [climatic_outliers](climatic_outliers)

```
Var	Year	Month	Day	Hour	Minute	Value	Test
ta	1886	3	18	22	17	866.94	climatic_outliers
```

the new SEF file will look like this:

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
Meta	Alias=Rosario|PTC=T|PGC=T|Data policy=GNU GPL v3.0|QC software=C3S-QC v0.1
Year	Month	Day	Hour	Minute	Period	Value	Meta
1886	3	18	12	17	0	1005.14	
1886	3	18	22	17	0	866.94	qc=climatic_outliers
1886	3	19	12	17	0	1006.28	
1886	3	19	22	17	0	1005.43	
1886	3	20	12	17	0	1010.00	
1886	3	20	22	17	0	1008.62	
```