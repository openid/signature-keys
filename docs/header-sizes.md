# Key, Signature, and Header Sizes

This document holds the measurements and platform limits behind [Key, Signature, and Header Sizes](https://openid.github.io/signature-keys/main.html#pqc-sizes) and [Why RS256 and ML-DSA-65 Are Mandatory to Implement](https://openid.github.io/signature-keys/main.html#why-mti-algorithms) in OpenID Signature Keys 1.0. The specification summarizes them; the full tables are here.

## Algorithm costs

| Algorithm | Public key | Signature | Key generation | Sign | Verify |
|---|--:|--:|--:|--:|--:|
| `Ed25519` | 32 B | 64 B | 14.5 µs | 14.2 µs | 31.9 µs |
| `ES256` | 64 B | 64 B | 9.5 µs | 11.8 µs | 31.3 µs |
| `RS256` (2048) | 259 B | 256 B | 20.2 ms | 292 µs | 9.2 µs |
| `RS256` (3072) | 387 B | 384 B | 58.2 ms | 848 µs | 17.5 µs |
| `ML-DSA-44` | 1,312 B | 2,420 B | 41.5 µs | 170 µs | 44.3 µs |
| `ML-DSA-65` | 1,952 B | 3,309 B | 77.2 µs | 300 µs | 67.3 µs |
| `ML-DSA-87` | 2,592 B | 4,627 B | 103 µs | 354 µs | 106 µs |

- **Setup.** Node.js 24.22.0 `node:crypto` with OpenSSL 3.5.8 on an Apple M5 Max, single thread. Times are medians over 2,000 sign and verify runs and 40–500 key generations.
- **Sizes.** Raw bytes, before encoding. The RSA public key size counts `n` and `e`.
- **Portability.** Absolute times depend on the machine and the library. The ordering between algorithms carries over.

## Request sizes

A jwt-scheme request carries three signature fields:

- `Signature-Key`, holding the assertion, which carries the issuer's signature and the confirmation key in `cnf.jwk`
- `Signature`, holding the request signature made with the confirmation key
- `Signature-Input`

The assertion measured is an AAuth agent token: `typ` `aa-agent+jwt`, with `iss`, `dwk`, `sub`, `ps`, `jti`, `iat`, `exp` and `cnf.jwk`. Each field counts its name and value. The total adds `Signature-Input` and a CRLF per field.

With an `ML-DSA-65` issuer key:

| Confirmation key | `Signature-Key` | `Signature` | All three fields |
|---|--:|--:|--:|
| `ML-DSA-65` | 8,335 B | 4,429 B | 12,858 B |
| `ML-DSA-44` | 7,198 B | 3,245 B | 10,537 B |
| `RS256` (2048-bit) | 5,327 B | 361 B | 5,782 B |
| `ES256` | 4,998 B | 105 B | 5,197 B |
| `Ed25519` | 4,938 B | 105 B | 5,137 B |

With an `RS256` issuer key:

| Confirmation key | `Signature-Key` | `Signature` | All three fields |
|---|--:|--:|--:|
| `ML-DSA-65` | 4,260 B | 4,429 B | 8,783 B |
| `RS256` (2048-bit) | 1,252 B | 361 B | 1,707 B |

### Default request header limits

"Per field" limits the largest single header line. "Total" limits all request headers together. The fit columns assume an `ML-DSA-65` issuer key and count only the three signature fields.

| Platform | Per field | Total | `ML-DSA-65` conf. key | `ML-DSA-44` conf. key | `RS256` conf. key |
|---|--:|--:|:-:|:-:|:-:|
| [nginx](https://nginx.org/en/docs/http/ngx_http_core_module.html) (`large_client_header_buffers`) | 8 KB | 32 KB | **over** | fits | fits |
| [Apache httpd 2.4](https://httpd.apache.org/docs/2.4/mod/core.html) (`LimitRequestFieldSize`) | 8,190 B | — | **over** | fits | fits |
| [Gunicorn](https://gunicorn.org/reference/settings/) (`limit_request_field_size`) | 8,190 B | — | **over** | fits | fits |
| [Heroku router](https://devcenter.heroku.com/articles/http-routing) | 8 KB | — | **over** | fits | fits |
| [Apache Tomcat 11](https://tomcat.apache.org/tomcat-11.0-doc/config/http.html) (`maxHttpRequestHeaderSize`) | — | 8 KB | **over** | **over** | fits |
| [Jetty 12](https://jetty.org/docs/jetty/12/operations-guide/modules/standard.html) (`requestHeaderSize`) | — | 8 KB | **over** | **over** | fits |
| [AWS API Gateway, HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-quotas.html) | — | 10 KB | **over** | **over** | fits |
| [HAProxy](https://docs.haproxy.org/3.2/configuration.html) (`tune.bufsize`) | — | 15 KB | fits | fits | fits |
| [Node.js](https://nodejs.org/api/cli.html) (`--max-http-header-size`) | — | 16 KB | fits | fits | fits |
| [IIS / HTTP.sys](https://learn.microsoft.com/en-us/troubleshoot/developer/webapps/iis/health-diagnostic-performance/httpsys-registry-windows) | 16 KB | 16 KB | fits | fits | fits |
| [AWS Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-limits.html) | 16 KB | 64 KB | fits | fits | fits |
| [AWS API Gateway, REST](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-execution-service-limits-table.html) | — | 20 KB | fits | fits | fits |
| [ASP.NET Core Kestrel](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.server.kestrel.core.kestrelserverlimits.maxrequestheaderstotalsize) | — | 32 KB | fits | fits | fits |
| [AWS CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cloudfront-limits.html) | — | 32 KB | fits | fits | fits |
| [Azure Application Gateway](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits) | — | 32 KB | fits | fits | fits |
| [Vercel](https://vercel.com/docs/errors/REQUEST_HEADER_TOO_LARGE) | 32 KB | — | fits | fits | fits |
| [Envoy](https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/filters/network/http_connection_manager/v3/http_connection_manager.proto) (`max_request_headers_kb`) | — | 60 KB | fits | fits | fits |
| [Google Cloud external ALB](https://docs.cloud.google.com/load-balancing/docs/quotas) | — | 60 KB | fits | fits | fits |
| [Azure Front Door](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits) | — | 64 KB | fits | fits | fits |
| [Fastly](https://www.fastly.com/documentation/reference/vcl/constraints-and-limitations/) | — | 69 KB | fits | fits | fits |
| [Cloudflare](https://developers.cloudflare.com/fundamentals/reference/connection-limits/) | — | 128 KB | fits | fits | fits |
| [Go net/http](https://pkg.go.dev/net/http) (`MaxHeaderBytes`) | — | 1 MB | fits | fits | fits |

Some limits on these platforms are lower than the defaults above. Azure Application Gateway allows 8 KB per field over HTTP/2, and AWS API Gateway private REST APIs allow 8,000 bytes in total; an `ML-DSA-65` confirmation key exceeds both. Cookies, `Authorization` and every other header share the same budget, so an `ML-DSA-65` confirmation key leaves 3.5 KB of the Node.js 16 KB default for everything else.

A request that exceeds a limit usually fails before the application sees it, with a bare 400 or 431, and the fix is a configuration change in infrastructure the resource developer may not control.

## Response sizes

Three response shapes were checked. Sizes are HTTP/1.1 wire bytes: the status line, `name: value` and CRLF per field, and about 600 B of other headers.

| Case | Large field(s) | Header section |
|---|---|--:|
| (a) a 401 carrying a token in a response header, such as an AAuth resource token in `AAuth-Requirement` | 5,324 B value | about 5.95 KB |
| (b) a response signed with `ML-DSA-65` | `Signature` 4,429 B, `Signature-Input` about 90 B | about 5.2 KB (6.9 KB with `ML-DSA-87`) |
| (c) a signed 401 carrying both | both of the above | about 10.5 KB (12.3 KB with `ML-DSA-87`) |

Limits were checked on 2026-12-14 against vendor documentation and source, with source links pinned to commits. "unknown" means no response limit is documented.

### Proxies, load balancers, CDNs and platforms

| Platform | Per field | Total | Setting | On exceeding | (a) | (b) | (c) |
|---|---|---|---|---|:-:|:-:|:-:|
| [nginx (proxy_pass)](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_buffer_size) | none separate; the whole status line + header block must fit in one buffer | proxy_buffer_size = one memory page (getpagesize()): 4096 B on x86_64 Linux; docs say 4k or 8k by platform | proxy_buffer_size (also sizes proxy_buffers 8 x page and proxy_busy_buffers_size 2 x max(buffer_size, buffers.size)) | 502 Bad Gateway; error log 'upstream sent too big header while reading response header from upstream' (ngx_http_upstream_next with FT_INVALID_HEADER falls through to 502 unless proxy_next_upstream invalid_header retries) | **fails** | **fails** | **fails** |
| [nginx (fastcgi / uwsgi / scgi / grpc)](https://nginx.org/en/docs/http/ngx_http_fastcgi_module.html#fastcgi_buffer_size) | none separate | one memory page (4k\|8k) | fastcgi_buffer_size / uwsgi_buffer_size / scgi_buffer_size / grpc_buffer_size | 502 (same upstream code path); grpc module uses buffer_size as its header_limit | **fails** | **fails** | **fails** |
| [Kong Gateway (OpenResty/nginx)](https://developer.konghq.com/support/how-to-solve-upstream-sent-too-big-header-while-reading-response-header-from-upstream-problem/) | none separate | nginx default: one page (4k on x86_64) | nginx_proxy_proxy_buffer_size + nginx_proxy_proxy_buffers (env KONG_NGINX_PROXY_PROXY_BUFFER_SIZE / _BUFFERS) | nginx 502; log 'upstream sent too big header' | **fails** | **fails** | **fails** |
| [Kubernetes ingress-nginx](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/configmap/#proxy-buffer-size) | none separate | 4096 B (proxy-buffer-size "4k", fixed string, not page-dependent) | ConfigMap proxy-buffer-size / annotation nginx.ingress.kubernetes.io/proxy-buffer-size (proxy-buffers-number default 4) | nginx 502 | **fails** | **fails** | **fails** |
| [Apache httpd mod_proxy_http](https://httpd.apache.org/docs/2.4/mod/mod_proxy.html#proxypass) | 8192 B per response header line (also status line) | no total size limit and no count limit in ap_proxy_read_headers | worker parameter responsefieldsize=N on ProxyPass / ProxySet / BalancerMember (httpd 2.4.34+). ProxyIOBufferSize (8192) is the I/O scratch buffer, not the header limit. | 502 Bad Gateway; log AH10124 'header size is over the limit allowed by ResponseFieldSize' | fits | fits | fits |
| [HAProxy](https://docs.haproxy.org/3.2/configuration.html#3.2-tune.bufsize) | none separate | tune.bufsize - tune.maxrewrite = 16384 - 1024 = 15360 B; also tune.http.maxhdr 101 header lines | tune.bufsize, tune.maxrewrite, tune.http.maxhdr (global) | 502 Bad Gateway (size or count) | fits | fits | fits |
| [Envoy](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/core/v3/protocol.proto#envoy-v3-api-field-config-core-v3-httpprotocoloptions-max-response-headers-kb) | HTTP/2 (nghttp2) per-field max_header_field_size_kb default 64 KB; HTTP/3 ~1024 KB per field | max_response_headers_kb: 60 KiB, 80 KiB for HTTP/1 responses; max_headers_count 100 | cluster HttpProtocolOptions.max_response_headers_kb (runtime key envoy.reloadable_features.max_response_headers_size_kb); max_headers_count | docs: 503 for size, 502 for count. Reviewer saw 502 for a 100 KB response. | fits | fits | fits |
| [Istio (Envoy sidecar / gateway)](https://istio.io/latest/docs/reference/config/istio.mesh.v1alpha1/) | Envoy default | Envoy default (60 KiB; 80 KiB HTTP/1) | no MeshConfig field; EnvoyFilter on the cluster | as Envoy | fits | fits | fits |
| [Traefik](https://github.com/traefik/traefik/blob/6b49c6ccf77487cdbf05b3ff225d0b0721797d50/pkg/server/service/transport.go#L333-L346) | none | Go net/http Transport default: 10 MiB (Traefik leaves MaxResponseHeaderBytes unset) | none exposed for response headers (entryPoints.http.maxHeaderBytes is request-only, 1 MiB) | 500 from Traefik's proxy ErrorHandler (reviewer saw 500 at 11 MB) | fits | fits | fits |
| [Caddy reverse_proxy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy#max_response_header) | none | 10 MiB | transport http { max_response_header <size> } | round-trip error to upstream; status not documented for this case | fits | fits | fits |
| [AWS Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-limits.html#http-headers-quotas) | 16 K 'single header' in quota table (direction not stated; 502 causes list only the total) | 32 K entire response header | none | 502 ('The target response header exceeded 32 K for the entire response header') | fits | fits | fits |
| [AWS API Gateway REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-execution-service-limits-table.html) | not documented | 20,480 B 'total combined size of all header values, including names, values, line terminators and whitespace'; 8,000 B for private APIs | none | not documented | fits | fits | fits if public; private APIs may fail |
| [AWS API Gateway HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-quotas.html) | not documented | response: not documented (request line + headers: 10,240 B) | none | not documented | unknown | unknown | unknown |
| [AWS CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cloudfront-limits.html#limits-general) | not documented for origin headers (1,783-char value limit applies only to custom headers added by CloudFront policies) | 32,768 B 'maximum length of a request or an origin response, including headers and query strings, but not including the body' | none | not documented (502 troubleshooting page does not list it) | fits | fits | fits |
| [Cloudflare (proxy/CDN)](https://developers.cloudflare.com/fundamentals/reference/connection-limits/) | none stated (16 KB per header before Oct 2025) | 128 KB response headers (32 KB before the 2025-10-16 change) | none | 520 ('Headers exceeding 128 KB') | fits | fits | fits |
| [Google Cloud external Application Load Balancer (global, classic, regional)](https://docs.cloud.google.com/load-balancing/docs/quotas) | not documented | 'About 128 KB' backend response header size | none | not documented | fits | fits | fits |
| [Azure Front Door (Standard/Premium; classic)](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-front-door-standard-and-premium-service-limits) | classic: 64 KB per header | Std/Premium: 64 KB total header size; 32 KB with a Private Link Service origin | none | not documented | fits | fits | fits |
| [Azure Application Gateway](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#application-gateway-limits) | HTTP/2: 8 KB per field | 32 KB 'maximum header size'; HTTP/2: 16 KB | none | not documented | fits | fits | fits |
| [Fastly (Deliver / VCL)](https://docs.fastly.com/products/network-services-resource-limits) | Compute: 128 KB per response header | 128 KB (network services page) vs 69 KB (VCL constraints page); 96 headers (~85 practical) | none | 503 'backend read error'; header count overflow gives 'Header overflow' | fits | fits | fits |
| [Heroku router](https://devcenter.heroku.com/articles/http-routing#response-validation) | 512 KB per header line; cookies 8,192 B; status line 8,192 B | not documented | none | 502 Bad Gateway with H25 in app log | fits | fits | fits |
| [Vercel](https://vercel.com/docs/errors/REQUEST_HEADER_TOO_LARGE) | not documented for responses (requests: 32 KB per header, 64 headers for Routing Middleware) | not documented | none | not documented | unknown | unknown | unknown |
| [Netlify](https://docs.netlify.com/build/functions/api/) | not documented | not documented | none | not documented | unknown | unknown | unknown |
| [Spring Cloud Gateway (WebFlux; reactor-netty upstream client)](https://docs.spring.io/spring-cloud-gateway/reference/appendix.html) | none separate | 8,192 B (property unset -> reactor-netty default) | spring.cloud.gateway.httpclient.max-header-size ('The max response header size') | upstream call fails with TooLongHttpHeaderException; client-facing status not documented | fits | fits | **fails** |

### HTTP clients

| Platform | Per field | Total | Setting | On exceeding | (a) | (b) | (c) |
|---|---|---|---|---|:-:|:-:|:-:|
| [Node.js http (client)](https://nodejs.org/api/http.html#httprequesturl-options-callback) | none separate | 16,384 B (16 KiB) since v13.13.0 / v12.26.0 (was 8 KiB) | --max-http-header-size / http.request({maxHeaderSize}) / http.maxHeaderSize (read-only) | 'error' on ClientRequest with HPE_HEADER_OVERFLOW | fits | fits | fits |
| [Node.js fetch (undici)](https://github.com/nodejs/undici/blob/main/docs/docs/api/Client.md) | none separate | 16,384 B (takes http.maxHeaderSize / --max-http-header-size) | undici Client/Agent maxHeaderSize; --max-http-header-size | fetch rejects 'TypeError: fetch failed' with cause HeadersOverflowError (UND_ERR_HEADERS_OVERFLOW) | fits | fits | fits |
| [Python http.client / urllib / urllib3 / requests](https://github.com/python/cpython/blob/e349f569254b11b5a2ec5d8ccee08ecdc51b2b2d/Lib/http/client.py#L118-L119) | 65,536 B per line (_MAXLINE) | no byte total; 100 header lines (_MAXHEADERS) | module constants http.client._MAXLINE / _MAXHEADERS (urllib3 and requests reuse http.client's parser) | http.client.LineTooLong / HTTPException('got more than 100 headers'); surfaced by urllib3/requests as ProtocolError/ConnectionError | fits | fits | fits |
| [Python httpx (httpcore + h11; h2 for HTTP/2)](https://github.com/encode/httpcore/blob/10a658221deb38a4c5b16db55ab554b0bf731707/httpcore/_sync/http11.py#L45-L63) | none separate | HTTP/1.1: 102,400 B (httpcore sets h11 max_incomplete_event_size = 100 KiB; bare h11 default is 16 KiB). HTTP/2: h2 SETTINGS_MAX_HEADER_LIST_SIZE 65,536 | httpcore HTTP11Connection.MAX_INCOMPLETE_EVENT_SIZE; h11.Connection(max_incomplete_event_size=); h2 local settings | h11 RemoteProtocolError('Receive buffer too long') -> httpx.RemoteProtocolError | fits | fits | fits |
| [Python aiohttp (ClientSession)](https://github.com/aio-libs/aiohttp/blob/f9581e1f87a82f2acf09488a38d71698a72a1c27/aiohttp/client.py#L368-L371) | 8,190 B per field (max_field_size); 8,190 B status line (max_line_size) | no byte total; 128 headers (max_headers) | ClientSession(max_field_size=, max_line_size=, max_headers=) | LineTooLong -> aiohttp.ClientResponseError / ClientPayloadError | fits | fits | fits |
| [Go net/http Transport](https://pkg.go.dev/net/http#Transport) | none | 10 MiB (10 << 20) when MaxResponseHeaderBytes is 0; HTTP/2 MaxHeaderListSize default also 10 MiB | http.Transport.MaxResponseHeaderBytes | error 'net/http: server response headers exceeded N bytes; aborted' | fits | fits | fits |
| [Java java.net.http.HttpClient](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/module-summary.html) | none separate | 393,216 B (384 kB), counted as name + value + 32 per field, all HTTP versions | system property jdk.http.maxHeaderSize (0 or negative = no limit) | java.net.ProtocolException | fits | fits | fits |
| [OkHttp (HTTP/1.1)](https://github.com/square/okhttp/blob/86886b5856552ad9f2a1276521b39ca8d767da8a/okhttp/src/commonJvmAndroid/kotlin/okhttp3/internal/-HeadersCommon.kt#L24) | none separate | 262,144 B (256 KiB) across status line and all header lines | internal constant HEADER_LIMIT | java.io.EOFException from readUtf8LineStrict (limit reached) | fits | fits | fits |
| [Apache HttpClient 5 (HttpCore 5 Http1Config)](https://github.com/apache/httpcomponents-core/blob/rel/v5.5.1/httpcore5/src/main/java/org/apache/hc/core5/http/config/Http1Config.java#L149-L150) | 8,192 B per line (maxLineLength) in HttpCore 5.4.4+ and 5.5.x; unlimited (-1) in 5.4.0 and 5.3.x and earlier | no byte total; 100 headers (maxHeaderCount) in 5.4.4+/5.5.x | Http1Config.custom().setMaxLineLength().setMaxHeaderCount(); H2Config maxHeaderListSize | MessageConstraintException (line length / header count) | fits | fits | fits |
| [Netty HttpClientCodec / HttpResponseDecoder](https://github.com/netty/netty/blob/369eea91a280e2de184bd10635871b7a214e6e01/codec-http/src/main/java/io/netty/handler/codec/http/HttpObjectDecoder.java#L52-L58) | none separate (initial line 4,096 B) | 8,192 B sum of all header lines (maxHeaderSize). HTTP/2: DEFAULT_HEADER_LIST_SIZE 8,192 (RFC 9113 counting) | maxHeaderSize constructor / HttpDecoderConfig; Http2Settings.maxHeaderListSize | TooLongHttpHeaderException('HTTP header is larger than 8192 bytes.') as a failed DecoderResult | fits | fits | **fails** |
| [reactor-netty HttpClient (Spring WebClient default connector)](https://github.com/reactor/reactor-netty/blob/9b1256680217e88814d2a8ce244e601a6f6374c2/reactor-netty-http/src/main/java/reactor/netty/http/HttpDecoderSpec.java#L29-L45) | none separate (initial line 4,096 B) | 8,192 B (HttpDecoderSpec.DEFAULT_MAX_HEADER_SIZE); HTTP/2 inherits Netty 8,192 unless Http2SettingsSpec.maxHeaderListSize is set | HttpClient.create().httpResponseDecoder(spec -> spec.maxHeaderSize(n)) | error signal with Netty TooLongHttpHeaderException (HttpClientOperations.onInboundError); WebClient emits WebClientRequestException | fits | fits | **fails** |
| [.NET HttpClient (SocketsHttpHandler / HttpClientHandler)](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.socketshttphandler.maxresponseheaderslength) | none separate | 64 KiB (MaxResponseHeadersLength = 64, units of 1024 B) | SocketsHttpHandler.MaxResponseHeadersLength / HttpClientHandler.MaxResponseHeadersLength | HttpRequestException 'The HTTP response headers length exceeded the set limit of 65536 bytes.' | fits | fits | fits |
| [curl / libcurl](https://curl.se/libcurl/c/CURLOPT_HEADERFUNCTION.html) | 100 KiB per header (CURL_MAX_HTTP_HEADER) | 300 KiB all response headers (MAX_HTTP_RESP_HEADER_SIZE), 5,000 headers | compile-time constants | CURLE_RECV_ERROR, 'Too large response headers: N > 307200' | fits | fits | fits |
| [Rust hyper 1.x / reqwest](https://github.com/hyperium/hyper/blob/fca57ce2fd06196bdae7d9911ac058cd9f9f3599/src/proto/h1/io.rs#L15-L23) | none separate | HTTP/1: read buffer max 417,792 B (8192 + 4096*100), 100 headers. HTTP/2 client: max_header_list_size 16,384 B | hyper http1 max_buf_size / max_headers, http2 max_header_list_size; reqwest ClientBuilder http1_max_headers / http2_max_header_list_size (unset = hyper defaults) | hyper::Error (Parse TooLarge) -> reqwest::Error | fits | fits | fits |
| [Chromium (Chrome, Edge) fetch/XHR](https://source.chromium.org/chromium/chromium/src/+/main:net/http/http_stream_parser.h;l=169-173) | none separate | HTTP/1.1: 256 KiB (kMaxHeaderBufSize); HTTP/2: SETTINGS_MAX_HEADER_LIST_SIZE 256 KiB | none | net::ERR_RESPONSE_HEADERS_TOO_BIG (fetch rejects with TypeError) | fits | fits | fits |
| [Firefox fetch/XHR](https://github.com/mozilla-firefox/firefox/blob/bc2fdbd38ad5ce175ed47f727f000a472b7cd242/modules/libpref/init/StaticPrefList.yaml#L15789-L15793) | none separate | HTTP/1: 393,216 B (network.http.max_response_header_size). HTTP/2: no limit in release (network.http.http2.max_header_list_size 0; 256 KiB on Nightly) | about:config prefs | network error (fetch rejects) | fits | fits | fits |

### Findings

**Fail (a), (b) and (c) at default settings, with 502.** nginx as a reverse proxy: `proxy_buffer_size` defaults to one memory page, 4 KiB on x86_64 Linux. The same default applies to `fastcgi_`, `uwsgi_`, `scgi_` and `grpc_buffer_size`, and to Kong Gateway. Kubernetes ingress-nginx fixes `proxy-buffer-size` at `4k`.

**Fail only (c).** Netty's HTTP/1.1 decoder and HTTP/2 default header list size (8,192 B total), reactor-netty `HttpClient` (the default connector for Spring WebClient), Spring Cloud Gateway (which inherits the reactor-netty default), and nginx with `proxy_buffer_size 8k`.

**Pass all three.** Everything else listed. The next-tightest defaults are HAProxy (15,360 B), Node.js `http` and `fetch` (16 KiB), and hyper/reqwest over HTTP/2 (16 KiB).

**nginx detail.**

- An oversized upstream header logs "upstream sent too big header while reading response header from upstream" and ends in 502, unless `proxy_next_upstream invalid_header` retries another upstream.
- The default is `getpagesize()`. arm64 hosts with 16 KiB or 64 KiB pages get a larger default and do not hit this.
- `proxy_buffer_size 8k` fits (a) and (b).
- (c) needs `16k`. On a 4 KiB-page host, `16k` alone stops nginx starting: the default `proxy_busy_buffers_size` becomes 32k, above the 28k (7 × 4k) that the default `proxy_buffers 8 4k` allows. Set `proxy_busy_buffers_size` to 28k or less, or enlarge `proxy_buffers` (for example `proxy_buffers 8 16k`).

**Not confirmed.** Istio inherits Envoy's defaults but documents no setting. AWS API Gateway HTTP APIs, Vercel and Netlify document no response limit. AWS does not say whether the API Gateway REST quota of 20,480 B (8,000 B for private APIs) applies to responses. Envoy's documentation says it returns 503 for oversized response headers, but a 502 has been observed.

## Reproducing

Run [`header-sizes-bench.mjs`](header-sizes-bench.mjs) with Node.js 24 or later. It prints the algorithm cost table and both request size tables.
