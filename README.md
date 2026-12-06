# xmip-core-logic

The Logic capability, the method axis (ADR-0043): a Logic technology turns a
Stream that arrived on a transport into a named operation with typed
arguments, and an operation's result back into a Stream, using a contract to
type both. Transport moves the bytes, process orders the work and contract
types the content; Logic owns which operation a Stream asks for and how its
answer or fault travels back.

Both directions are one technology. On a Receive Location it reads an
`Arrival` into an `Invocation` and writes an `Outcome` into a reply Stream;
on a Send Location it writes an `Invocation` into a `Request` and reads the
reply into an `Outcome`. A `Reply` carries `trailers` beside its headers and
body, since HTTP/2 (version 2 of the Hypertext Transfer Protocol) writes a
header block after the body and gRPC puts its
status there (ADR-0043, amendment 2026-09-25); a technology that writes none
leaves them empty.

## The technologies

Each is its own repository mounted directly under this one;
`architecture.toml` names them.

| Technology | Names an operation by |
| --- | --- |
| `soap` | the first child of the SOAP Envelope's Body, its namespace the service; SOAP 1.1 and 1.2 |
| `http-api` | the HTTP method and path, given its `operationId` by an OpenAPI document where one is bound |
| `grpc` | the path `/package.Service/Method`, its arguments one length-prefixed protobuf message, on HTTP/2 |
| `matter` | the endpoint, cluster and command path of a Matter invoke request in TLV (Tag-Length-Value) |

## Where it is called

Nowhere yet: no configuration names a Logic technology, no Location calls
one, and `xmip-service` links none. Each technology is proven by its own
tests.
