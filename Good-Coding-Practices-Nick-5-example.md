Original
```C#
var regionName = configuration.GetSection("DynamoDB").GetSection("RegionDetails")["RegionName"];
```
Improved
```C#
var dynamoDdSection = configuration.GetSection("DynamoDB");
var regionSection = dynamoDdSection.GetSection("RegionDetails");
var regionName = regionSection["RegionName"];
```