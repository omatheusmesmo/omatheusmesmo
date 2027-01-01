<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
  <img src="assets/header-light.png" width="100%" alt="omatheusmesmo --help: Java and Quarkus engineer, open source maintainer and speaker. I write about framework internals and how to get into open source.">
</picture>

[`--blog`](https://blog.omatheusmesmo.dev/en/) &nbsp;
[`--newsletter`](https://news.omatheusmesmo.dev/) &nbsp;
[`--talks`](https://talks.omatheusmesmo.dev/) &nbsp;
[`--youtube`](https://www.youtube.com/channel/UC-agksQ5-WT4l-fnbczYxeA) &nbsp;
[`--linkedin`](https://www.linkedin.com/in/omatheusmesmo) &nbsp;
[`--x`](https://x.com/omatheusmesmo_) &nbsp;
[`--email`](mailto:hi@omatheusmesmo.dev) &nbsp;
[`--invite`](mailto:hi@omatheusmesmo.dev?subject=Speaking%20invitation)

I help Java developers learn the Quarkus Way: build-time wiring, fast startup and a small memory footprint. By day I build cloud-native services with Quarkus and AWS at Act | BMW, and I'm an Oracle ACE Associate. The rest of my time goes to the Quarkus ecosystem, where I review, triage and ship code. Before code, I taught music for seven years.

## ❯ maintain

| Project | Role |
| --- | --- |
| [Quarkus LangChain4j](https://github.com/quarkiverse/quarkus-langchain4j) | Triage maintainer, all-time [#6 by lines of code and #9 by commits](https://github.com/quarkiverse/quarkus-langchain4j/graphs/contributors), [62 PRs merged](https://github.com/quarkiverse/quarkus-langchain4j/pulls?q=is%3Apr+author%3Aomatheusmesmo+is%3Amerged) |
| [Floci](https://github.com/floci-io) | Maintainer of the free local cloud emulators built on Quarkus. I look after [AWS](https://github.com/floci-io/floci), [Azure](https://github.com/floci-io/floci-az) and [Oracle Cloud](https://github.com/floci-io/floci-oci). On AWS, [#12 all-time contributor](https://github.com/floci-io/floci/graphs/contributors) by commits and [186 PRs merged](https://github.com/floci-io/floci/pulls?q=is%3Apr+author%3Aomatheusmesmo+is%3Amerged) |
| [Quarkus Vault](https://github.com/quarkiverse/quarkus-vault) | Maintainer (Quarkiverse) |
| [Quarkus Bucket4j](https://github.com/quarkiverse/quarkus-bucket4j) | Maintainer (Quarkiverse) |
| [Quarkus Discord4J](https://github.com/quarkiverse/quarkus-discord4j) | Maintainer (Quarkiverse) |
| [Quarkus Snappy](https://github.com/quarkiverse/quarkus-snappy) | Maintainer (Quarkiverse) |
| [pt.quarkus.io](https://github.com/quarkusio/pt.quarkus.io) | Maintainer of the Brazilian Portuguese Quarkus site, where it all started |
| [ThrillhouseBot](https://github.com/devops-thiago/ThrillhouseBot) | Maintainer of the AI pull request reviewer, a GitHub App built with Quarkus and GraalVM native, [#3 all-time contributor](https://github.com/devops-thiago/ThrillhouseBot/graphs/contributors) by commits |

## ❯ contribute

- [**Quarkus**](https://github.com/quarkusio/quarkus/pulls?q=is%3Apr+author%3Aomatheusmesmo+is%3Amerged): core and docs, 17 PRs merged
- Also: [LangChain4j](https://github.com/langchain4j/langchain4j/pulls?q=is%3Apr+author%3Aomatheusmesmo), [Quarkus Roq](https://github.com/quarkiverse/quarkus-roq/pulls?q=is%3Apr+author%3Aomatheusmesmo), [Qute Web](https://github.com/quarkiverse/quarkus-qute-web/pulls?q=is%3Apr+author%3Aomatheusmesmo), [OpenAPI Generator](https://github.com/quarkiverse/quarkus-openapi-generator/pulls?q=is%3Apr+author%3Aomatheusmesmo), [Jakarta Servlet](https://github.com/jakartaee/servlet/pulls?q=is%3Apr+author%3Aomatheusmesmo)

## ❯ build

- [**Qlawkus**](https://github.com/omatheusmesmo/Qlawkus): an autonomous personal engineering agent built with Quarkus LangChain4j
- [**vintelli**](https://github.com/omatheusmesmo/vintelli): an IntelliJ-like terminal IDE for Java, built with Quarkus and TamboUI, that hosts AI coding agents
- [**mvn-ding**](https://github.com/omatheusmesmo/mvn-ding): Maven goes ding, a native desktop notification with sound when your build ends
- [**ecommerce-microservices**](https://github.com/omatheusmesmo/ecommerce-microservices): Quarkus, Kafka and Debezium microservices with a transactional outbox, idempotent consumers, dead-letter queues and Grafana and Jaeger tracing
- [**SelfMat NES**](https://github.com/omatheusmesmo/selfmat-nes): a Nintendo Entertainment System emulator written from scratch in Java 25. It passes all 147 tests of AccuracyCoin and starts in milliseconds as a GraalVM native executable ([see it running](https://omatheusmesmo.github.io/selfmat-nes/))

## ❯ write

<!-- BLOG-POST-LIST:START -->

- **[Java on the desktop in 2027: the same screen in nine libraries](https://blog.omatheusmesmo.dev/en/posts/java-desktop-the-same-screen-in-nine-libraries/)**\
  A hands-on comparison of the options for desktop applications in Java 25: Swing with FlatLaf, JavaFX, SWT, GTK 4 with Java-GI, Qt Jambi, Compose Multiplatform, Dear ImGui, SDL3 with the FFM API and JCEF, with Quarkus Desktop, Quarkus FX and Spring Boot, screenshots, startup, memory and verbosity.

- **[The electronic brain was already coming for your job in 1961](https://blog.omatheusmesmo.dev/en/posts/electronic-brain-ai-jobs/)**\
  The fear that AI will wipe out jobs is nearly identical to the automation panic of the 1950s and 1960s. I went back to the newspapers, papers and government reports of the time to see what people said, what computing cost and what happened next.

- **[Java Application Analysis in Practice: What to Measure, How to Investigate, and Where Agents Fit](https://blog.omatheusmesmo.dev/en/posts/java-application-analysis-with-and-without-agents/)**\
  Practical guide to Java application performance analysis and diagnostics: open-model load, real TTFR and RSS, startup and runtime flamegraphs, Quarkus JFR, Native Memory Tracking, pidstat, JMH, agent-assisted analysis via Jafar MCP and jvm-heap-dump-mcp, plus production tools.

- **[Quarkus 4: what changes without breaking the build](https://blog.omatheusmesmo.dev/en/posts/quarkus-4-changes-that-still-compile/)**\
  A Quarkus 4 migration guide organized by symptom: how to use quarkus update and what to review in the diff, Jackson 3 behavior changes, the new OpenTelemetry sampling and protocol defaults, the new minimum database versions for Hibernate and the settings that bring back the previous behavior, all compared between Quarkus 3.40.2 and 4.0.1.

- **[How to configure IBM Bob's permissions, step by step](https://blog.omatheusmesmo.dev/en/posts/ibm-bob-how-to-configure-permissions/)**\
  Step by step guide to configuring IBM Bob approvals in settings.json: allowed_permissions, approvedCommands, deniedCommands and the longer-prefix rule, permissionOptions, custom modes with fileRegex, a test routine, and the pitfalls found in Bob Shell 2.1.0.

<details>
<summary>📂 <b>View all posts (50 more)</b></summary>

- [Oracle Cloud on localhost with floci-oci](https://blog.omatheusmesmo.dev/en/posts/floci-oci-oracle-cloud-localhost/)
- [IBM Bob and the bet on repeatable modernization](https://blog.omatheusmesmo.dev/en/posts/ibm-bob-code-agent-modernization/)
- [Inside the Quarkus reactive core, part 4: reactive or virtual threads in Quarkus 4](https://blog.omatheusmesmo.dev/en/posts/quarkus-4-reactive-or-virtual-threads/)
- [Inside the Quarkus reactive core, part 3: a Uni is a recipe, not a result](https://blog.omatheusmesmo.dev/en/posts/mutiny-uni-recipe-not-result/)
- [Inside the Quarkus reactive core, part 2: who runs your code](https://blog.omatheusmesmo.dev/en/posts/quarkus-who-runs-your-code/)
- [Inside the Quarkus reactive core, part 1: the event loop from the ground up](https://blog.omatheusmesmo.dev/en/posts/quarkus-event-loop-from-the-ground-up/)
- [Inside ArC, part 3: the beans nobody wrote](https://blog.omatheusmesmo.dev/en/posts/quarkus-arc-synthetic-beans-extensions/)
- [Inside ArC, part 2: proxies, interceptors and the bean that vanished](https://blog.omatheusmesmo.dev/en/posts/quarkus-arc-client-proxy-interceptors-unused-beans/)
- [Inside ArC, part 1: the Quarkus CDI that runs before your code does](https://blog.omatheusmesmo.dev/en/posts/quarkus-arc-cdi-at-build-time/)
- [How to Stand Out as a Software Engineer in the AI Era](https://blog.omatheusmesmo.dev/en/posts/how-to-stand-out-as-a-software-engineer-in-the-ai-era/)
- [Docs and Translation: The Easiest Way to Start Contributing to Open Source](https://blog.omatheusmesmo.dev/en/posts/docs-and-translation-easiest-way-to-start-open-source/)
- [I Did It! Top 10 Contributor on Quarkus LangChain4j](https://blog.omatheusmesmo.dev/en/posts/top-10-contributor-quarkus-langchain4j/)
- [Virtual Threads: A Pocket Guide](https://blog.omatheusmesmo.dev/en/posts/virtual-threads-pocket-guide/)
- [Using Zettelkasten with Agents](https://blog.omatheusmesmo.dev/en/posts/using-zettelkasten-with-agents/)
- [Observability in Practice: Distributed Systems, Cost and Production](https://blog.omatheusmesmo.dev/en/posts/observability-distributed-production/)
- [Observability in Practice: Why Instrument, and How Quarkus Makes It Cheap](https://blog.omatheusmesmo.dev/en/posts/observability-quarkus-opentelemetry/)
- [Kafka Integration in Quarkus: Reactive Messaging, @Incoming and @Outgoing](https://blog.omatheusmesmo.dev/en/posts/quarkus-kafka-reactive-messaging/)
- [Face to Face with Claude: I Got Pulled Onto the TDC Main Stage With No Warning](https://blog.omatheusmesmo.dev/en/posts/face-to-face-with-claude-tdc-floripa-main-stage/)
- [Software Architecture Fundamentals: the 3 laws and 8 expectations every developer should know](https://blog.omatheusmesmo.dev/en/posts/fundamentals-of-software-architecture-chapter-1/)
- [Qlawkus: Build Personal AI Agents in Java with Quarkus](https://blog.omatheusmesmo.dev/en/posts/qlawkus-personal-ai-agents-quarkus/)
- [How to Contribute to Open Source Without Writing Code](https://blog.omatheusmesmo.dev/en/posts/how-to-contribute-to-open-source-without-writing-code/)
- [Internal Messaging in Quarkus: Signals, @Receives, and the New Publisher-Subscriber Pattern](https://blog.omatheusmesmo.dev/en/posts/quarkus-signals-messaging/)
- [Internal Messaging in Quarkus: Event Bus, ConsumeEvent, and the Publisher-Subscriber Pattern](https://blog.omatheusmesmo.dev/en/posts/quarkus-event-bus-consumeevent/)
- [Java SPI: The Built-in Superpower Every Developer Should Know](https://blog.omatheusmesmo.dev/en/posts/java-spi-serviceloader-power/)
- [Event-Driven on the Free Tier: OCI Notifications (ONS) as an Event Bus](https://blog.omatheusmesmo.dev/en/posts/oci-notifications-event-driven-architecture-quarkus-always-free/)
- [Floci: a Free, Drop-in LocalStack Alternative Built on Quarkus](https://blog.omatheusmesmo.dev/en/posts/floci-localstack-alternative/)
- [The Active Record Pattern and Hibernate Reactive: Entities That Save Themselves in Quarkus](https://blog.omatheusmesmo.dev/en/posts/panache-active-record-hibernate-reactive/)
- [AI Agent Tools in Quarkus LangChain4j: When the REST Client Becomes the LLM's Right Hand](https://blog.omatheusmesmo.dev/en/posts/quarkus-langchain4j-ai-agent-tools/)
- [Persistence with Panache: From Spring Data JPA to the Repository Pattern in Quarkus](https://blog.omatheusmesmo.dev/en/posts/persistence-panache-repository-quarkus/)
- [Quarkus Native on Knative: 5x Faster Cold Start, 20x Less Memory](https://blog.omatheusmesmo.dev/en/posts/quarkus-native-knative-cold-start/)
- [Java AI Libraries Compared: LangChain4j, Spring AI, and Quarkus LangChain4j](https://blog.omatheusmesmo.dev/en/posts/java-ai-libraries-compared/)
- [Why You Should Be Part of the Quarkus Community](https://blog.omatheusmesmo.dev/en/posts/why-you-should-be-part-of-quarkus-community/)
- [Committer Mission: A Journey into Open Source](https://blog.omatheusmesmo.dev/en/posts/committer-mission-open-source-journey/)
- [Why Every Developer Should Use Linux](https://blog.omatheusmesmo.dev/en/posts/why-developer-should-use-linux/)
- [Stop Writing Manual Validations: The Definitive Guide to Bean Validation and DTOs in Quarkus](https://blog.omatheusmesmo.dev/en/posts/data-validation-dto-quarkus-bean-validation/)
- [Super Java Bros: How the Garbage Collector Clears the Stage in Java 25 (The Ultimate Guide)](https://blog.omatheusmesmo.dev/en/posts/super-java-bros-garbage-collector-java-25-ultimate-technical-guide/)
- [Guide to the First IT Opportunity and How to Develop Your Career](https://blog.omatheusmesmo.dev/en/posts/first-it-job-and-how-to-develop-career-guide/)
- [RESTful APIs with Quarkus: Use Jakarta REST and Quarkus REST for Spring Developers](https://blog.omatheusmesmo.dev/en/posts/quarkus-restful-apis-jakarta-rest-spring-developers-guide/)
- [OCI Object Storage: Configure file upload with Quarkus on Always Free](https://blog.omatheusmesmo.dev/en/posts/oci-object-storage-file-upload-quarkus-always-free/)
- [Zero Trust in Practice: Protecting Secrets with OCI Vault and Quarkus](https://blog.omatheusmesmo.dev/en/posts/zero-trust-vault-oci-quarkus/)
- [SQL or NoSQL? Why Not Both? Using Oracle's Converged Database with Quarkus](https://blog.omatheusmesmo.dev/en/posts/quarkus-oracle-converged-database-json/)
- [Quarkus + Oracle Autonomous DB: Building a Secure mTLS Connection](https://blog.omatheusmesmo.dev/en/posts/quarkus-connect-oracle-autonomous-db-mtls/)
- [Oracle Cloud Free Tier: How to Get 24GB RAM and Database Free Forever](https://blog.omatheusmesmo.dev/en/posts/oracle-cloud-free-tier-24gb-ram-free-forever/)
- [Quarkus Dependency Injection: The Ultimate Guide for Spring Developers](https://blog.omatheusmesmo.dev/en/posts/mastering-dependency-injection-configuration-quarkus/)
- [How to Start Contributing to Open Source: The Definitive Guide](https://blog.omatheusmesmo.dev/en/posts/definitive-guide-to-open-source-contribution/)
- [The First Contact and Quarkus Development Mode](https://blog.omatheusmesmo.dev/en/posts/first-contact-and-the-quarkus-development-mode/)
- [The Java Renaissance: From J2EE to Cloud Native with Quarkus](https://blog.omatheusmesmo.dev/en/posts/the-java-renaissance-from-j2ee-to-cloud-native/)
- [Unit Tests in Java - Introduction](https://blog.omatheusmesmo.dev/en/posts/unit-tests-java/)
- [Why Every Programmer Should Know Vim/Neovim](https://blog.omatheusmesmo.dev/en/posts/vim-neovim/)
- [Do you know about slow index and fast index?](https://blog.omatheusmesmo.dev/en/posts/slow-fast-index/)
</details>

<!-- BLOG-POST-LIST:END -->

## ❯ watch

<!-- YOUTUBE-VIDEO-LIST:START -->

- [Quarkus interceptors work on this.method() calls](https://www.youtube.com/watch?v=cYqbpgC9TxU)
- [Thank an open source maintainer before the year ends](https://www.youtube.com/watch?v=hBQtdM0GgHU)
- [Only 1% of Java services run Quarkus. Look what they do](https://www.youtube.com/watch?v=_UDfQIxnno8)
- [This injection error can't reach production in Quarkus](https://www.youtube.com/watch?v=ibaaDTizc8o)
- [My Quarkus app is a city, and a 500 sets it on fire](https://www.youtube.com/watch?v=_6iDY8i6N1w)

<details>
<summary>📂 <b>View all videos (20 more)</b></summary>

- [My AI agent spent 450,000 tokens a day doing nothing](https://www.youtube.com/watch?v=96nW2WNtTZ8)
- [Why your Quarkus constructor runs twice](https://www.youtube.com/watch?v=e_N67hUW2ho)
- [One Java app, nine desktop libraries: which window opens first?](https://www.youtube.com/watch?v=phlMHWyOwTo)
- [Your agent ran the Maven build. You had left. | mvn-ding 0.2.0](https://www.youtube.com/watch?v=bssa0v6e9gE)
- [Quarkus LangChain4j 2.0 in six chapters: compaction, CDI agents, mock API and more](https://www.youtube.com/watch?v=Gh8VYlNv7x4)
- [Concurrent tools in streaming: my Quarkus LangChain4j 2.0 PR](https://www.youtube.com/watch?v=5lpNUtccVnc)
- [Merry Christmas: Jesus Christ is born](https://www.youtube.com/watch?v=fHjIFaCt_v4)
- [Qlawkus 0.11.2: a self-hosted AI agent that is easier to watch, trust and run](https://www.youtube.com/watch?v=JLCa9VZRksk)
- [Test Quarkus AI services with no API key: the Mock Model API](https://www.youtube.com/watch?v=h2PQZHpoapM)
- [Quarkus Mutation Testing 0.1.0: catch deleted annotations in 30 to 60 ms per mutant](https://www.youtube.com/watch?v=W5U4XoBLUAs)
- [Agents as CDI beans in Quarkus LangChain4j 2.0](https://www.youtube.com/watch?v=6fUxMZlEYxE)
- [AI services as CDI classes in Quarkus LangChain4j 2.0](https://www.youtube.com/watch?v=udMlrhjkioY)
- [Context compaction in Quarkus LangChain4j 2.0](https://www.youtube.com/watch?v=RqoNWK-Lfpc)
- [Quarkus LangChain4j 2.0: what changed since 1.15](https://www.youtube.com/watch?v=NoB1YjZhxOw)
- [How to get a FREE API Key to use AI a lot | Quarkus LangChain4j Workshop - Step 00](https://www.youtube.com/watch?v=RCJ3okhcKJk)
- [A gift for you.](https://www.youtube.com/watch?v=m5_BLOTBbzE)
- [How I Got Started in Open-Source](https://www.youtube.com/watch?v=WjhH5EZJAAc)
- [RAG in Quarkus LangChain4j: From EasyRAG to Full Control](https://www.youtube.com/watch?v=Di52m2yExrE)
- [Oracle AI Vector Search meets Quarkus LangChain4j](https://www.youtube.com/watch?v=-dug5R6H5Vw)
- [Catch AI Thinking Before It Leaks: @OnThinking in Quarkus LangChain4j](https://www.youtube.com/watch?v=L5XmvpVQ-yM)
</details>

<!-- YOUTUBE-VIDEO-LIST:END -->

## ❯ brew

[Matheus' Brew](https://brew.omatheusmesmo.dev/) is a hand-curated tech newsletter.

<!-- BREW-LIST:START -->

- **[Edition #01: Project Valhalla, Context Engineering & the hyper Lesson](https://brew.omatheusmesmo.dev/brews/2026/07/01/)**
  Project Valhalla arrives in JDK 28 after 12 years. Anthropic redefines how we build AI agents. Cloudflare's six-week debug of a four-line hyper bug. Plus: GitHub Actions parallel steps and the First Law of Software Architecture.

<!-- BREW-LIST:END -->

## ❯ talk

[`--invite`](mailto:hi@omatheusmesmo.dev?subject=Speaking%20invitation) bring me to your event, based in Brazil (GMT-3).

- **December, 2026** - [DevConverge LATAM HER (São Paulo)](https://www.devconvergelatam.com/home): *One Legacy App, One Agent, One Proof: migrating Java EE 8 to Java 25 and Jakarta EE 11 with IBM Bob* ([slides](https://talks.omatheusmesmo.dev/um-legado-um-agente/en.html), [demo](https://github.com/omatheusmesmo/demos/tree/main/java/javaee-legacy-modernization))
- **October, 2026** - [SouJava JUG](https://www.youtube.com/watch?v=_N88_NQJ-ng): *From Nobody to Go-To: why you should contribute to open source*
- **September, 2026** - [The Developers Conference (São Paulo)](https://thedevconf.com/palestrante/MatheusOliveiradaSilva): *Quarkus LangChain4j Workshop: Integrating Java Applications with LLMs*
- **August, 2026** - [Java Day Rio Preto](https://javaday.vercel.app/): *The Power of Focus: Growing through Open Source and Community* (with Luiz Real)
- **April, 2026** - [Brasil JUG](https://www.youtube.com/watch?v=5fV6ZJBXcLc): *Getting Started with Quarkus Framework*

<details>
<summary><b>View all talks (10 more)</b></summary>

- **October, 2026** - [Brasil JUG](https://www.youtube.com/live/L6jYwUyl2ls): *Group Mentorship: How to Stand Out as a Dev in the Age of AI*
- **September, 2026** - [The Developers Conference (São Paulo)](https://thedevconf.com/palestrante/MatheusOliveiradaSilva): *Level Up Your Career with Open-Source: From User to Builder (Mentorship)*
- **September, 2026** - [Java Noroeste](https://www.youtube.com/live/BHDU1PJ7y7Y): *The Power of Focus: Growing through Open Source and Community* (with Luiz Real)
- **July, 2026** - [The Developers Conference (Florianópolis)](https://thedevconf.com/palestrante/MatheusOliveiradaSilva): *International Careers for Devs: From the First PR in Global Projects to the Phases of the Game (Panel)*
- **July, 2026** - [The Developers Conference (Florianópolis)](https://thedevconf.com/palestrante/MatheusOliveiradaSilva): *Level Up Your Career with Open-Source: From User to Builder (Mentorship)*
- **May, 2026** - [ConexãoDevSquad](https://www.linkedin.com/posts/isabelaguimaraespiazza_conexaodevsquad-comunidade-tecnologia-share-7462623766079012864-sVy3): *Tech Career Talk: How to Break Into the Industry*
- **April, 2026** - [Quarkus Club](https://www.youtube.com/live/j3949gFKMKk?si=AqEpGpbCsi3Zgov0): *Contribute to Quarkus* - *Open your first PR*
- **September, 2025** - [The Developers Conference](https://thedevconf.com/palestrante/MatheusOliveiradaSilva): *Open-Source: Standing out in your career through code (Mentorship)*
- **March, 2025** - [SouJava JUG](https://www.youtube.com/live/_4gnHAeJ1PU?si=JLpHsP3jwCmlnnCr): *BuildCLI: An Open-Source project worth knowing*
- **March, 2025** - [BuildCLI Discord](https://www.linkedin.com/posts/omatheusmesmo_java-opensource-ai-share-7301926460481536000-mEpk): *New Member Onboarding Meeting*

</details>

---

<sub>Soli Deo Gloria</sub>
