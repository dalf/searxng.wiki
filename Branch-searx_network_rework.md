### searx.network.client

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
    +httpx.AsyncClient client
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
