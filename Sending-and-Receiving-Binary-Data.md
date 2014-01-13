To send and receive binary data using wAsync, you need to set the [RequestBuilder](http://atmosphere.github.io/wasync/apidocs/org/atmosphere/wasync/RequestBuilder.html)'s content-type to
```java
request = client.newRequestBuilder()
                .method(Request.METHOD.GET)
                **.header("Content-Type", "application/octet-stream")**
...
Then you can define a [Decoder](http://atmosphere.github.io/wasync/apidocs/org/atmosphere/wasync/Decoder.html) that accept `bytes`
```java
socket.on("message", new Function<byte[]>() {
        @Override
        public void on(byte[] message) {
           ...
        }
})
```