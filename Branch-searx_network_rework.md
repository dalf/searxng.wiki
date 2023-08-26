Architecture of `searx.network` in the branch [searx_network_rework](https://github.com/dalf/searxng/tree/searx_network_rework)

## `searx.network.client`

`HTTPClientSoftError` and `TorHTTPClient` are the two clients intended to be used by the other modules.

```mermaid
classDiagram
direction TB
class ABCHTTPClient {
    <<abstract>>
    send(self, stream, method, url, **kwargs)*
    close(self)*
    is_closed(self)*
    request(self, method, url, **kwargs)
    stream(self, method, url, **kwargs)
}

class OneHTTPClient {
    -httpx.AsyncClient client
}

class HTTPClient
class HTTPClientSoftError
class TorHTTPClient

ABCHTTPClient <|-- OneHTTPClient
ABCHTTPClient <|-- HTTPClient
HTTPClient <|-- HTTPClientSoftError
HTTPClientSoftError <|-- TorHTTPClient

HTTPClient "1" <-- "*" OneHTTPClient : one per (verify, max_redirects)

note for ABCHTTPClient "Abstract client, abstract methods in italic"
note for OneHTTPClient "Wrap a httpx.AsyncClient\nThis class deals with async code\nnot the others"
note for HTTPClient "Wrap multiple OneHTTPClient,\nsince verify and max_redirects parameters\nare set on the constructor of httpx.AsyncClient not per request"
note for HTTPClientSoftError "Check response and raise\nexception according to user configuration"
note for TorHTTPClient "HTTPClient that make sure\nit is connect through Tor"
```

## `searx.network.context`

Deal with 

* total timeout
* record HTTP runtime
* what to do when there is an HTTP error

The life time of an network context is one user query.

Various implementations define what to do when there is an exception in an engine:
* `NetworkContextRetryFunction` gets another HTTP client, and try again the whole function.
* `NetworkContextRetryDifferentHTTPClient` gets another HTTP client, and try again the query.
* `NetworkContextRetrySameHTTPClient` try again the query with the same HTTP client.

```mermaid
classDiagram
direction TB
class TimeHTTPClientWrapper {
    __init__(self, http_client: ABCHTTPClient)
}
class NetworkContext {
    <<abstract>>
    def call(self, func, *args, **kwargs)*
    def get_http_client(self)
    def get_total_time(self)
    def multi_requests(self, request_list)
}

ABCHTTPClient <|-- TimeHTTPClientWrapper

NetworkContext <|-- NetworkContextRetryFunction
NetworkContext <|-- NetworkContextRetrySameHTTPClient
NetworkContext <|-- NetworkContextRetryDifferentHTTPClient

note for TimeHTTPClientWrapper "Wrap an ABCHTTPClient and record runtime\nand set timeout according to the context"
```

Usage example (see `searx.network.__init__`):
```python
context = NetworkContextRetryFunction(...)  # or another implementation

def my_engine():
    http_client = context.get_http_client()
    ip_ifconfig = http_client.request("GET", "https://ifconfig.me/")
    print(ip_ifconfig)
    ip_myip = http_client.request("GET", "https://api.myip.com").json()["ip"]
    print(ip_myip)
    assert ip_ifconfig == ip_myip  # always true with NetworkContextRetryFunction and NetworkContextRetrySameHTTPClient

result = context.call(my_engine)
print('HTTP runtime:', context.get_total_time())
```

## `searx.network.network`

```mermaid
classDiagram
direction TB
class Network {
    get_http_client(self) -> ABCHTTPClient
    get_context(self, start_time: int, timeout: float) -> NetworkContext
}
```

* With the method `get_context`, the network class creates a `NetworkContext` per engine and per user query.
* Currently, `get_http_client` is still useful for the image proxy.

Later [`SuspendedStatus`](https://github.com/searxng/searxng/blob/0647f83a3ea3ce2bd8c5f5fc59bb676be2a790e2/searx/search/processors/abstract.py#L24-L57) can be by `ABCHTTPClient`, and updated by the instances of `NetworkContext`, so a broken proxy can be skipped.

---

In the current master branch, there are multiple HTTP client per (proxy, IP address), see:
* https://github.com/searxng/searxng/blob/0647f83a3ea3ce2bd8c5f5fc59bb676be2a790e2/searx/network/network.py#L219-L228 
* https://github.com/searxng/searxng/blob/0647f83a3ea3ce2bd8c5f5fc59bb676be2a790e2/searx/network/network.py#L265-L267
* https://github.com/searxng/searxng/blob/0647f83a3ea3ce2bd8c5f5fc59bb676be2a790e2/searx/network/network.py#L182-L207

This make the recording the status per (proxy, IP address) difficult.

Also, in the current master branch, the class `Network` send the HTTP request using a httpx.AsyncClient directly, dealing with the retry mechanism. In the branch searx_network_rework, this has been delegate to the modules `searx.network.client` and `searx.network.context`.

## `searx.network.__init__`

As before, inside the engine we don't care about the Network, NetworkContext:
* `searx.network.get(...)` will use the right thing according to the context.

```python
def call(func: Callable[P, R], *args, **kwargs) -> R
  """Forward the call to the call method of the current NetworkContext.
  --> func might be called multiple times according to the retry mechanism.

  Crash if there is no current NetworkContext
  """

def context_for_thread(network_name: str, start_time: int, timeout: float)
  """Create a `NetworkContext` using the `Network` named `network_name`.
  """

def request(method, url, **kwargs) -> httpx.Response:
  """Use the current NetworkContext to send the request or use a ABCHTTPClient from the default Network
  """

def multi_requests(request_list: List["Request"]) -> List[Union[httpx.Response, Exception]]:
  """Use the current NetworkContext to send the requests

  Crash if there is no current NetworkContext
  """
```

## `searx.search.processors.online.OnlineProcessor`

https://github.com/dalf/searxng/blob/6992afe3eee633bdd6c0b7da6e8c61b91e9007b7/searx/search/processors/online.py#L46-L48

https://github.com/dalf/searxng/blob/6992afe3eee633bdd6c0b7da6e8c61b91e9007b7/searx/search/processors/online.py#L154-L158

```python
class OnlineProcessor(EngineProcessor):

    ...

    def initialize(self):
        with searx.network.context_for_thread(self.engine_name, default_timer(), self.engine.timeout):
            searx.network.call(super().initialize)

    ...

    def search(self, query, params, result_container, start_time, timeout_limit):
        try:
            with searx.network.context_for_thread(self.engine_name, start_time, timeout_limit):
                # send requests and parse the results
                search_results = searx.network.call(self._search_basic, query, params)
                # extend_container in the network context to get the HTTP runtime
                self.extend_container(result_container, start_time, search_results)
    ...
```

## searx.webapp.image_proxy

```python
@app.route('/image_proxy', methods=['GET'])
def image_proxy():
        ...
        network = get_network('image_proxy')
        http_client = network.get_http_client()
        resp = http_client.stream(method='GET', url=url, headers=request_headers, allow_redirects=True, timeout=30)
        ...
```

Here no `NetworkContext` = no retry mechanism.
May be, it would be better to keep the `NetworkContext` and add `NetworkContextOneShot` class (`NetworkContext` without retry)--> so there is one way to use a `Network`.