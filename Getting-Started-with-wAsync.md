### Which framework are you using?
The wAsync library can be used with any WebSocket/Asynchronous framework like [Atmosphere](), [Node.js]() or [Vert.x]() etc. Framework. wAsync is fully asynchronous and non blocking.

#### Creating the client
The first steps is to decide which clients to use. With version 1.0, 3 clients are available:
* Default: Works with all frameworks, no specific framework/protocol information.
* Atmosphere: Specific client that support the Atmosphere Protocol.
* Serial: A client that serialize messages so the server receive messages in the order they were send by the client.

The client instance is obtained by doing:
```java
// Default, works with all framework
Client client = ClientFactory.getDefault().newClient();

// Atmosphere
AtmosphereClient client = ClientFactory.getDefault().newClient(AtmosphereClient.class);

// Serial
SerializedClient client = ClientFactory.getDefault().newClient(SerializedClient.class);
```
If your application doesn't use any framework specific configuration, it is recommended to just do:
```java
// Default, works with all framework
Client client = ClientFactory.getDefault().newClient();

// Atmosphere
Client client = ClientFactory.getDefault().newClient(AtmosphereClient.class);

// Serial
Client client = ClientFactory.getDefault().newClient(SerializedClient.class);

```
[Top](#Top)
#### Creating the Request
##### RequestBuilder
Next steps is to create the [Request]() object. First, you needs to obtains a [RequestBuilder]()
```java
RequestBuilder requestBuilder = client.newRequestBuilder()
                .method(Request.METHOD.GET)
                .uri("http://127.0.0.1:8080)
                .transport(Request.TRANSPORT.WEBSOCKET)
                .transport(Request.TRANSPORT.STREAMING);
```
If you are using specific Client implementation, extra methods are available. For example:
```java
RequestBuilder requestBuilder = client.newRequestBuilder()
                .method(Request.METHOD.GET)
                .uri("http://127.0.0.1:8080)
**                .trackMessageLength(true)**
                .transport(Request.TRANSPORT.WEBSOCKET)
                .transport(Request.TRANSPORT.STREAMING);
```
The above will add support for the message's length feature of the Atmosphere Protocol. 
[Top](#Top)
##### Encoder
You may want to encode messages before they are getting sent to the remote server. An [Encoder]() is defined as:
```java
public interface Encoder<U, T> {
    T encode(U s);
}
```
For example, the following encoder will encode a Message's instance into a Reader 
```java
requestBuilder.encoder(
  new Encoder<Messsage, Reader>() {
     @Override
     public Reader encode(Message s) {
        return writeValueAsReader(s);
     }
}))
```
Another example is to use the [Jackson]() library for encoding object:
```java
requestBuilder.encoder(
  new Encoder<Message, String>() {
    @Override
    public String encode(Message data) {
        try {
            return mapper.writeValueAsString(data);
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
))
```
You can add more that one Encoder for different classes, and you can also chain Encoder, e.g one Encoder result will be used by another encoder:
```java
requestBuilder.encoder(
   new Encoder<String, POJO>() {
        @Override
        public POJO encode(String s) {
            return new POJO("<-" + s + "->");
        }
    })
    .encoder(new Encoder<POJO, Reader>() {
        @Override
        public Reader encode(POJO s) {
            return new StringReader(s.message);
        }
    })
```
[Top](#Top)
##### Decoder
When the library receives a message from a remote server, it is possible to decode the received message into another object. The resulting object will be used by the library to invoke it's associated [Function](). A [Decoder]() is defined as:
```java
public interface Decoder<U, T> {

    T decode(Event e, U s);

}
```
The library always invokes Decoders with some information about the underlying connection life cycle. The [Event]() enum can be used to decode messages based on the state of the connection. Supported event are:
```
    /**
     * This event is fired when the connection is open. This event is only fired once.
     */
    OPEN,

    /**
     * This event is fired when the connection gets closed. This event is only fired once.
     */
    CLOSE,

    /**
     * This event is fired every time a new message is received.
     */
    MESSAGE,

    /**
     * This event is fired every time the connection re-opened
     */
    REOPENED,

    /**
     * This event is fired when unexpected error happens. This event is only fired once.
     */
    ERROR,

    /**
     * This event is fire when the response's status is received. This event is only fired once.
     */
    STATUS,

    /**
     * This event is fire when the response's headers is received. This event is only fired once.
     */
    HEADERS,

    /**
     * This event is fire when the response's bytes are received.
     */
    MESSAGE_BYTES,

    /**
     * This event is fire when the connection has been established. The Transport propagated is the one that worked.
     * This event is only fired once.
     */
    TRANSPORT
```
For example, when the connection is established, you can define a [Function]() that will be called as a result of a Decoder:
```java
        Client client = ClientFactory.getDefault().newClient();
        RequestBuilder request = client.newRequestBuilder()
                .method(Request.METHOD.GET)
                .uri(targetUrl + "/suspend")                
                .decoder(new Decoder<String, ConnectionOpen>() {
                    @Override
                    public ConnectionOpen decode(Event e, String s) {
                        if (e.equals(Event.OPEN)) {
                           return new ConnectionOpen(s);
                        }
                    }
                })
                .transport(Request.TRANSPORT.WEBSOCKET);

        final Socket socket = client.create();
        socket.on(Event.OPEN.name(), new Function<ConnectionOpen>() {
            @Override
            public void on(ConnectionOpen t) {
                // The Connection is opened
                socket.fire("some message");
            }
        })
```