## 1.2.5 <sup>(2026-07)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/jsonmerge?color=lightseagreen&versionPrefix=1.2.5)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:jsonmerge-*%20AND%20v:1.2.5)

#### Security improvements

- `[#109]` **[core]** Upgrade `json-smart` to 2.6.0
- `[#115]` **[core]** Upgrade `json-path` to 2.10.0
- `[#125]` **[core]** Upgrade `jackson-databind` to 2.22.1
- `[#126]` **[core]** Upgrade `gson` to 2.14.0
- `[#127]` **[core]** Upgrade `json-java` to 20260522
- `[#128]` **[core]** Upgrade `vert.x-core` to 4.5.29

#### Build & CI/CD

- `[#116]` **[build]** Add Java 25 to build matrix in Maven workflow
- `[#124]` **[build]** Move from manual release to GitHub Actions

***


## 1.2.4 <sup>(2025-06)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/jsonmerge?color=lightseagreen&versionPrefix=1.2.4)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:jsonmerge-*%20AND%20v:1.2.4)

#### Security improvements

- `[#092]` **[core]** Upgrade `json-smart` to 2.5.2
- `[#099]` **[core]** Upgrade `jackson-databind` to 2.18.3
- `[#100]` **[core]** Upgrade `gson` to 2.13.1
- `[#101]` **[core]** Upgrade `vert.x-core` to 4.5.15
- `[#102]` **[core]** Upgrade test dependencies
- `[#103]` **[cli]** Upgrade `picocli` to 4.7.7


***

## 1.2.3 <sup>(2024-07)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/jsonmerge?color=lightseagreen&versionPrefix=1.2.3)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:jsonmerge-*%20AND%20v:1.2.3)

#### Security improvements

- `[#75]` **[core]** Upgrade `json-smart` to 2.5.1
- `[#80]` **[core]** Upgrade `gson` to 2.11.0
- `[#82]` **[core]** Upgrade test dependencies
- `[#83]` **[core]** Upgrade `org.json:json` to 20240303
- `[#83]` **[core]** Upgrade `jackson-databind` to 2.17.2
- `[#83]` **[core]** Upgrade `vert.x-core` to 4.5.9
- `[#84]` **[cli]** Upgrade `picocli` to 4.7.6


***

## 1.2.2 <sup>(2024-02)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/jsonmerge?color=lightseagreen&versionPrefix=1.2.2)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:jsonmerge-*%20AND%20v:1.2.2)

#### Security improvements

- `[#54]` **[core]** Upgrade `json-smart` to 2.5.0
- `[#62]` **[core]** Upgrade `jackson-databind` to 2.16.1
- `[#64]` **[core]** Upgrade `json-path` to 2.9.0
- `[#67]` **[core]** Upgrade `vert.x-core` to 4.5.4
- `[#68]` **[core]** Upgrade `org.json:json` to 20240205

#### Minor improvements
- `[#66]` **[core]** Add support to JDK 21 TLS

***

## 1.2.1 <sup>(2023-04)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/jsonmerge?color=lightseagreen&versionPrefix=1.2.1)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:jsonmerge-*%20AND%20v:1.2.1)

#### Security improvements

- `[#35]` **[core]** Upgrade `gson` to 2.10.1
- `[#40]` **[core]** Upgrade `performetrics` to 2.4.0
- `[#41]` **[core]** Upgrade `org.json:json` to 20230227
- `[#44]` **[core]** Upgrade `json-smart` to 2.4.10
- `[#45]` **[core]** Upgrade `json-path` to 2.8.0
- `[#46]` **[core]** Upgrade `vert.x-core` to 4.4.1
- `[#47]` **[core]** Upgrade `jackson-databind` to 2.15.0

***

## 1.2.0 <sup>(2022-10)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/jsonmerge?color=lightseagreen&versionPrefix=1.2.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:jsonmerge-*%20AND%20v:1.2.0)

#### New features/enhancements

- `[#14]` **[core]** Add support to **Eclipse Vert.x**
- `[#18]` **[core]** Introduce new **JsonProviderFactory**
- `[#19]` **[core]** Parse and merge documents on a single operation
- `[#24]` **[cli]** Introduce `jsonmerge-cli`

#### Bug fixes

- `[#23]` **[core]** Fix NoClassDefFoundError in **JsonProviderFactory**

#### Security fixes

- `[#21]` **[core]** Upgrade `jackson-databind` to 2.13.4.2
- `[#25]` **[core]** Upgrade `vertx-core` to 4.3.4

***

## 1.1.0 <sup>(2022-09)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/jsonmerge?color=lightseagreen&versionPrefix=1.1.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:jsonmerge-*%20AND%20v:1.1.0)

#### New features/enhancements

- `[#08]` **[core]** Support deep merge of distinct objects inside array path
- `[#09]` **[core]** Additional options for merging arrays
- `[#10]` **[core]** Javadoc enhancements
- `[#13]` **[core]** Add methods to parse JSON
- `[#15]` **[core]** Merge options for deep elements in the document tree
- `[#16]` **[core]** Remove `commons-lang3` dependency

***

## 1.0.0 <sup>(2022-08)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/jsonmerge?color=lightseagreen&versionPrefix=1.0.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:jsonmerge-*%20AND%20v:1.0.0)

#### New features/enhancements

- `[#00]` **[core]** Migration from [Confectory](http://obvj.net/confectory); support to **json-smart**
- `[#01]` **[core]** Add support to **json.org** reference implementation
- `[#02]` **[core]** Add support to **Gson**
- `[#03]` **[core]** Add support to **Jackson**'s JsonNode
- `[#04]` **[core]** Log elapsed time of merge operation
