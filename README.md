# Awesome Goose 🪿

A curated flock of libraries, tools, and learning resources for the
[Goose programming language](https://github.com/aardappel/goose) by Wouter van Oortmerssen.
Inspired by [awesome-rust](https://github.com/rust-unofficial/awesome-rust).

Start small, know the tradeoffs, and build something worth honking about.

**[Explore the searchable directory →](https://carabistouflette.github.io/awesome-goose/)**

Search, filter by category or maintainer, save favorites on your device, and read
the choice notes. The website updates automatically from this list on every push
to `main`. [Website development and CI](docs/WEBSITE.md).

Goose and its ecosystem are young. Inclusion means a useful, documented project,
not an API stability or production-readiness promise. Check each project's compiler
revision, native dependencies, and supported platforms. Pin reviewed commits for
reproducible builds.

[How we curate](docs/CURATION.md) · [Choice notes](docs/CHOICES.md) ·
[Research trail](docs/RESEARCH.md) · [Contribute](CONTRIBUTING.md)

## Contents

- [Start here](#start-here)
- [Libraries](#libraries)
  - [Command line and configuration](#command-line-and-configuration)
  - [Data formats and text](#data-formats-and-text)
  - [Files, processes, and artifacts](#files-processes-and-artifacts)
  - [Networking and web](#networking-and-web)
  - [Databases](#databases)
  - [Cryptography](#cryptography)
  - [Ethereum and signing](#ethereum-and-signing)
  - [Numbers and scientific computing](#numbers-and-scientific-computing)
  - [Graphics](#graphics)
  - [Audio and media](#audio-and-media)
  - [Time and identifiers](#time-and-identifiers)
- [Applications](#applications)
- [Development tools](#development-tools)
- [Learning and community](#learning-and-community)

## Start here

- [Goose](https://github.com/aardappel/goose) — Compiler, releases, and source of the language.
- [Documentation](https://aardappel.github.io/goose/) — Tutorial, reference, specification, and standard library.
- [Standard library](https://github.com/aardappel/goose/blob/master/docs/stdlib.md) — Check here first for built-in JSON, CSV, regex, binary, graphics, audio, and other modules.
- [Packages](https://github.com/aardappel/goose/blob/master/docs/packages.md) — Official guide to importing Git/path packages and integrating native code.
- [Samples](https://github.com/aardappel/goose/tree/master/samples) — Complete programs maintained with the compiler.

## Libraries

Owner names distinguish unrelated packages with the same name. Entries are
alphabetical by owner/repository within each category. External dependencies and
important scope limits appear where they affect the choice.

### Command line and configuration

- [carabistouflette/goose-argparse](https://github.com/carabistouflette/goose-argparse) — Command-line argument parsing.
- [carabistouflette/goose-config](https://github.com/carabistouflette/goose-config) — JSON/TOML settings with environment and CLI overrides, typed bindings generation, and reload.
- [carabistouflette/goose-log](https://github.com/carabistouflette/goose-log) — Explicit logging with byte escaping; useful when the application owns output policy.
- [carabistouflette/goose-terminal](https://github.com/carabistouflette/goose-terminal) — Bounded escaped styled lines, ASCII tables, progress bars, and spinner frames; applications own terminal detection and output. Experimental; Linux x86-64 validated.
- [Macho0x/goose-logger](https://github.com/Macho0x/goose-logger) — UTC event lines, named fields, and pattern-based secret redaction. [Choosing a logger](docs/CHOICES.md#logging).

### Data formats and text

- [carabistouflette/goose-base64](https://github.com/carabistouflette/goose-base64) — Strict Base64/Base64url with explicit padding, canonical-bit checks, and per-call output limits; experimental, Linux x86-64 validated.
- [carabistouflette/goose-compress](https://github.com/carabistouflette/goose-compress) — Bounded incremental gzip/zlib/raw DEFLATE decoding via system zlib; Linux x86-64 validated, experimental, no encoder.
- [carabistouflette/goose-csv](https://github.com/carabistouflette/goose-csv) — Bounded streaming CSV reader and atomic row writer.
- [carabistouflette/goose-json](https://github.com/carabistouflette/goose-json) — Strict owned JSON ↔ struct mapping and bounded raw member selection distinguishing missing from null; struct fields are required, and native C++ support is needed.
- [carabistouflette/goose-msgpack](https://github.com/carabistouflette/goose-msgpack) — Bounded MessagePack token reader and writer with strict UTF-8 and full-input reader validation; borrowed payloads, experimental, Linux x86-64 validated.
- [carabistouflette/goose-text](https://github.com/carabistouflette/goose-text) — Strict UTF-8 validation and conversion.
- [carabistouflette/goose-toml](https://github.com/carabistouflette/goose-toml) — Owned TOML document parsing, mutation, and writing, with explicit limits and opt-in TOML 1.1.
- [carabistouflette/goose-toml-edit](https://github.com/carabistouflette/goose-toml-edit) — Targeted TOML edits that preserve comments and untouched formatting.
- [kaitk/goose-compress](https://github.com/kaitk/goose-compress) — Streaming gzip, zlib, raw DEFLATE, and zstd encoding; includes native helpers and no decoder.
- [Lemon4ksan/goose-etch](https://github.com/Lemon4ksan/goose-etch) — Freestanding Sans-IO metadata parser, writer, and privacy stripper across 17 audio, video, and image containers; pre-1.0, writing is unsupported for TIFF, GIF, SVG, JPEG XL, and HEIF.
- [Lemon4ksan/goose-l10n](https://github.com/Lemon4ksan/goose-l10n) — Zero-allocation localization runtime with 6-form CLDR cardinal plurals, transactional printf formatting, and RFC 9110 Accept-Language negotiation; pre-1.0, optional .xcstrings code generation uses Python 3.
- [Macho0x/goose-deflate](https://github.com/Macho0x/goose-deflate) — Goose DEFLATE decoding and a simpler encoder, with gzip/zlib wrappers. [Compression choices](docs/CHOICES.md#compression-and-archives).
- [Macho0x/goose-msgpack](https://github.com/Macho0x/goose-msgpack) — MessagePack codec and value tree; preserves map insertion order. Strings are raw bytes without UTF-8 validation.
- [Macho0x/goose-toml](https://github.com/Macho0x/goose-toml) — TOML 1.0 reader with source-borrowing strings where possible; no writer. [TOML choices](docs/CHOICES.md#toml).
- [SorinS/asn1goose](https://github.com/SorinS/asn1goose) — Strict ASN.1 DER reader (BER on request), typed decoders, writer, PEM and a dump; pure Goose, no library dependencies.
- [SorinS/compressgoose](https://github.com/SorinS/compressgoose) — DEFLATE, gzip, zlib, bzip2, xz/LZMA and LZW, read and write, plus zip and tar archives, after Go's `compress`/`archive` packages; pure Goose on caller-owned buffers.
- [SorinS/mimegoose](https://github.com/SorinS/mimegoose) — Media types, RFC 2047 encoded-words, quoted-printable, multipart and form data at parity with Go's `mime` packages; uses SorinS/bigmongoose for random boundaries, so it inherits its no-Windows entropy limit.
- [SorinS/yamlgoose](https://github.com/SorinS/yamlgoose) — YAML 1.2 parser, reader and writer that read and write as Go's yaml.v3 (ported libyaml scanner/parser), with input-size and node limits; pure Goose.

### Files, processes, and artifacts

- [carabistouflette/goose-archive](https://github.com/carabistouflette/goose-archive) — Bounded tar.gz inspection and extraction.
- [carabistouflette/goose-artifact](https://github.com/carabistouflette/goose-artifact) — Bounded verified downloads with explicit publication outcomes.
- [carabistouflette/goose-fs](https://github.com/carabistouflette/goose-fs) — Filesystem I/O, retained handles, metadata, roots, locks, and rename operations.
- [carabistouflette/goose-glob](https://github.com/carabistouflette/goose-glob) — Bounded byte-path glob matching with reusable patterns and no-follow file collection; collection uses goose-fs on 64-bit Linux. v0.1.0 API qualified on pinned Goose/Linux.
- [carabistouflette/goose-process](https://github.com/carabistouflette/goose-process) — Bounded subprocess execution, incremental I/O, and managed two-stage pipelines.
- [carabistouflette/goose-task](https://github.com/carabistouflette/goose-task) — Bounded dependency graph validation, FIFO plans, and caller-driven task scheduling in pure Goose; does not spawn processes or threads. Experimental.
- [carabistouflette/goose-watch](https://github.com/carabistouflette/goose-watch) — Bounded nonrecursive directory notifications and explicit directory sets with loss reporting; Linux x86-64/glibc only, sets require Linux 4.19+. Experimental.

### Networking and web

- [carabistouflette/goose-http](https://github.com/carabistouflette/goose-http) — Bounded HTTP/HTTPS client and streaming GET using libcurl.
- [carabistouflette/goose-url](https://github.com/carabistouflette/goose-url) — RFC 3986 URI parsing, resolution, and query helpers; does not implement browser URL rules.
- [kaitk/goose-acme](https://github.com/kaitk/goose-acme) — ACME certificate orders and renewal using TLS-ALPN-01; documented validation is primarily against Pebble, with public-CA completion still outstanding.
- [kaitk/goose-http](https://github.com/kaitk/goose-http) — Event-loop HTTP server, routing, streaming, and WebSockets; optional TLS and newer HTTP protocols have platform limits. Experimental.
- [kaitk/goose-tls](https://github.com/kaitk/goose-tls) — Bytes-in/bytes-out TLS using OpenSSL primitives; its default server protocol is implemented in Goose and its client uses libssl.
- [kaitk/plod](https://github.com/kaitk/plod) — REST framework over kaitk/goose-http with typed extractors, middleware, and optional OpenAPI generation; intended for prototypes today.
- [Lemon4ksan/goose-mcp](https://github.com/Lemon4ksan/goose-mcp) — Model Context Protocol server and client state machines over stdio and memory transports, with JSON-RPC 2.0 wire framing and Draft 2020-12 schema validation; pre-1.0, optional `mcp_http` Streamable HTTP/SSE transport requires `goose-wing` and `goose-crypto`.
- [SorinS/httpgoose](https://github.com/SorinS/httpgoose) — HTTP/1.1 and HTTP/2 client and server connections without I/O, HPACK, URLs, cookies, and a client with Go's redirect/credential policy (Basic, Digest, NTLMv2) and proxies; HTTPS via SorinS/tlsgoose, sockets via SorinS/netgoose.
- [SorinS/ldapgoose](https://github.com/SorinS/ldapgoose) — LDAPv3 client after go-ldap: requests, filters, DNs, LDIF and SASL (DIGEST-MD5); no I/O, the caller owns the socket and TLS.
- [SorinS/netgoose](https://github.com/SorinS/netgoose) — TCP client sockets after Go's net: dial with a deadline, reads and writes with timeouts, closed-connection checks; a small C file built by `goose build`, POSIX and Winsock.
- [SorinS/ntlmgoose](https://github.com/SorinS/ntlmgoose) — NTLMv2 initiator and acceptor with MIC, channel bindings, signing and sealing; NTLMv1/LM refused. NTLM is a legacy protocol, and the README explains its weaknesses.
- [SorinS/sshgoose](https://github.com/SorinS/sshgoose) — SSH transport, authentication, channels and SFTP after golang.org/x/crypto/ssh, with client, server, scp, sftp-server and keygen tools; the library does no I/O.
- [SorinS/tlsgoose](https://github.com/SorinS/tlsgoose) — TLS 1.3 and 1.2 client and server state machines, key schedules and record layer without I/O, on SorinS/bigmongoose, SorinS/x509goose and SorinS/asn1goose.

[Why both HTTP packages?](docs/CHOICES.md#http-and-web)

### Databases

- [carabistouflette/goose-sqlite](https://github.com/carabistouflette/goose-sqlite) — Synchronous binding to system SQLite with prepared statements and explicit recovery contracts; Linux validated.
- [kaitk/goose-postgres](https://github.com/kaitk/goose-postgres) — PostgreSQL wire protocol, pipelining, and a blocking facade; TLS transport and several data decoders remain unimplemented.
- [kaitk/goose-sqlite](https://github.com/kaitk/goose-sqlite) — Bundled SQLite with transaction/savepoint blocks; no system SQLite installation required.

[System versus bundled SQLite](docs/CHOICES.md#sqlite)

### Cryptography

- [carabistouflette/goose-crypto](https://github.com/carabistouflette/goose-crypto) — SHA-256, strict hexadecimal codecs, and detached Ed25519 verification through system libsodium.
- [kaitk/goose-hash](https://github.com/kaitk/goose-hash) — Hashing, HMAC/PBKDF2, and OS random bytes, with native hardware/OS helpers.
- [Macho0x/goose-crypto](https://github.com/Macho0x/goose-crypto) — Broad pure-Goose algorithm collection, including Keccak-256 and secp256k1. Its author documents that it is **not constant-time**; see the [crypto choice note](docs/CHOICES.md#cryptography).
- [SorinS/bigmongoose](https://github.com/SorinS/bigmongoose) — Pure-Goose big integers, constant-time fixed-width arithmetic and the cryptography on them (hashes, MACs, KDFs, AEADs, RSA, ECC incl. Brainpool, X25519/X448, Ed25519/Ed448, ML-KEM/ML-DSA/SLH-DSA). OS entropy uses `getentropy`, so not Windows yet. [Crypto choices](docs/CHOICES.md#cryptography).
- [SorinS/gslib](https://github.com/SorinS/gslib) — One package holding the SorinS libraries in this list plus Kerberos/GSS-API/SPNEGO, JOSE, OAuth/OIDC, ACME, SAML, WebAuthn, OpenPGP, S/MIME and mail protocols, DNS/DNSSEC primitives, PKCS#11, TPM 2.0, CBOR, XML-DSig, RFC 3161, EST and SCEP; same entropy limit as SorinS/bigmongoose.
- [SorinS/x509goose](https://github.com/SorinS/x509goose) — X.509 parsing and RFC 5280 path validation (name constraints, policies, CRLs, OCSP), certificate and CSR creation, CMS and PKCS#12.

### Ethereum and signing

- [Macho0x/goose-ethereum](https://github.com/Macho0x/goose-ethereum) — Checked uint256 arithmetic, ABI words/selectors, and JSON-RPC request/result helpers. Transport and transaction signing are separate; callers assemble dynamic ABI offsets.
- [Macho0x/goose-signature](https://github.com/Macho0x/goose-signature) — Ethereum messages, typed data, and transaction signing, plus Bitcoin and Solana formats. Depends on Macho0x/goose-crypto and inherits its timing limitations.

[What belongs in an Ethereum stack](docs/CHOICES.md#ethereum)

### Numbers and scientific computing

- [guillochon/goose-fft](https://github.com/guillochon/goose-fft) — Pure-Goose complex, real, and 2-D FFTs, reusable plans, and convolution; check its compiler prerequisites before use.
- [guillochon/goose-random](https://github.com/guillochon/goose-random) — PRNGs, probability distributions, shuffling, and split streams for simulations; not a cryptographic random source.
- [Macho0x/goose-bigint](https://github.com/Macho0x/goose-bigint) — Growable signed integers with arithmetic, bit operations, modular operations, and byte codecs.
- [Macho0x/goose-decimal](https://github.com/Macho0x/goose-decimal) — Checked decimal arithmetic using a 96-bit coefficient and scale up to 28; distinct from arbitrary-precision integers and uint256.

### Graphics

- [kaitk/goose-ngfx](https://github.com/kaitk/goose-ngfx) — NoGraphicsAPI bindings using Metal/Vulkan and Slang; requires the corresponding SDKs and hardware, with Linux presentation unavailable in the documented snapshot.
- [lamweilun/raygoose](https://github.com/lamweilun/raygoose) — Generated raylib bindings and a Goose raymath port; desktop 64-bit targets, with documented callback and platform limitations.

### Audio and media

- [Lemon4ksan/goose-audio](https://github.com/Lemon4ksan/goose-audio) — Cross-platform OS audio output, endpoint and Windows process loopback capture, SPSC ring buffers, and multi-slot software mixer; pre-1.0, requires a C11 compiler for shims that dynamically load WASAPI, CoreAudio, PulseAudio, or ALSA at runtime.
- [Lemon4ksan/goose-smtc](https://github.com/Lemon4ksan/goose-smtc) — System Media Transport Controls binding Windows WinRT SMTC, Linux MPRIS2 over `libdbus-1`, and macOS MediaPlayer; pre-1.0, requires a C11 compiler for dynamic OS shims, and macOS remote command callbacks require an active Cocoa/CFRunLoop in the host process.

### Time and identifiers

- [carabistouflette/goose-semver](https://github.com/carabistouflette/goose-semver) — Semantic versions and version requirements.
- [carabistouflette/goose-time](https://github.com/carabistouflette/goose-time) — Checked time arithmetic, Gregorian UTC calendars, and bounded RFC 3339 parsing/formatting.
- [Macho0x/goose-uuid](https://github.com/Macho0x/goose-uuid) — UUID versions and text codecs; default random generation has platform-specific entropy limits. Supply suitable random bytes where required.

## Applications

- [voidssx1/gosh](https://github.com/voidssx1/gosh) — Unix shell with Goose parsing, expansion, builtins, and line editing over a substantial POSIX C execution backend. Linux/Unix-oriented; no verified claim of full POSIX shell conformance.

## Development tools

- [carabistouflette/goose-check](https://github.com/carabistouflette/goose-check) — Command regression testing with binary fixtures, exit expectations, limits, and deadlines; Linux-specific today.
- [carabistouflette/goose-diff](https://github.com/carabistouflette/goose-diff) — Bounded byte-exact line differences and unified patches; `goose-check` uses it for optional stdout mismatch details. Patch bytes are escaped by callers before terminal display. Experimental; Linux x86-64 validated.
- [carabistouflette/honk](https://github.com/carabistouflette/honk) — Experimental project manager with Git/path dependencies, lockfiles, workspaces, and test/build commands; Linux x86-64/glibc. No package registry publishing yet.
- [exaroth/coc-goose](https://github.com/exaroth/coc-goose) — Goose language-server integration for coc.nvim; requires Goose filetype detection and compiler/stdlib configuration.
- [exaroth/goose-lang.vim](https://github.com/exaroth/goose-lang.vim) — Vim/Neovim highlighting, indentation, and basic compiler integration.
- [Official editor support](https://github.com/aardappel/goose/blob/master/docs/editors.md) — The compiler's language server and editor configuration, including the upstream VS Code extension.
- [robtandy/goose.go](https://github.com/robtandy/goose.go) — Alternative compiler backend emitting Go and a pure-Go data-stack runtime, for embedding Goose in Go services without cgo. [Backend choice](docs/CHOICES.md#go-integration).
- [SorinS/goose-idea](https://github.com/SorinS/goose-idea) — IntelliJ Platform plugin (IDEA, GoLand, CLion 2026.2+) that runs the compiler's language server and the VS Code extension's grammar; built from source, not on the JetBrains Marketplace.
- [ZHENGSY/goose-zed](https://github.com/ZHENGSY/goose-zed) — Zed language support, Tree-sitter grammar, and compiler-backed LSP integration.

## Learning and community

- [Goose discussions](https://github.com/aardappel/goose/discussions) — Upstream community questions and ideas.
- [Goose on r/altprog](https://www.reddit.com/r/altprog/comments/1wkcxqz/goose_programming_language_wouter_van_oortmerssen/) — Introductory community discussion, including comments from the language designer.
- [Goose on r/Compilers](https://www.reddit.com/r/Compilers/comments/1x0ej26/goose_a_stack_allocation_flat_data_structure/) — Discussion of the language and its memory model.

## Contributing

Suggest a useful project with a short description and evidence for its inclusion.
Read [the contribution guide](CONTRIBUTING.md), especially when proposing an alternative
to an existing entry. Maintainer affiliation does not decide inclusion.

## License

The original text of this list is dedicated to the public domain under
[CC0 1.0](LICENSE). Linked projects keep their own licenses.
