# agent-starter-parent

`agent-starter-parent` 是 model-router 与 agent 系列 Starter 的 **父 POM（parent）与版本管理中心**。
它负责两类版本：

1. **依赖坐标版本**：Spring Boot 4.2.0、AgentScope Java 2.0.5，以及各模型扩展模块；
2. **子 Starter 发版版本**：例如 `chat-model-router.version`、`embedding-rerank-router.version`、`decision-model-router.version`、`react-agent.version`。

它不是聚合工程。`chat-model-router` 等子 Starter 是 **独立项目**，以本 POM 作为 Maven parent，
但不会被本项目的 `<modules>` 一起构建。

当前版本为 `0.1.0-SNAPSHOT`，用于先发布到 Central Portal 的 snapshot 仓库进行联调验证；
验证通过后再改为 `0.1.0` 正式发布。

## 管理的内容

| 坐标 | 版本来源 |
| --- | --- |
| `org.springframework.boot:spring-boot-dependencies` | `${spring-boot.version}` = `4.2.0` |
| `io.agentscope:agentscope-core` | `${agentscope.version}` = `2.0.5` |
| `io.agentscope:agentscope-extensions-model-*` | `${agentscope.version}` = `2.0.5` |
| `io.agentscope:agentscope-extensions-rag-simple` | `${agentscope.version}` = `2.0.5` |
| `io.agentscope:agentscope-extensions-jev` | `${agentscope.version}` = `2.0.5` |
| `io.github.loongmain:chat-model-router` | `${chat-model-router.version}` |
| `io.github.loongmain:embedding-rerank-router` | `${embedding-rerank-router.version}` |
| `io.github.loongmain:decision-model-router` | `${decision-model-router.version}` |
| `io.github.loongmain:react-agent` | `${react-agent.version}` |

子 Starter 只声明依赖坐标，不写版本号；依赖版本统一由本 POM 的 `dependencyManagement` 管理。
新增子 Starter 时，在 `<properties>` 中增加其发版版本属性，并在 `dependencyManagement` 中增加对应坐标。

## 配置前缀

所有依赖方配置统一以 `loongmain` 开头：

```text
loongmain.model-router.chat.*
loongmain.model-router.embedding.*
loongmain.model-router.rerank.*
loongmain.model-router.decision.*
loongmain.agent.*
```

例如原来的 `model-router.chat.*` 改为 `loongmain.model-router.chat.*`，原来的
`loong-agent.*` 改为 `loongmain.agent.*`。`react-agent` 的配置根节点是
`loongmain.agent`。

## 作为 Maven parent 使用

子项目通常通过 `relativePath` 直接找到同级父 POM；在 CI 或父项目不在同级目录时，
先在本机安装父 POM，或者确保它能从 Maven 仓库解析：

```bash
mvn -f agent-starter-parent/pom.xml clean install -Dgpg.skip=true
```

子项目 POM：

```xml
<parent>
    <groupId>io.github.loongmain</groupId>
    <artifactId>agent-starter-parent</artifactId>
    <version>0.1.0-SNAPSHOT</version>
    <relativePath>../agent-starter-parent/pom.xml</relativePath>
</parent>
```

当子项目与父项目不在同一父目录时，将 `relativePath` 改为空，或先 `deploy` 父 POM：

```xml
<relativePath/>
```

## 下游使用

下游可以通过导入本 POM 统一管理 starter 及其第三方依赖版本：

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.github.loongmain</groupId>
            <artifactId>agent-starter-parent</artifactId>
            <version>0.1.0-SNAPSHOT</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

然后引入需要的子 Starter 即可，不需要再写版本：

```xml
<dependency>
    <groupId>io.github.loongmain</groupId>
    <artifactId>chat-model-router</artifactId>
</dependency>
```

## 使用 Central Portal Snapshot 验证

`io.github.loongmain` namespace 开启 SNAPSHOT 支持后，将父项目和子项目都改为
`0.1.0-SNAPSHOT` 并执行 `clean deploy`，`central-publishing-maven-plugin:0.12.0`
会自动把构件上传到 Central Portal 的 snapshot 仓库，不需要额外配置 `distributionManagement`。

发布顺序仍然是先父后子。验证方需要在消费项目中显式加入 snapshot 仓库：

```xml
<repositories>
    <repository>
        <id>central-portal-snapshots</id>
        <name>Central Portal Snapshots</name>
        <url>https://central.sonatype.com/repository/maven-snapshots/</url>
        <releases>
            <enabled>false</enabled>
        </releases>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </repository>
</repositories>
```

snapshot 可以重复覆盖，Central 会清理长期未更新的旧 snapshot（目前约 90 天），
并且 snapshot 不经过正式发布校验。验证通过后，把父 POM、各子项目版本属性、
各子项目 parent 版本和子项目自身版本统一改为 `0.1.0`，再按下面的正式发布流程发布。

使用 Maven 3.10+ 时，snapshot 发布走 Maven 的 snapshot 仓库凭证匹配，需要在
`settings.xml` 的 `central` server 中声明 Central Portal 的 origin：

```xml
<server>
    <id>central</id>
    <!-- username/password 保持原来的 Portal User Token -->
    <repositoryOrigins>
        <repositoryOrigin>https://central.sonatype.com</repositoryOrigin>
    </repositoryOrigins>
</server>
```

否则 Maven 3.10 会提示 `Not using credentials of server 'central'`，并可能以 401 失败。
这是因为服务器 `central` 同时被 Maven 的默认 Maven Central 仓库使用，凭据作用域只包含了
`https://repo.maven.apache.org`。加上上面的 origin 后，`central` token 才会被发送到
`https://central.sonatype.com/repository/maven-snapshots/`。

## 正式发布到 Maven Central

父 POM 已经配置：

- `io.github.loongmain` namespace 与 Apache-2.0 元数据；
- `maven-gpg-plugin`，在 `verify` 阶段签名；
- `central-publishing-maven-plugin`，`publishingServerId=central`、自动发布并等待发布完成；
- source/javadoc 插件的版本管理（子项目负责生成对应构件）。

发布前请确认：

1. Central Portal 中 `io.github.loongmain` 已完成 namespace 验证；
2. Maven 的 `settings.xml`（用户级或全局）中已配置 server id 为 `central` 的 Portal User Token；
3. 本机已安装 GPG，已生成密钥，并将公钥发布到 `keyserver.ubuntu.com`；
4. IDEA 使用的 Maven 与 `settings.xml` 是同一份，能读取到 `central` server 和 GPG 密钥。
5. 使用 Maven 3.x（当前验证版本为 3.10.2）；`central-publishing-maven-plugin:0.12.0` 尚不支持 Maven 4.x。

GPG 生成与公钥发布：

```bash
# macOS 如未安装 GPG，可先执行：brew install gnupg pinentry-mac
gpg --full-generate-key
gpg --list-secret-keys --keyid-format=long
gpg --keyserver keyserver.ubuntu.com --send-keys <KEY_ID>
```

本地不发布时的构建可以跳过签名：

```bash
mvn -f agent-starter-parent/pom.xml clean verify -Dgpg.skip=true
```

正式发布时先发布父 POM，再发布子项目。原因是子项目的 `<parent>` 需要从 Maven Central 解析到父 POM。
父 POM 设置了 `autoPublish=true` 和 `waitUntil=published`，执行 `deploy` 后会等待发布完成：

```bash
mvn -f agent-starter-parent/pom.xml clean deploy
mvn -f chat-model-router/pom.xml clean deploy
mvn -f embedding-rerank-router/pom.xml clean deploy
mvn -f decision-model-router/pom.xml clean deploy
mvn -f react-agent/pom.xml clean deploy
```

在 IDEA 中也可以直接发布：

1. 打开 `agent-starter-parent` 项目，在 Maven 工具窗口执行 Lifecycle 的 `clean`，再执行 `deploy`；
2. 等待控制台出现发布完成；
3. 打开需要发布的子项目（`chat-model-router`、`embedding-rerank-router`、`decision-model-router`、`react-agent`），同样执行 `clean` → `deploy`。

发布前请确保 IDEA 的 Maven 设置使用了带有 `central` server 的 `settings.xml`，并且 GPG 私钥对本机用户可用。
`central-publishing-maven-plugin` 会接管 `mvn deploy`，不需要配置 `distributionManagement`。

下次发版时同步修改：

- 父 POM 的 `<version>`；
- 父 POM 中各子项目的版本属性，例如 `chat-model-router.version`、`embedding-rerank-router.version`、`decision-model-router.version`、`react-agent.version`；
- 各子项目的 `<version>`；
- 各子项目 `<parent><version>`。

已经发布到 Maven Central 的版本不能覆盖，修改只能通过提升版本号重新发布。

## License

本项目使用 [Apache License, Version 2.0](LICENSE)。

## 关联项目

- `chat-model-router` — 配置驱动的多厂商 Chat Model Starter，以本 POM 作为 Maven parent。
- `embedding-rerank-router` — 配置驱动的多厂商 Embedding / Rerank 模型 Starter，以本 POM 作为 Maven parent。
- `decision-model-router` — 配置驱动的 AgentScope JEV 决策模型 Starter，以本 POM 作为 Maven parent。
- `react-agent` — 配置驱动的多 AgentScope ReActAgent Starter，可通过配置创建多个 ReActAgent，以本 POM 作为 Maven parent。
