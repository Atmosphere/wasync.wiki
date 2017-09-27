To send and receive binary data using wAsync, you need to set the [RequestBuilder](http://atmosphere.github.io/wasync/apidocs/org/atmosphere/wasync/RequestBuilder.html)'s content-type to
```java
request = client.newRequestBuilder()
                .method(Request.METHOD.GET)
                **.header("Content-Type", "application/octet-stream")**
```
You must add this header, because Atmosphere ignore content-type 
```
X-Atmosphere-Binary: true
```
[See Atmosphere](https://github.com/Atmosphere/atmosphere/wiki/Sending-Binary-Data-with-WebSocket)

Starting with 1.3.0, you can also set the `OptionsBuilder.binary(true)` in order to turn on binary support
```java
socket = client.create(client.newOptionsBuilder().binary(true).build());
``` 

Then you can define a [Decoder](http://atmosphere.github.io/wasync/apidocs/org/atmosphere/wasync/Decoder.html) that accept `bytes`
```java
socket.on("message", new Function<byte[]>() {
        @Override
        public void on(byte[] message) {
           ...
        }
})
```