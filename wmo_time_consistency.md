This function returns those observations whose difference from the previous or next observation exceeds the limits for suspect values recommended by the guidelines of the World Meteorological Organization:

![WMO limits for temporal consistency](https://github.com/c3s-data-rescue-service/dataresqc/raw/master/data-raw/wiki/wmo_time.jpg)

![Interpolated limits for temporal consistency](https://github.com/c3s-data-rescue-service/dataresqc/raw/master/data-raw/wiki/wmo_time2.jpg)

This test can be applied to sub-daily series of air temperature, dew point temperature, and pressure. Note that the observation times must be known.

### Reference
WMO, 1993: Chapter 6 - Quality Control Procedures. In: Guide on the Global Data-processing System, No. 305, World Meteorological Organization, Geneva. ISBN 92-63-13305-0.