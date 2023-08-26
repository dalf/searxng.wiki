```mermaid
classDiagram
namespace searx_network_client {
    class ABCHTTPClient {
        <<abstract>>
        send(self, stream: bool, method: str, url: str, **kwargs) -> httpx.Response
        close(self)
        is_closed(self) -> bool
        request(self, method, url, **kwargs) -> httpx.Response
        stream(self, method, url, **kwargs) -> httpx.Response
    }

    class OneHTTPClient
    class HTTPClient
    class HTTPClientSoftError
    class TorHTTPClient
}

namespace searx_network_context {
    class TimeHTTPClientWrapper
}


ABCHTTPClient <|-- OneHTTPClient
ABCHTTPClient <|-- HTTPClient
HTTPClient <|-- HTTPClientSoftError
HTTPClientSoftError <|-- TorHTTPClient
ABCHTTPClient <|-- TimeHTTPClientWrapper

HTTPClient "1" <-- "*" OneHTTPClient : one per (verify, max_redirects)

note for ABCHTTPClient "Abstract client, the send method must be defined"
note for OneHTTPClient "Wrap a httpx.AsyncClient"
note for HTTPClient "Wrap multiple OneHTTPClient,\nsince verify and max_redirects is set\non the client not per request"
note for HTTPClientSoftError "Check response and raise\nexception according to user configuration"
note for TorHTTPClient "HTTPClient that make sure\nit is connect through Tor"
note for TimeHTTPClientWrapper "Wrap a ABCHTTPClient,\nset timeout, record runtime"
```