Your `[API KEY]` can be found in `API` in the dashboard menu. Responses to HTTP Requests return as `JSON` strings. *Group key for the default user is `2Df5hBE`*.

*`[API KEY]` Can also be your logged in auth_token as well as the API Access key.*

# Update Shinobi from this repository
This overwrites **camera.js**, **web**, and **UPDATE.sh** 
```
http://xxx.xxx.xxx.xxx/[API KEY]/update/[UPDATE KEY]
```

# Embedding Streams
Embedding a websocket stream can be done through an iframe or using a GET request. You can even proxy it through another web engine because the embed URL will only start a stream after it gets the websocket library.
```
http://xxx.xxx.xxx.xxx/[API KEY]/embed/[GROUP KEY]/[MONITOR ID]
```

You can `add jQuery` with this method.
```
http://xxx.xxx.xxx.xxx/[API KEY]/embed/[GROUP KEY]/[MONITOR ID]/jquery
```
It's good for :
- Direct access from a `browser tab`
- In an `iframe`
- On a page `without jQuery`

You can embed with jQuery like this
```
$.get('http://xxx.xxx.xxx.xxx/[API KEY]/embed/[GROUP KEY]/[MONITOR ID]',function(data){ $('body').append(data) })
```

You can use it in an iframe like this
```
<iframe src="http://xxx.xxx.xxx.xxx/[API KEY]/embed/[GROUP KEY]/[MONITOR ID]/jquery|fullscreen"></iframe
```

You **cannot** use the URL like this
```
<img src="http://xxx.xxx.xxx.xxx/[API KEY]/embed/[GROUP KEY]/[MONITOR ID]">
```

**Embedding on WordPress?** You may need to set jQuery like this before the embed code for the feature to work.
```
$=jQuery
```

# Get all monitors
```
http://xxx.xxx.xxx.xxx/[API KEY]/monitor/[GROUP KEY]
```

# Get all started monitors
```
http://xxx.xxx.xxx.xxx/[API KEY]/smonitor/[GROUP KEY]
```

# Get a single monitor by ID
```
http://xxx.xxx.xxx.xxx/[API KEY]/monitor/[GROUP KEY]/[MONITOR ID]
```

# Get videos for group key
```
http://xxx.xxx.xxx.xxx/[API KEY]/videos/[GROUP KEY]
```

# Get videos for monitor ID
this is how the calendar gets video rows.
```
http://xxx.xxx.xxx.xxx/[API KEY]/videos/[GROUP KEY]/[MONITOR ID]
```

# Get video file
this is how video files are served in the dashboard.
```
http://xxx.xxx.xxx.xxx/[API KEY]/videos/[GROUP KEY]/[MONITOR ID]/[FILENAME]
```


# Set mode of camera (Record, Watch, or Stop) from HTTP
or set to a mode for a period of time before automatically stops.

```
http://xxx.xxx.xxx.xxx/[API KEY]/monitor/[GROUP KEY]/[MONITOR ID]/[MODE]/[TIME]/[TIME INTERVAL]
```

Here is an example of setting the mode to **record** on a camera with ID **bunny** under group key **2Df5hBE**. It will stay in this mode until changed.

```
http://xxx.xxx.xxx.xxx/XXXXXXXXXXXXXXXXX/monitor/2Df5hBE/bunny/record
```

Setting the mode to **record** on a camera with ID **bunny** for **10 minutes** under group key **2Df5hBE**. It will automatically return to **Disabled** itself after **10 minutes**.

```
http://xxx.xxx.xxx.xxx/XXXXXXXXXXXXXXXXX/monitor/2Df5hBE/bunny/record/10/min
```

**[MODE]** can be one of the following. 
```
stop, start, record
```
```
stop = Disabled
start = Watch-Only
record = Record
```
**[TIME INTERVAL]** can be left blank to use *seconds* or one of the following.
```
min, minute, minutes, hr, hour, hours, day, or days
```