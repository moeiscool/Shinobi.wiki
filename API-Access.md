Your `[API KEY]` can be found in `API` in the dashboard menu. Responses to HTTP Requests return as `JSON` strings. *Group key for the default user is `2Df5hBE`*.

*`[API KEY]` Can also be your logged in auth_token as well as the API Access key.*

**Get all monitors**
```
http://xxx.xxx.xxx.xxx/[API KEY]/monitor/[GROUP KEY]
```

**Get a single monitor by ID**
```
http://xxx.xxx.xxx.xxx/[API KEY]/monitor/[GROUP KEY]/[MONITOR ID]
```

**Get videos for group key**
```
http://xxx.xxx.xxx.xxx/[API KEY]/videos/[GROUP KEY]
```

**Get videos for monitor ID** - this is how the calendar gets video rows.
```
http://xxx.xxx.xxx.xxx/[API KEY]/videos/[GROUP KEY]/[MONITOR ID]
```

**Get video file** - this is how video files are served in the dashboard.
```
http://xxx.xxx.xxx.xxx/[API KEY]/videos/[GROUP KEY]/[MONITOR ID]/[FILENAME]
```