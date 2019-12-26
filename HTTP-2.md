# Stream

## ID

### ID-0

A stream identifier of zero (0x0) is used for connection control messages; the stream identifier of zero cannot be used to establish a new stream.

### ID-1

HTTP/1.1 requests that are upgraded to HTTP/2 (see Section 3.2) are responded to with a stream identifier of one (0x1).  After the upgrade completes, stream 0x1 is "half-closed (local)" to the client.

Therefore, stream 0x1 cannot be selected as a new stream identifier by a client that upgrades from HTTP/1.1.

### ID-홀수(odd-numbered)

클라이언트에서 발생하는 스트림 (예: Request)

### ID-짝수(even-numbered)

서버에서 발생하는 스트림 (예: Response)

## Stream states

### half-closed

# References

- https://tools.ietf.org/html/rfc7540
- https://www.slideshare.net/vincirufus/rethiking-perftuningwithhttp2
- [HTTP/2 implementation in gRPC](https://github.com/grpc/grpc/tree/master/src/core/ext/transport/chttp2/transport)
