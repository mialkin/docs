# Documenting notes

> There are only two hard things in computer science: cache invalidation and naming things.
>
> — Phil Karlton
>
> So much complexity in software comes from trying to make one thing do two things.
>
> — Ryan Singer
>
> Any fool can write code that a computer can understand. Good programmers write code that humans can understand.
>
> ― Martin Fowler

## Table of contents

- [Documenting notes](#documenting-notes)
  - [Table of contents](#table-of-contents)
  - [Books and blogs](#books-and-blogs)
  - [AI](#ai)
  - [Tools](#tools)
  - [Unix](#unix)
  - [Databases](#databases)
    - [NoSQL](#nosql)
    - [SQL](#sql)
  - [Software architecture and design](#software-architecture-and-design)
  - [Distributed systems](#distributed-systems)
  - [Programming](#programming)
  - [Testing](#testing)
  - [Networking](#networking)
  - [Security](#security)
  - [Computer science](#computer-science)
  - [Hardware](#hardware)
  - [.NET](#net)
  - [ASP.NET](#aspnet)
  - [C#](#c)
  - [Frontend](#frontend)
  - [Python](#python)
  - [Go](#go)
  - [Miscellaneous](#miscellaneous)

## Books and blogs

- [IT books and blogs](books-blogs/books-blogs.md)

## AI

- [AI](ai/ai.md)
- [AI agents](ai/ai-agents.md)

## Tools

- [Amazon S3, MinIO](tools/s3.md)
- [Ansible](tools/ansible.md)
- [Docker](tools/docker/docker.md)
  - [Compose files](tools/docker/compose-files.md)
  - [Dockerfile](tools/docker/dockerfiles.md)
  - [Docker compose](tools/docker/docker-compose.md)
- [Docusaurus, docfx](tools/docusaurus.md)
- [Git](tools/git/git.md)
- [GitLab](tools/gitlab.md)
- [Grafana. Loki. Tempo. Alloy](tools/grafana.md)
- [C4, Graphviz, PlantUML, Mermaid](tools/c4.md)
- [Jaeger](tools/jaeger.md)
- [Jenkins](tools/jenkins.md)
- [Kafka](tools/kafka/kafka.md)
  - [Schema Registry, Avro](tools/kafka/schema-registry-avro.md)
  - [kcat](tools/kafka/kcat.md)
- [Kubernetes](tools/kubernetes/kubernetes.md)
  - [Argo CD](tools/kubernetes/argo-cd.md)
  - [cert-manager](tools/kubernetes/cert-manager.md)
  - [Flux](tools/kubernetes/flux.md)
  - [Helm](tools/kubernetes/helm.md)
  - [Istio](tools/kubernetes/istio.md)
  - [k3s](tools/kubernetes/k3s/k3s.md)
  - [Kiali](tools/kubernetes/kiali.md)
  - [kubectl](tools/kubernetes/kubectl.md)
  - [Kustomize](tools/kubernetes/kustomize.md)
  - [microk8s](tools/kubernetes/microk8s/microk8s.md)
- [Prometheus](tools/prometheus/prometheus.md)
  - [PromQL](tools/prometheus/promql.md)
- [RabbitMQ](tools/rabbitmq/rabbitmq.md)
- [Regular expressions](tools/regular-expressions/regular-expressions.md)
- [Rider](tools/rider.md)
- [SonarQube](tools/sonarqube.md)
- [Terraform](tools/terraform.md)
- [Unleash](tools/unleash.md)
- [Vault](tools/vault.md)
- [↑ Zipkin](https://zipkin.io)

## Unix

- [Environment variables](unix/environment-variables.md)
- [macOS](unix/macos/macos.md), [`ffmpeg`](unix/macos/macos.md#ffmpeg), [`yt-dlp`](unix/macos/macos.md#yt-dlp)
- [Nginx](unix/nginx.md). [Certbot](unix/nginx.md#certbot). [Caddy](unix/nginx.md#caddy)
- [Shell and shell scripting](unix/shell-and-shell-scripting.md)
- [Tools](unix/tools/tools.md)
  - [crontab](unix/tools/crontab.md)
  - [curl](unix/tools/curl.md)
  - [GPG](unix/tools/gpg.md)
  - [SSH](unix/tools/ssh.md)
  - [tmux](unix/tools/tmux.md)
  - [Vim](unix/tools/vim.md)
- [Ubuntu](unix/ubuntu.md), [`ufw`](unix/ubuntu.md#ufw)

## Databases

- [DataGrip](databases/datagrip.md)

### NoSQL

- [Elasticsearch](databases/nosql/elasticsearch.md)
- [MongoDB, Neo4j](databases/nosql/mongodb.md)
- [Redis](databases/nosql/redis.md)

### SQL

- [ACID](databases/sql/acid.md)
- [Covering, composite, partial index, cardinality, selectivity](databases/sql/indexes.md)
- [CTE, `WITH`. `HAVING`, `FULL JOIN`](databases/sql/cte.md)
- [EAV model](databases/sql/eav.md)
- [Isolation levels and read phenomena](databases/sql/isolation-levels/isolation-levels.md)
  - [PostgreSQL isolation levels](databases/sql/isolation-levels/postgres/isolation-levels.md)
  - [SQL Server isolation levels](databases/sql/isolation-levels/sql-server/isolation-levels.md)
- [N + 1 query problem. Natural, surrogate key](databases/sql/n-plus-one.md)
- [OLTP, OLAP](databases/sql/oltp-vs-olap.md)
- [Optimistic and pessimistic concurrency](databases/sql/optimistic-vs-pessimistic-concurrency.md)
- [PostgreSQL. `psql`. `pg_dump`. `dropdb`. `createdb`. `pg_restore`](databases/sql/postgres/postgres.md)
  - [System catalog, schemas, tablespaces, relations, files and forks, pages, TOAST](databases/sql/postgres/data-organization.md)
  - [B-tree index, hash index, `CLUSTER`](databases/sql/postgres/indexes/indexes.md)
  - [↑ QPT-13 YouTube playlist](https://www.youtube.com/playlist?list=PLaFqU3KCWw6JW80WBHPOe-SMJD2NOjmge).
    - [Demo database](databases/sql/postgres/qpt-13/demo-database/demo-database.md)
    - [Sequential access](databases/sql/postgres/qpt-13/sequential-access.md)
    - [Index access](databases/sql/postgres/qpt-13/index-access.md)
    - [Bitmap scan](databases/sql/postgres/qpt-13/bitmap-scan/bitmap-scan.md)
    - [Nested loop join](databases/sql/postgres/qpt-13/nested-loop-join/nested-loop-join.md)
    - [Hash joins](databases/sql/postgres/qpt-13/hash-joins/hash-joins.md)
    - [Merge joins and sorting](databases/sql/postgres/qpt-13/merge-joins-sorting/merge-joins-sorting.md)
    - [Statistics](databases/sql/postgres/qpt-13/statistics/statistics.md)
- [Replication, sharding, partitioning](databases/sql/replication-sharding-partitioning.md)
- [SQL interview questions](databases/sql/sql-interview-questions.md)
- [SQL Server. T-SQL. PL/SQL](databases/sql/tsql.md)
- [Window functions, `OVER`, `PARTITION BY`, running total, moving average](databases/sql/window-functions.md)

## Software architecture and design

- [Anti-patterns](design/anti-patterns.md)
- [Architectural decision records, ADRs](design/adr.md)
- [Caching](design/caching.md)
- [CAP theorem](design/cap-theorem.md)
- [Choreography vs orchestration](design/choreography-vs-orchestration.md)
- [Clean architecture](design/clean-architecture.md)
- [Composition over inheritance](design/composition-over-inheritance.md)
- [CQRS](design/cqrs.md)
- [Database per service](design/database-per-service.md)
- [DDD](design/ddd/ddd.md)
- [DRY, KISS, separation of concerns, YAGNI](design/main-principles.md)
- [Explicit dependencies principle](design/explicit-dependencies-principle.md)
- [Event sourcing](design/event-sourcing.md)
- [Hostage situation](design/hostage-situation.md)
- [Loose coupling and high cohesion](design/loose-coupling-and-high-cohesion.md)
- [MapReduce](design/map-reduce.md)
- [Mission critical, business critical, business operational, office productivity](design/mission-critical-business-critical.md)
- [↑ Premature generalization](https://wiki.c2.com/?PrematureGeneralization)
- [Principle of least astonishment](design/principle-of-least-astonishment.md)
- [Repository, unit of work](design/repository-unit-of-work.md)
- Software design patterns
  - [Dependency injection](design/design-patterns/di.md)
  - [GoF book patterns](design/design-patterns/design-patterns.md)
    - Creational
      - [Abstract factory](design/design-patterns/abstract-factory.md)
      - [Builder](design/design-patterns/builder.md)
      - [Factory method](design/design-patterns/factory-method.md)
      - [Prototype](design/design-patterns/prototype.md)
      - [Singleton](design/design-patterns/singleton.md)
    - Structural
      - [Adapter](design/design-patterns/adapter.md)
      - [Bridge](design/design-patterns/bridge.md)
      - [Composite](design/design-patterns/composite.md)
      - [Decorator](design/design-patterns/decorator.md)
      - [Facade](design/design-patterns/facade.md)
      - [Flyweight](design/design-patterns/flyweight.md)
      - [Proxy](design/design-patterns/proxy.md)
    - Behavioral
      - [Chain of responsibility](design/design-patterns/chain-of-responsibility.md)
      - [Command](design/design-patterns/command.md)
      - Interpreter
      - [Iterator](design/design-patterns/iterator.md)
      - [Mediator](design/design-patterns/mediator.md)
      - [Memento](design/design-patterns/memento.md)
      - [Observer](design/design-patterns/observer.md)
      - [State](design/design-patterns/state.md)
      - [Strategy](design/design-patterns/strategy.md)
      - [Template method](design/design-patterns/template-method.md)
      - [Visitor](design/design-patterns/visitor.md)
- [Specification](design/design-patterns/specification.md)
- [SOLID](design/solid/solid.md)
  - [Single responsibility principle](design/solid/srp.md)
  - [Open-closed principle](design/solid/ocp.md)
  - [Liskov substitution principle](design/solid/lsp.md)
  - [Interface segregation principle](design/solid/isp.md)
  - [Dependency inversion principle](design/solid/dip/dip.md)
- [Technical debt](design/technical-debt.md)
- [Tell, don't ask](design/tell-dont-ask.md)
- [Transactional outbox, transactional inbox, dual-write problem](design/transactional-outbox.md)
- [↑ Utility inheritance](https://enterprisecraftsmanship.com/posts/when-inheritance-is-not-an-inheritance)
- [Vertical slice architecture](design/vertical-slice-architecture.md)

## Distributed systems

- Distributed system patterns
  - Data consistency
    - [Saga](distributed-systems/patterns/data-consistency/saga.md)
  - Reliability
    - Resiliency
      - [Retry](distributed-systems/patterns/reliability/retry.md)
- [Message delivery semantics](distributed-systems/message-delivery-semantics.md)
- [Observability: logs, metrics, traces](distributed-systems/observability/observability.md)
  - [Instrumentation guidelines](distributed-systems/observability/instrumentation-guidelines.md)
  - [OpenTelemetry](distributed-systems/observability/opentelemetry.md)
- [SLA vs SLO vs SLI](distributed-systems/sla-vs-slo-vs-sli.md)
- [↑ System design interviews](https://www.youtube.com/@IGotAnOffer-Engineering/videos)
- [Two-phase commit protocol, 2PC](distributed-systems/2pc.md)

## Programming

- [Aggregation and composition](programming/aggregation-and-composition/aggregation-and-composition.md)
- [Cyclomatic complexity](programming/cyclomatic-complexity.md)
- [↑ DTOs vs POCOs/POJOs](https://ardalis.com/dto-or-poco)
- [EditorConfig](programming/editorconfig.md)
- [Feature flags](programming/feature-flags.md)
- [Function parameters vs arguments](programming/function-parameters-vs-arguments.md)
- [Functional programming](programming/functional-programming.md)
- [Idempotence. Safe and idempotent HTTP methods](programming/idempotence.md)
- [Inversion of control](programming/ioc/ioc.md)
- [Initiatives, epics, stories](programming/initiatives-epics-stories/initiatives-epics-stories.md)
- [Makefile](programming/makefile.md)
- [Marshalling](programming/marshalling.md)
- [Programming case types](programming/cases.md)
- Reviewing merge requests
  - [↑ Conventional commits](https://www.conventionalcommits.org)
  - [↑ Code Review Guidelines](https://docs.gitlab.com/ee/development/code_review.html#best-practices)
  - [↑ Tutorial: Review a merge request](https://docs.gitlab.com/ee/tutorials/reviews/#write-your-review-comments)
  - [↑ How to get faster PR reviews](https://github.com/kubernetes/kubernetes/blob/release-1.5/docs/devel/faster_reviews.md)
- [Scrum](programming/scrum/scrum.md)
- [Serialization](programming/serialization.md)
- [Time zones vs offsets](programming/time-zones-vs-offsets.md)
- [Trunk-based development, TBD](programming/trunk-based-development.md)
- [Unicode](programming/unicode.md)
- [Upstream and downstream](programming/upstream-and-downstream/upstream-and-downstream.md)
- [YAML](programming/yaml.md)

## Testing

- [BDD, Gherkin, SpecFlow](testing/bdd.md)
- Dotnet libraries
  - [AutoFixture, Fluent Assertions, Moq, xUnit](testing/autofixture.md)
  - [↑ Playwright](https://github.com/microsoft/playwright), [↑ WireMock.Net](https://www.youtube.com/watch?v=YU3ohofu6UU)
- [k6](testing/k6/k6.md)
- [MockServer](testing/mock-server.md)
- [Test types: unit, integration, functional, end-to-end, acceptance, performance, smoke](testing/test-types.md)
  - [Integration testing](testing/integration-testing.md)
- [Test automation](testing/test-automation.md)
- [Unit testing best practices](testing/unit-testing-best-practices.md)

## Networking

- [GraphQL, RPC, gRPC, protocol buffers](networking/grpc/grpc.md)
- [Internet, IP, TCP, HTTP, OSI model](networking/internet.md)
- [Ports, sockets](networking/ports-sockets.md)
- [REST, OpenAPI, egress vs ingress](networking/rest.md)
- [`ping`, `traceroute`, Wireshark](networking/tools/tools.md)
- [VPN](networking/vpn.md)

## Security

- [AD, AD FS](security/ad.md)
- [↑ DotNet Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DotNet_Security_Cheat_Sheet.html)
  - [↑ Cross-site request forgery, XSRF or CSRF](https://docs.microsoft.com/en-us/aspnet/core/security/anti-request-forgery)
  - [↑ Cross-site scripting XSS](https://docs.microsoft.com/en-us/aspnet/core/security/cross-site-scripting)
- [CORS, HSTS](security/cors.md)
- [Cryptography](security/cryptography/cryptography.md)
  - [Asymmetric cryptography](security/cryptography/asymmetric/asymmetric-cryptography.md)
    - [Generating self-signed certificate](security/cryptography/asymmetric/generating-certificate.md)
  - Symmetric cryptography
    - [AES](security/cryptography/symmetric/aes.md)
  - [TLS, mTLS](security/cryptography/tls/tls.md)
- [JWT](security/jwt.md)
- [OAuth, OpenID Connect, authentication tokens](security/oauth.md)

## Computer science

- [Algorithms](computer-science/algorithms/algorithms.md)
- [Data structures, Bloom filter, B-tree](computer-science/data-structures/data-structures.md)
- [↑ Visualizing data structures and algorithms through animation](https://visualgo.net/en)

## Hardware

- [↑ Algorithms for Modern Hardware](https://en.algorithmica.org/hpc)
- [CPU register. CPU cache. CPU cache line](hardware/cpu.md)
- [Latency numbers. Availability numbers. Power of two](hardware/latency-numbers.md)

## .NET

- [.NET CLI, `dotnet new`](dotnet/cli.md)
- [↑ .NET source browser](https://source.dot.net)
- [.NET tools, `dotnet-ef`, `dotnet format`, `dotnet-outdated`, .NET Aspire](dotnet/dotnet-tools.md)
- CLR. [↑ The Book of the Runtime](https://github.com/dotnet/runtime/tree/main/docs/design/coreclr/botr)
- [`dotnet user-secrets`](dotnet/dotnet-user-secrets.md)
- [Dependency injection in .NET](dotnet/dependency-injection-dotnet.md)
- Dotnet libraries
  - [BenchmarkDotNet](dotnet/libraries/benchmarkdotnet.md)
  - [Bogus](dotnet/libraries/bogus.md)
  - [FluentDocker](dotnet/libraries/fluentdocker.md)
  - [FluentValidation](dotnet/libraries/fluentvalidation.md)
  - [↑ Flurl](https://github.com/tmenier/Flurl)
  - [Hangfire](dotnet/libraries/hangfire/hangfire.md)
  - [↑ Humanizer](https://github.com/Humanizr/Humanizer)
  - [MediatR](dotnet/libraries/mediatr.md)
  - [NEST](dotnet/libraries/nest.md)
  - [↑ OpenTelemetry .NET](https://github.com/open-telemetry/opentelemetry-dotnet)
  - [Polly](dotnet/libraries/polly.md)
  - [ReactiveX](dotnet/libraries/reactive/reactive-x.md)
    - [`System.Reactive` aka Rx.NET](dotnet/libraries/reactive/system-reactive.md)
- [NuGet](dotnet/nuget.md)
- [OWIN](dotnet/owin.md)
- [↑ Performance](https://github.com/adamsitnik/awesome-dot-net-performance)
- [PowerShell](dotnet/powershell.md)
  - [PowerShell scripting](dotnet/powershell-scripting.md)
- [Roslyn. RyuJIT. Code analysis. Code analyzers](dotnet/roslyn.md)

## ASP.NET

- [Authentication, authorization](aspnet/authentication-authorization.md)
- [Middleware](aspnet/middleware.md)
- [SignalR, WebSocket, server-sent events, HTTP polling](aspnet/signalr.md)

## C&#35;

- [Attribute](csharp/attribute.md)
- [Closure](csharp/closure.md)
- [Concurrency](csharp/concurrency/concurrency.md)
  - [Asynchronous patterns: EAP, APM, TAP](csharp/concurrency/asynchronous-patterns.md)
    - TAP, task-based asynchronous pattern
      - [`async`](csharp/concurrency/tap/async.md)
      - [`IAsyncEnumerable<T>`](csharp/concurrency/tap/iasyncenumerable.md)
      - [Synchronization context, `ConfigureAwait`](csharp/concurrency/tap/synchronization-context.md)
      - [`Task`, `ValueTask`, `TaskCompletionSource`](csharp/concurrency/tap/task.md)
  - Collections
    - [Concurrent, immutable, generic collections](csharp/concurrency/collections.md)
    - [`Channel`](csharp/concurrency/channel.md)
    - [↑ Which collection interface to use?](https://enterprisecraftsmanship.com/posts/which-collection-interface-to-use/)
  - [Execution context](csharp/concurrency/execution-context.md)
  - [Parallel programming, PFX, TPL, PLINQ, `Parallel`, `AggregateException`](csharp/concurrency/parallel-programming.md)
  - [Synchronization, context switch, critical section, spinning](csharp/concurrency/synchronization/synchronization.md)
    - Simple blocking methods
      - [`Thread.Sleep`](csharp/concurrency/thread.md#threadsleep), [`Thread.Join`](csharp/concurrency/thread.md#threadjoin), [↑ `Task.Wait`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.wait)
    - Locking constructs
      - [`Monitor`, `lock`, `Mutex`, `Semaphore`, `SemaphoreSlim`, `ReaderWriterLockSlim`, `SpinLock`, `SpinWait`](csharp/concurrency/synchronization/locking.md)
    - Signaling constructs
      - [Signaling, `AutoResetEvent`, `ManualResetEvent`, `ManualResetEventSlim`, `CountdownEvent`, `Barrier`](csharp/concurrency/synchronization/signaling.md)
    - Non-blocking synchronization constructs
      - [`Interlocked`, `Volatile`, `volatile`](csharp/concurrency/synchronization/non-blocking.md)
  - [Thread, process, `Thread`, stack size](csharp/concurrency/thread.md)
  - [`[ThreadStatic]`, `ThreadLocal<T>`, `AsyncLocal<T>`, `Lazy<T>`](csharp/concurrency/threadlocal-asynclocal.md)
  - [Thread safety](csharp/concurrency/thread-safety.md)
- Exceptions
  - [↑ Exceptions for flow control: why not?](https://enterprisecraftsmanship.com/posts/exceptions-for-flow-control/)
- [Expression tree, `Expression`](csharp/expression-tree.md)
- [Extension method](csharp/extension-method.md)
- [Frequently asked interview questions](csharp/interview-questions.md)
- [Hide method with `new`. Extend `virtual` method with `override`](csharp/virtual-override-new.md)
- [Indexers](csharp/indexers.md)
- [Invariance, covariance, contravariance, variance](csharp/invariance-covariance-contravariance-variance.md)
- [Keywords](csharp/keywords/keywords.md)
  - Modifiers
    - [`event`](csharp/keywords/event.md)
  - Contextual keywords
    - [`yield`](csharp/keywords/yield.md)
  - [`ref`, `out`, `in` parameter modifiers](csharp/keywords/ref-out-in.md)
- [Lambda expression, anonymous function](csharp/lambda-expression.md)
- [LINQ](csharp/linq.md)
- [Literal](csharp/literal.md)
- [Lowering in C#](csharp/lowering.md)
- Memory
  - [`dotnet-counters`, `dotnet-dump`, `dotnet-trace`](csharp/memory/dotnet-profilers/dump-counters-trace.md)
  - [dotMemory](csharp/memory/jetbrains-profilers/dotmemory.md)
  - [Garbage collection, SOH, LOH, POH, P/Invoke](csharp/memory/garbage-collection.md)
  - [`List<Structure>` vs `List<Class>`](csharp/memory/list-of-structure-vs-list-of-class.md)
  - [Unmanaged resource, `IDisposable`, dispose pattern, `WeakReference`](csharp/memory/dispose-pattern.md)
- Miscellaneous classes
  - [`Stopwatch`, `PeriodicTimer`, `Progress<T>`, `StreamWriter`](csharp/miscellaneous-classes.md)
- [↑ Operators and expressions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/)
  - [Equality operator `==`, `stackalloc` expression](csharp/operators-expressions.md)
- [Statement](csharp/statement.md)
- [`throw`, `try`, `catch`, `finally`](csharp/throw-try-catch-finally.md)
- Types
  - [Value types. Value types vs reference types. `ValueType`. Boxing and unboxing](csharp/types/value-types/value-types.md)
    - [↑ Built-in value types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types#built-in-value-types)
      - [`char`, `ref struct`](csharp/types/value-types/char.md)
    - [Enumeration types, `[Flags]`](csharp/types/value-types/enum-types.md)
    - [Structure types, `Span<T>`](csharp/types/value-types/struct-types.md)
    - [↑ Tuple types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-tuples)
  - [Reference types. Reference types vs value types. Nullable reference types](csharp/types/reference-types/reference-types.md)
    - Built-in reference types
      - [`delegate`](csharp/types/reference-types/delegate.md)
      - [`object`, `dynamic`, overriding `GetHashCode` and `Equals`](csharp/types/reference-types/object.md)
      - [`string`, string interning and `string.Empty`](csharp/types/reference-types/string.md)
    - [`class`, `record`, constructors](csharp/types/reference-types/class.md), [↑ `interface`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

## Frontend

- HTML/CSS, [`px`, `em`, `rem`](frontend/html-css.md#css), [shortcuts](frontend/html-css.md#shortcuts), [Figma](frontend/html-css.md#figma)
- [ECMAScript, JavaScript, TypeScript](frontend/javascript.md)
- [Node.js, React, Next.js](frontend/node-js.md)
- [Notes from Refactoring UI book](frontend/refactoring-ui.md)

## Python

- [Python](python/python.md)
- [Python syntax](python/python-syntax.md)

## Go

- [Go](go/go.md)
- [Go syntax](go/go-syntax.md)
- [GoLand](go/goland.md)

## Miscellaneous

- [DJI Osmo Pocket](miscellaneous/dji-osmo-pocket.md)
- [Translation of terminology into Russian](miscellaneous/translations.md)
