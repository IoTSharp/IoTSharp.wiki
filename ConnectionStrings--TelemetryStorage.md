# How to write ConnectionStrings's TelemetryStorage ?


## TDengine

`"TelemetryStorage": "DataSource=taos;DataBase=IoTSharp;Username=root;Password=taosdata;Port=6030",`
More info click to https://github.com/maikebing/Maikebing.EntityFrameworkCore.Taos

## InfluxDB 2.0 

` "TelemetryStorage": "http://localhost:8086/?org=iotsharp&bucket=iotsharp-bucket&token=iotsharp-token&&latest=-72h"`

latest is an IotSharp-only configuration item that determines when the latest data is taken.  
like this ：
`from(bucket: ""{_bucket}"")`
**`|> range(start: 72h)`**
  `|> filter(fn: (r) => r[""_measurement""] == ""TelemetryData"")`
  `|> filter(fn: (r) => r[""DeviceId""] == ""{deviceId}"")`
  `|> last()");`

More info click to https://docs.influxdata.com/influxdb/v2.0/query-data/get-started/query-influxdb/#2-specify-a-time-range

