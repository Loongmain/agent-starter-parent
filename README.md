# model-router-starter

`model-router-starter` 是 model-router 系列 Starter 的 **父 POM（parent）与版本管理中心**。
它负责两类版本：

1. **依赖坐标版本**：Spring Boot 4.2.0、AgentScope Java 2.0.5，以及各模型扩展模块；
2. **子 Starter 发版版本**：例如 `chat-model-router.version`。

它不是聚合工程。`chat-model-router` 等子 Starter 是 **独立项目**，以本 POM 作为 Maven parent，
但不会被本项目的 `<modules>` 一起构建。

## 管理的内容

| 坐标 | 版本来源 |
| --- | --- |
| `org.springframework.boot:spring-boot-dependencies` | `${spring-boot.version}` = `4.2.0` |
| `io.agentscope:agentscope-core` | `${agentscope.version}` = `2.0.5` |
| `io.agentscope:agentscope-extensions-model-*` | `${agentscope.version}` = `2.0.5` |
| `com.wooloong:chat-model-router` | `${chat-model-router.version}` |

子 Starter 只声明依赖坐标，不写版本号；依赖版本统一由本 POM 的 `dependencyManagement` 管理。
新增子 Starter 时，在 `<properties>` 中增加其发版版本属性，并在 `dependencyManagement` 中增加对应坐标。

## 作为 Maven parent 使用

子项目通常通过 `relativePath` 直接找到同级父 POM；在 CI 或父项目不在同级目录时，
先在本机安装父 POM，或者确保它能从 Maven 仓库解析：

```bash
mvn -f model-router-starter/pom.xml clean install
```

子项目 POM：

```xml
<parent>
    <groupId>com.wooloong</groupId>
    <artifactId>model-router-starter</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <relativePath>../model-router-starter/pom.xml</relativePath>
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
            <groupId>com.wooloong</groupId>
            <artifactId>model-router-starter</artifactId>
            <version>1.0.0-SNAPSHOT</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

然后引入需要的子 Starter 即可，不需要再写版本：

```xml
<dependency>
    <groupId>com.wooloong</groupId>
    <artifactId>chat-model-router</artifactId>
</dependency>
```

## 发布流程

父项目和子项目分别发版。建议流程：

1. 修改子项目 `<version>`，并同步修改父 POM 的 `chat-model-router.version`；
2. 如果父 POM 自身有变更，提升父 POM 的 `<version>`，并同步修改子项目 `<parent><version>`；
3. 先在本地 `mvn clean install` 父 POM，保证子项目能解析到最新的依赖管理；
4. `mvn clean deploy` 发布子 Starter；
5. 最后 `mvn clean deploy` 发布父 POM。

发布前请按实际仓库配置父 POM 的 `distributionManagement` 和 Maven `settings.xml` 凭据。

## 关联项目

- `chat-model-router` — 配置驱动的多厂商 Chat Model Starter，以本 POM 作为 Maven parent。
