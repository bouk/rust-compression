# http-response-compression

[![Build status](https://github.com/bouk/http-response-compression/workflows/Test/badge.svg)](https://github.com/bouk/http-response-compression/actions)
[![Crates.io](https://img.shields.io/crates/v/http-response-compression)](https://crates.io/crates/http-response-compression)
[![Documentation](https://docs.rs/http-response-compression/badge.svg)](https://docs.rs/http-response-compression)
[![License](https://img.shields.io/crates/l/http-response-compression)](LICENSE)

A Tower middleware layer for compressing HTTP response bodies.

## Features

- Supports Zstd, Brotli, Gzip, and Deflate compression
- Automatic codec selection based on `Accept-Encoding` header
- Configurable minimum body size threshold (default: 860 bytes)
- Streaming support with flush control for SSE and gRPC-web
- Preserves trailers through compression

## Usage

```rust
use http_response_compression::CompressionLayer;
use tower::ServiceBuilder;

let service = ServiceBuilder::new()
    .layer(CompressionLayer::new())
    .service(my_service);
```

With custom minimum size:

```rust
let service = ServiceBuilder::new()
    .layer(CompressionLayer::new().min_size(1024))
    .service(my_service);
```

## Compression Rules

The middleware compresses only responses whose `Content-Type` is `text/*`, or one of the other types nginx compresses with the recommended settings of NixOS (JSON, XML, JavaScript, WebAssembly, fonts, SVG and the like), Protobuf or gRPC-web.

The middleware will **not** compress responses when:

- No supported `Accept-Encoding` is present in the request
- `Content-Encoding` header is already set
- `Content-Range` header is present (range responses)
- `Content-Type` is missing or is not one of the types above, such as video, audio, most images, archives or native gRPC
- `Content-Length` is below the minimum size threshold

The middleware will **always flush** after each chunk when:

- `X-Accel-Buffering: no` header is present
- `Content-Type` is `text/event-stream`
- `Content-Type` is `application/grpc-web`

## Response Modifications

When compression is applied:

- `Content-Encoding` header is set to the codec used
- `Content-Length` header is removed (compressed size is unknown)
- `Accept-Ranges` header is removed
- `Vary` header includes `Accept-Encoding`

## License

MIT
