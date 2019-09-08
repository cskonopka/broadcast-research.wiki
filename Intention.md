Design data-mining programs intended to generate content and analysis files using source content from the *edits* folder from 2015 - present. Source content (.mp4) information is acquired using FFprobe and ImagickMagick's *identify* program and saved as monthly .csv files. Then, use *cat* to concatenate all of the .csv files into a singular master file. 

``` 
Note: CSV files have no headers. The headers for each CSV type is defined in the "Types of Data" section below. 
```