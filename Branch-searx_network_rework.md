## searx.network.client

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

## searx.network.context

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

## searx.network.network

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

In the current master branch, there are multiple HTTP client per (proxy, IP address), see:
* https://github.com/searxng/searxng/blob/0647f83a3ea3ce2bd8c5f5fc59bb676be2a790e2/searx/network/network.py#L219-L228 
* https://github.com/searxng/searxng/blob/0647f83a3ea3ce2bd8c5f5fc59bb676be2a790e2/searx/network/network.py#L265-L267
* https://github.com/searxng/searxng/blob/0647f83a3ea3ce2bd8c5f5fc59bb676be2a790e2/searx/network/network.py#L182-L207

This make the recording the status per (proxy, IP address) difficult.
