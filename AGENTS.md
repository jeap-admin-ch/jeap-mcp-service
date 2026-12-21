# AGENTS.md

Guidance for coding agents working on this repository. To *use* the server, read [README.md](README.md) and
[docs/](docs/) instead.

`jeap-mcp-service` is a jEAP MCP server built as a library, not a deployable. It exposes a fixed set of `jeap_*`
tools and the `jeap-docs://` resources over Streamable HTTP, so AI coding agents can look up jEAP source, examples
and documentation. Most tools proxy to an upstream `project-rag` MCP server that each instance connects over
stdio. The docs tool and the resources read the filesystem.

- `jeap-mcp-service-web` holds all the code. It is a plain library jar: no `spring-boot-maven-plugin`, no main class,
  no `Dockerfile`.
- `jeap-mcp-service-instance` is a code-free parent pom that depends on `jeap-mcp-service-web`.
- Instance repositories inherit from it, set the main class (`ch.admin.bit.jeap.mcp.Application`) and own the
  `Dockerfile`. [docs/deployment.md](docs/deployment.md) is the contract that `Dockerfile` must meet.

## Build and test

```bash
./mvnw verify    # full build with all tests; no Docker needed
```

`McpServerIT` and the other ITs boot the server on a random port and drive it over HTTP with `McpClientHarness`
(the Streamable HTTP handshake), with the docs pointed at fixtures under `src/test/resources/`. Two ITs are opt-in,
and the README shows how to run them:

- `JeapRagToolsIT`: only with `MCP_CLIENT_TEST=true`, against a local `project-rag`.
- `JeapDocsIT`: only with `SERVER_IMAGE`, against a server image started with Testcontainers.

## Security: the tools are anonymous

`McpSecurityConfig` permits everything under `/mcp/**`. The endpoint is deliberately unauthenticated, and each
instance gates it with its network or gateway. Everything else falls through to the jEAP security starter. So
treat every tool argument as hostile input:

- **Never proxy the upstream tools.** Never set `spring.ai.mcp.client.toolcallback.enabled=true` or
  `spring.ai.mcp.server.expose-mcp-client-tools`. Either would publish every raw `project-rag` tool, including write
  tools such as `index_codebase` and `clear_index`. The `jeap_*` wrappers in `JeapRagTools` are the only allowed
  surface. Only convention enforces this, not code.
- **Argument limits live only in `JeapRagProperties`** (`jeap.mcp.rag.*`). It clamps a non-positive `limit` or
  `depth` to `null`, so the upstream applies its own default: some upstream tools treat a non-positive value as
  unlimited. It rejects over-long text, oversized lists and over-long list elements with a
  `JeapToolValidationException` and never truncates silently. Tool methods use
  `ragProperties.validate(TOOL_X, metrics, () -> { ... })`, which also records the rejection metric.
- **`file_path` must stay inside the source root.** `project-rag` reads any `file_path` it is given, so
  `RagFilePathPolicy` is what keeps it from being an anonymous arbitrary-file-read. It rejects a relative path,
  because `project-rag` would resolve it against its own working directory, and a path outside
  `JeapDocsProperties#docsRoot()`. It checks lexically on purpose (see its Javadoc), so a contained but wrong path
  still gets `project-rag`'s own "not found".
- **Docs paths** (the `jeap_get_document` tool and the `jeap-docs://` resources) go through `DocsReader` and
  `DocPathPolicy`: allow-listed, no absolute paths, no `..`.
- **Log caller input only through `LogSanitizer`**, including every value derived from it. This covers the
  Unicode line separators that `\p{Cntrl}` misses, so a caller cannot forge log lines.
- **Rejected input is logged at `warn`, not `error`.** An anonymous caller can produce it in any volume. Keep
  `error` for real server faults, such as a missing docs root, so error-rate alerting stays meaningful.
- **`McpRequestSizeFilter`** rejects an oversized `/mcp/**` body with `413` before it is parsed
  (`jeap.mcp.max-request-body-bytes`). The argument limits bound single fields, not the request body.

## Upstream calls

- The upstream client is the one whose client-info name is `<spring.ai.mcp.client.name> - project-rag`. With the
  client enabled but not connected, the startup fails. With the client disabled, calls fail with an
  `IllegalStateException`.
- `UpstreamRagInvoker.call` retries with a plain `RetryTemplate` (`jeap.mcp.upstream.retry.*`), because the SDK's
  stdio transport throws a transient "Failed to enqueue message" under back-pressure. It does not retry an
  `IllegalStateException`, which is a misconfiguration.
- Do not use `@Retryable` on the `@Tool` methods. They validate and clamp the arguments and record metrics first,
  and a retry around them would repeat that on every attempt.
- `JeapRagTools` creates its `UpstreamRagInvoker` in its constructor, not as a bean. The split keeps transport and
  metrics out of the class that shapes the arguments.

## Metrics

`McpMetrics` must never throw. A result chunk that fails to parse increments a parse-failure counter instead of
failing the tool call. The series are listed in [docs/metrics.md](docs/metrics.md).
