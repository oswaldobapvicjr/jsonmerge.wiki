## 1.2.0 <sup>(2022-10)</sup> [![Maven Central](https://img.shields.io/maven-central/v/net.obvj/jsonmerge?color=lightseagreen&versionPrefix=1.2.0)](https://search.maven.org/search?q=g:net.obvj%20AND%20a:jsonmerge-*%20AND%20v:1.2.0)

#### New features/enhancements

- `[#14]` **[core]** Add support to **Eclipse Vert.x**
- `[#18]` **[core]** Introduce new **JsonProviderFactory**
- `[#19]` **[core]** Parse and merge documents on a single operation
- `[#24]` **[cli]** Introduce `jsonmerge-cli`

#### Bug fixes

- `[#23]` **[core]** Fix NoClassDefFoundError in **JsonProviderFactory**

#### Security fixes

- `[#20]` **[core]** Upgrade `jackson-databind` to 2.13.4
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
