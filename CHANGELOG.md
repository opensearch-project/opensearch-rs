# CHANGELOG
Inspired from [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)

## [Unreleased]
### ⚠ Breaking Changes ⚠

### Added

### Dependencies

### Changed

### Deprecated

### Removed

### Fixed
- Fixed `yaml_test_runner` generating an unexpected parts argument for APIs whose paths all have no URL parts (e.g. `cat.cluster_manager` with its deprecated `cat.master` alias path)

### Security

## [3.0.0]

### ⚠️ Breaking Changes ⚠️
- Internalized the `BuildError` type, consolidating on the `Error` type ([#228](https://github.com/opensearch-project/opensearch-rs/pull/228))
- Regenerated the client from the [opensearch-api-specification](https://github.com/opensearch-project/opensearch-api-specification) OpenAPI document, removing APIs that no longer exist in OpenSearch: `indices.unfreeze`, `indices.reload_search_analyzers`, `indices.migrate_to_data_stream`, `indices.promote_data_stream`, `snapshot.get_features` and the `text_structure` namespace
- Some URL part and query parameter types changed to match the OpenAPI specification (e.g. `IndicesGetIndexTemplateParts::Name` now takes a single `&str`)
- The `format` of the `cat` APIs takes `params::CatResponseFormat` (`Cbor`, `Json`, `Smile`, `Text`, `Yaml`), as the OpenAPI specification declares it, instead of a `&str`
- Marked `auth::Credentials`, `auth::ClientCertificate` and `cert::CertificateValidation` as `#[non_exhaustive]`, so that variants can be added without a breaking change; a `match` on them outside the crate needs a wildcard arm
- Query parameters with the same name but different values in different APIs no longer share one `params` enum, which kept the values of the first API only: their enums are named after their specification schemas. `nodes().hot_threads(..).ty(..)` takes `params::SampleType` (`block`, `cpu`, `wait`, the values of `params::Type` in 2.x) and `cluster().health(..).level(..)` takes `params::ClusterHealthLevel` (`awareness_attributes`, `cluster`, `indices`, `shards`) instead of `params::Level`, which keeps the values of `indices().stats(..)` and `nodes().stats(..)`; `insights().top_queries(..).ty(..)` takes `params::MetricType`, and `params::Type` is gone. Generation fails when such parameters have no schema to name their enums after

### Added
- Added middleware types to allow intercepting construction and handling of the underlying `reqwest` client & requests ([#232](https://github.com/opensearch-project/opensearch-rs/pull/232)) 
- Added `auth::cache::CachedCredentialsProvider`, an opt-in helper that caches AWS credentials between requests so users can avoid querying ECS / EC2 metadata endpoints on every signed request ([#419](https://github.com/opensearch-project/opensearch-rs/pull/419))
- Added typed response types generated from the OpenAPI specification into `opensearch::types`, for every API whose specification declares a JSON success response, reachable as `types::<api>::<Name>Response` (e.g. `types::search::SearchResponse`, `types::index::IndexResponse`). Aggregations and other shape-ambiguous unions are captured as raw JSON and decoded lazily through branch accessors (`UnionBranchError` on mismatch, `raw()` as the untyped escape hatch); string enums are open sets: other spellings the specification lists for a value (e.g. `async` for `ASYNC`) are accepted, and values it does not know are kept verbatim in `Unknown(String)` so they round-trip; object keys the specification does not define (plugin additions, newer server versions) are ignored, as by the other OpenSearch clients; OpenAPI 3.1 type arrays such as `["null", "string"]` map to optional fields ([#472](https://github.com/opensearch-project/opensearch-rs/issues/472))
- Added a typed client, `client.typed()` (`opensearch::typed::TypedOpenSearch`), sharing the transport of the client, whose builders return the response type of the API from `send` without naming its type (e.g. `client.typed().search(..).send().await?` is a `types::search::SearchResponse`), with the same namespaces as the generic client (e.g. `client.typed().cluster().health(..)`). Its builders take the same parts and options as the generic builders, except the options that change the shape of the response, which they do not offer (`filter_path`). A status whose body is not the response type is returned as an error carrying the status code and body (`Error::api_error`, `ApiError`), while statuses answered with the response type are decoded (e.g. 404 of `get` with `found: false`); a body that does not match the response type is a decode error naming the response type and the cause. Keys of a response unknown to its response type are ignored, as by the other OpenSearch clients. The generic client is unchanged and remains the way to read the status code and headers
- Added `source_as::<T>()` to the hits and get results holding a document body, decoding `_source` into the caller's type (`Ok(None)` when the response has no `_source`)
- Added reading of the total hit count of a search without matching on its two forms (object, or integer with `rest_total_hits_as_int`): `value()`, `relation()` and `is_accurate()` on every `hits.total` type, `total_value()` on the hits objects (`None` when `track_total_hits` is `false`), and the `types::TotalHitCount` trait implemented by all of them and by `TotalHits`, so one function can read the count of a search or of its inner hits. `is_accurate()` is false when the count is a lower bound (`relation: gte`)
- Added a declaration table of the response fields left as raw JSON to the API generator (`api_generator/src/openapi/raw_fields/declared.rs`): each is declared with the cause the generator falls back to raw JSON for and a review reason, and generation fails on a raw field that is not declared, a declaration without a reason, a declaration matching no raw field, or a changed cause, printing the declarations to add
- Added typed response verification to `yaml_test_runner`: generated tests deserialize every successful response of an API with a response type into that response type and check that it round-trips, reporting keys unknown to the response type separately from values it reads wrongly. `TYPED_ASSERT=fail` makes divergences fail the test, `off` disables the check; by default they are reported as warnings
- Added an OpenAPI specification reader to the API generator (`cargo run -p api_generator -- --openapi [FILE]`), generating the client from the published `opensearch-openapi.yaml`
- Added plugin API namespaces generated from the OpenAPI specification: `asynchronous_search`, `flow_framework`, `geospatial`, `ingestion`, `insights`, `ism`, `knn`, `list`, `ltr`, `ml`, `neural`, `notifications`, `observability`, `ppl`, `query`, `replication`, `rollups`, `search_relevance`, `security`, `security_analytics`, `sm`, `sql`, `transforms`, `ubi` and `wlm`
- Added core APIs present in the OpenAPI specification: data streams, search pipelines, point-in-time, cluster weighted routing and decommission awareness, remote store, `tasks.delete` and more
- Added the APIs of the updated OpenAPI specification: the `search_relevance` experiment, judgment, query set and search configuration searches, the `wlm` workload group APIs and `list.wlm_stats`, `cluster.describe_settings`, `indices.modify_data_stream`, and `security.create_action_groups` and `security.create_role_mappings`
- Added `Method::Patch` support to the HTTP transport for security plugin PATCH APIs
- Added the `x-non-exhaustive` extension of the OpenAPI specification to the API generator: a struct the specification marks as extensible, e.g. by plugins, is generated as `#[non_exhaustive]`, so that fields can be added to it without a breaking change (`QueryContainer`, `SpanQuery`, `ProcessorContainer` and the unions `Property`, `Analyzer`, `Aggregate` and the like) ([opensearch-api-specification#1182](https://github.com/opensearch-project/opensearch-api-specification/pull/1182))
- Added an `--openapi` option to `yaml_test_runner` to generate tests from the [opensearch-api-specification](https://github.com/opensearch-project/opensearch-api-specification) OpenAPI document instead of the legacy REST API specs, bridging representation differences with the yaml test suites ([#472](https://github.com/opensearch-project/opensearch-rs/issues/472))
- `yaml_test_runner` now reuses existing yaml test suites by default for reproducible, offline test generation; pass `--download-tests` (used by the `cargo make` tasks) to download the suites matching the cluster instead
- Added an `up-to-date` CI check that regenerates the client from the committed OpenAPI specification on every PR and fails on any difference, ensuring the generated code is always a pure function of the committed specification and generator ([#482](https://github.com/opensearch-project/opensearch-rs/issues/482))
- Added `MultiNodeConnectionPool`, a `ConnectionPool` implementation that distributes requests across multiple cluster nodes in round-robin fashion, and a `Transport::multi_node()` convenience constructor ([#483](https://github.com/opensearch-project/opensearch-rs/issues/483))
- Added a retry policy to the transport, on by default: a request is sent again when the response status is 502, 503 or 504, or when it cannot be sent or its response cannot be received (connection refused or reset), up to 3 times with exponential backoff and full jitter (100 ms base, at most 1 minute per delay and 5 s of delays per request), each attempt on the next node of the connection pool. Configured on `TransportBuilder` with `max_retries`, `retry_on_status`, `retry_on_timeout` (timeouts are not retried by default), `retry_backoff`, `retry_budget` and `disable_retry` ([#484](https://github.com/opensearch-project/opensearch-rs/issues/484))
- Added an upgrade guide from 2.x to 3.0 ([UPGRADING.md](UPGRADING.md)), linked from [COMPATIBILITY.md](COMPATIBILITY.md#upgrading)

### Dependencies
- Bumps `sysinfo` from 0.38.0 to 0.39.1 ([#420](https://github.com/opensearch-project/opensearch-rs/pull/420))
- Bumps `toml` from 0.9.2 to 1.0.2 ([#397](https://github.com/opensearch-project/opensearch-rs/pull/397))
- Lock native-tls to 0.2.15 version as it has issues with tlsv13 ([#398](https://github.com/opensearch-project/opensearch-rs/pull/398))
- Bump native-tls to 0.2.18 ([#402](https://github.com/opensearch-project/opensearch-rs/pull/402))
- Bumps `itertools` from 0.14.0 to 0.15.0 ([#436](https://github.com/opensearch-project/opensearch-rs/pull/436))
- Bumps `base64` from 0.22 to 0.23 ([#460](https://github.com/opensearch-project/opensearch-rs/pull/460))
- Bumps `syn` from 2.0 to 3.0 ([#459](https://github.com/opensearch-project/opensearch-rs/pull/459))
- Bumps `html-escape` from 0.2.11 to 0.3.0 ([#497](https://github.com/opensearch-project/opensearch-rs/pull/497))
- Bump `softprops/action-gh-release` from 2 to 3.0.1 ([#414](https://github.com/opensearch-project/opensearch-rs/pull/414), [#435](https://github.com/opensearch-project/opensearch-rs/pull/435))
- Bump `lycheeverse/lychee-action` from 2.7.0 to 2.9.0 ([#404](https://github.com/opensearch-project/opensearch-rs/pull/404), [#458](https://github.com/opensearch-project/opensearch-rs/pull/458))
- Bump `actions/github-script` from 8 to 9 ([#415](https://github.com/opensearch-project/opensearch-rs/pull/415))
- Bump `actions/upload-artifact` from 6 to 7.0.2 ([#403](https://github.com/opensearch-project/opensearch-rs/pull/403), [#495](https://github.com/opensearch-project/opensearch-rs/pull/495))
- Bump `actions/create-github-app-token` from 2 to 3.3.0 ([#407](https://github.com/opensearch-project/opensearch-rs/pull/407), [#498](https://github.com/opensearch-project/opensearch-rs/pull/498))
- Bump `codecov/codecov-action` from 5 to 7.1.1 ([#412](https://github.com/opensearch-project/opensearch-rs/pull/412), [#431](https://github.com/opensearch-project/opensearch-rs/pull/431), [#491](https://github.com/opensearch-project/opensearch-rs/pull/491))
- Bump `actions/checkout` from 6 to 7.0.1 ([#426](https://github.com/opensearch-project/opensearch-rs/pull/426), [#433](https://github.com/opensearch-project/opensearch-rs/pull/433), [#455](https://github.com/opensearch-project/opensearch-rs/pull/455))
- Bump `actions/setup-java` from 5 to 6.2.0 ([#434](https://github.com/opensearch-project/opensearch-rs/pull/434), [#442](https://github.com/opensearch-project/opensearch-rs/pull/442), [#453](https://github.com/opensearch-project/opensearch-rs/pull/453), [#457](https://github.com/opensearch-project/opensearch-rs/pull/457), [#462](https://github.com/opensearch-project/opensearch-rs/pull/462), [#474](https://github.com/opensearch-project/opensearch-rs/pull/474), [#486](https://github.com/opensearch-project/opensearch-rs/pull/486), [#499](https://github.com/opensearch-project/opensearch-rs/pull/499), [#509](https://github.com/opensearch-project/opensearch-rs/pull/509))
- Bump `actions/cache/restore` and `actions/cache/save` from 5.0.5 to 6.1.0 ([#441](https://github.com/opensearch-project/opensearch-rs/pull/441), [#447](https://github.com/opensearch-project/opensearch-rs/pull/447))
- Bump `stefanzweifel/git-auto-commit-action` from 7 to 7.2.1 ([#446](https://github.com/opensearch-project/opensearch-rs/pull/446), [#503](https://github.com/opensearch-project/opensearch-rs/pull/503))
- Bump `peter-evans/create-pull-request` from 8.1.1 to 8.1.2 ([#510](https://github.com/opensearch-project/opensearch-rs/pull/510))
- Bump `dangoslen/dependabot-changelog-helper` from 4.2.1 to 4.3.0 ([#428](https://github.com/opensearch-project/opensearch-rs/pull/428))
- Bump `dangoslen/changelog-enforcer` from 3.6.1 to 3.7.0 ([#430](https://github.com/opensearch-project/opensearch-rs/pull/430))
- Bump `davidB/rust-cargo-make` from 1.14.0 to 1.17.0 ([#448](https://github.com/opensearch-project/opensearch-rs/pull/448), [#468](https://github.com/opensearch-project/opensearch-rs/pull/468))
- Bump `Swatinem/rust-cache` from 2.9.1 to 2.9.3 ([#490](https://github.com/opensearch-project/opensearch-rs/pull/490), [#502](https://github.com/opensearch-project/opensearch-rs/pull/502))
- Bump `trstringer/manual-approval` from 1.12.0 to 1.13.1 ([#443](https://github.com/opensearch-project/opensearch-rs/pull/443))
- Pin `dtolnay/rust-toolchain` to a commit ([#429](https://github.com/opensearch-project/opensearch-rs/pull/429))

### Changed
- Generated the types of the union query parameters from the specification: `slices` takes `types::common::Slices`, `wait_for_active_shards` takes `types::common::WaitForActiveShards` and `wait_for_nodes` takes `types::cluster_common::WaitForNodes`, through `impl Into<..>` so that numbers, typed values and strings are accepted; `full_id` and `show_dn` are `bool` again ([#514](https://github.com/opensearch-project/opensearch-rs/pull/514))
- Changed the supported (CI-tested) OpenSearch versions to 2.19.x and 3.x: every release of the current major plus the latest release of the previous major, re-evaluated at each release. The 2.x client remains the documented fallback for older OpenSearch lines

### Fixed
- Fixed `TransportBuilder` not being `Send` and `Sync` since the middleware types were added: `ClientInitializer` now requires `Send + Sync`, like `RequestInitializer` and `RequestHandler`, so a builder can be held across `.await` in a spawned task again
- Skipped the `_source` empty-value deprecation warning yaml tests, which expect warnings that OpenSearch distributions do not emit (verified on released versions up to 3.7.0 and a 3.9.0 nightly build)
- Fixed `yaml_test_runner` ignoring comma-separated multi-range version skips in YAML tests (e.g. `" - 2.6.99, 2.13.0 - "`)

## [2.4.0]

### ⚠️ Breaking Changes ⚠️
- `ConnectionPool::next` now returns a `Connection` wrapping an `Arc<Url>`, not a reference. ([#392](https://github.com/opensearch-project/opensearch-rs/pull/392))

### Dependencies
- Bumps `sysinfo` from 0.31.2 to 0.38.0 ([#331](https://github.com/opensearch-project/opensearch-rs/pull/331), [#339](https://github.com/opensearch-project/opensearch-rs/pull/339), [#346](https://github.com/opensearch-project/opensearch-rs/pull/346), [#352](https://github.com/opensearch-project/opensearch-rs/pull/352), [#389](https://github.com/opensearch-project/opensearch-rs/pull/389))
- Bumps `thiserror` from 1 to 2
- Bump `dangoslen/dependabot-changelog-helper` from 2 to 4 ([#298](https://github.com/opensearch-project/opensearch-rs/pull/298), [#329](https://github.com/opensearch-project/opensearch-rs/pull/329))
- Bump `VachaShah/backport` from 1.1.4 to 2.2.0 ([#299](https://github.com/opensearch-project/opensearch-rs/pull/299))
- Bump `stefanzweifel/git-auto-commit-action` from 4 to 7 ([#300](https://github.com/opensearch-project/opensearch-rs/pull/300), [#343](https://github.com/opensearch-project/opensearch-rs/pull/343), [#363](https://github.com/opensearch-project/opensearch-rs/pull/363))
- Bump `softprops/action-gh-release` from 1 to 2 ([#303](https://github.com/opensearch-project/opensearch-rs/pull/303))
- Bump `actions/cache` from 3 to 5 ([#304](https://github.com/opensearch-project/opensearch-rs/pull/304), [#376](https://github.com/opensearch-project/opensearch-rs/pull/376))
- Bump `actions/setup-java` from 3 to 5 ([#302](https://github.com/opensearch-project/opensearch-rs/pull/302), [#355](https://github.com/opensearch-project/opensearch-rs/pull/355))
- Bump `lycheeverse/lychee-action` from 1.5.0 to 2.7.0 ([#310](https://github.com/opensearch-project/opensearch-rs/pull/310), [#321](https://github.com/opensearch-project/opensearch-rs/pull/321), [#332](https://github.com/opensearch-project/opensearch-rs/pull/332), [#341](https://github.com/opensearch-project/opensearch-rs/pull/341), [#351](https://github.com/opensearch-project/opensearch-rs/pull/351), [#353](https://github.com/opensearch-project/opensearch-rs/pull/353), [#370](https://github.com/opensearch-project/opensearch-rs/pull/370))
- Bump `peter-evans/create-pull-request` from 5 to 8 ([#308](https://github.com/opensearch-project/opensearch-rs/pull/308), [#378](https://github.com/opensearch-project/opensearch-rs/pull/378))
- Bump `actions/github-script` from 6 to 8 ([#309](https://github.com/opensearch-project/opensearch-rs/pull/309), [#361](https://github.com/opensearch-project/opensearch-rs/pull/361))
- Bump `itertools` from 0.13.0 to 0.14.0 ([#319](https://github.com/opensearch-project/opensearch-rs/pull/319))
- Bump `toml` from 0.8.0 to 0.9.2 ([#345](https://github.com/opensearch-project/opensearch-rs/pull/345))
- Bump `dialoguer` from 0.11.0 to 0.12.0 ([#354](https://github.com/opensearch-project/opensearch-rs/pull/354))
- Bump `xml-rs` from 0.8 to 1.0 ([#356](https://github.com/opensearch-project/opensearch-rs/pull/356))
- Bump `actions/checkout` from 4 to 6 ([#350](https://github.com/opensearch-project/opensearch-rs/pull/350), [#372](https://github.com/opensearch-project/opensearch-rs/pull/372))
- Bump `actions/upload-artifact` from 4 to 6 ([#365](https://github.com/opensearch-project/opensearch-rs/pull/365), [#377](https://github.com/opensearch-project/opensearch-rs/pull/377))
- Bump `reqwest` from 0.12 to 0.13 ([#387](https://github.com/opensearch-project/opensearch-rs/pull/387))

### Changed
- Changed documentation link in Cargo.toml to utilize standard docs.rs generation ([#323](https://github.com/opensearch-project/opensearch-rs/pull/323))

## [2.3.0]

### Added
- Added new BulkCreate operation constructor without providing optional `id` field ([#245](https://github.com/opensearch-project/opensearch-rs/pull/245))

### Dependencies
- Bumps `aws-*` dependencies to `1` ([#219](https://github.com/opensearch-project/opensearch-rs/pull/219))
- Bumps `itertools` from 0.11.0 to 0.13.0
- Bumps `hyper` from 0.14 to 1 in tests ([#221](https://github.com/opensearch-project/opensearch-rs/pull/221))
- Bumps `sysinfo` from 0.29.0 to 0.31.2
- Bumps `base64` from 0.21 to 0.22
- Bumps `reqwest` from 0.11 to 0.12
- Bumps `simple_logger` from 4.0.0 to 5.0.0

## [2.2.0]

### Added
- Added InfoResponse structure ([#187](https://github.com/opensearch-project/opensearch-rs/pull/187))
- Added documentation on how to make raw json requests ([#196](https://github.com/opensearch-project/opensearch-rs/pull/196))

### Dependencies
- Bumps `sysinfo` from 0.28.0 to 0.29.0
- Bumps `serde_with` from ~2 to ~3
- Bumps `itertools` from 0.10.0 to 0.11.0
- Bumps `syn` from 1.0 to 2.0
- Bumps `toml` from 0.7.1 to 0.8.0
- Bumps `dialoguer` from 0.10.2 to 0.11.0
- Bumps `aws-*` from >=0.53 to >=0.57 ([#201](https://github.com/opensearch-project/opensearch-rs/pull/201))

### Changed
- Moved @aditjind to Emeritus maintainers ([#170](https://github.com/opensearch-project/opensearch-rs/pull/170))

## [2.1.0]

### Added
- Adds a `TryFrom` implementation from a borrowed `aws_types::SdkConfig` for `Credentials::AwsSigV4` ([#68](https://github.com/opensearch-project/opensearch-rs/pull/65))
- Adds support for inclusive naming ([#67](https://github.com/opensearch-project/opensearch-rs/pull/67))
- Adds GitHub workflow for changelog verification ([#89](https://github.com/opensearch-project/opensearch-rs/pull/89))
- Adds GitHub workflow for unit tests ([#112](https://github.com/opensearch-project/opensearch-rs/pull/112))
- Adds support for OpenSearch Serverless ([#96](https://github.com/opensearch-project/opensearch-rs/pull/96))
- Adds release workflows to publish opensearch-rs to crates.io ([#153](https://github.com/opensearch-project/opensearch-rs/pull/153))
- Adds delete_all & get_all Point-in-Time APIs introduced in OpenSearch 2.4 ([#157](https://github.com/opensearch-project/opensearch-rs/pull/157))

### Dependencies
- Bumps `simple_logger` from 1.9.0 to 4.0.0
- Bumps `rustc_version` from 0.2 to 0.4
- Bumps `path-slash` from 0.1.3 to 0.2.1
- Bumps `serde_with` from ~1 to ~2
- Bumps `textwrap` from ^0.11 to ^0.16
- Bumps `base64` from ^0.11 to ^0.20 ([#90](https://github.com/opensearch-project/opensearch-rs/pull/90), [#95](https://github.com/opensearch-project/opensearch-rs/pull/95), [#105](https://github.com/opensearch-project/opensearch-rs/pull/105))
- Bumps `aws-*` from >=0.10 to >=0.53 ([#108](https://github.com/opensearch-project/opensearch-rs/pull/108))
- Bumps `toml` from 0.5.6 to 0.7.1
- Bumps `sysinfo` from 0.12.0 to 0.28.0
- Bumps `syn` from ~1.0 to ~2.0

### Changed
- Updates users guide with complete examples ([#114](https://github.com/opensearch-project/opensearch-rs/pull/114))
- Updates Point-in-Time APIs to match those introduced in OpenSearch 2.4 ([#136](https://github.com/opensearch-project/opensearch-rs/pull/136), [#157](https://github.com/opensearch-project/opensearch-rs/pull/157))
- Updates GitHub workflow to additionally run `cargo make test` ([#120](https://github.com/opensearch-project/opensearch-rs/pull/120))
- Updates GitHub workflows to use caching to speed up builds ([#121](https://github.com/opensearch-project/opensearch-rs/pull/121))

### Fixed
- Fixes `cargo make test` failing out of the box ([#117](https://github.com/opensearch-project/opensearch-rs/pull/117))
- Fixes f64 comparison in `yaml_test_runner` to use numeric-based comparison instead of string-based ([#150](https://github.com/opensearch-project/opensearch-rs/pull/150))
- Fixes YAML spec tests by adding u64 (unsigned long) support ([#167](https://github.com/opensearch-project/opensearch-rs/pull/167))

[Unreleased]: https://github.com/opensearch-project/opensearch-rs/compare/v2.4.0...HEAD
[2.4.0]: https://github.com/opensearch-project/opensearch-rs/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/opensearch-project/opensearch-rs/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/opensearch-project/opensearch-rs/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/opensearch-project/opensearch-rs/compare/v2.0.0...v2.1.0
