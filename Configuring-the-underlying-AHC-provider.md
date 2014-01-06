By default, the wasync's HTTP runtime, [AsyncHttpClient](https://github.com/AsyncHttpClient/async-http-client), is using the powerful Netty's framework as the HTTP processor. There might be environment where you can't use Netty. Fortunately, the AsyncHttpClient library supports two other http runtime: the GrizzlyAsyncHttpProvider.

To change provider, all you need to do is:
```java
AsyncHttpClient client = new AsyncHttpClient(new GrizzlyAsyncHttpProvider(new AsyncHttpClientConfig.Builder().build()));
```
You can also configure the default Netty Provider. As an example, you can increase the [NettyAsyncHttpProvider](http://goo.gl/pnQUkJ) default buffer size by doing:
```java
NettyAsyncHttpProviderConfig config = new NettyAsyncHttpProviderConfig();
config.setProperty(NettyAsyncHttpProviderConfig.HTTP_CLIENT_CODEC_MAX_CHUNK_SIZE, 32000);

AsyncHttpClientConfig c = new AsyncHttpClientConfig().setAsyncHttpClientProviderConfig(config).build();
AsyncHttpClient ahc = new AsyncHttpClient(new NettyAsyncHttpProvider(config));
...
Socket socket = client.create(client.newOptionsBuilder().runtime(ahc).build());
```