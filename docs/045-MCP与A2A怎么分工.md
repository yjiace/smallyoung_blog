---
title: MMCP 与 A2A 到底怎么分工？用 Spring AI 2.1 搭一套跨智能体协作原型
category: 人工智能
tags: [MCP, A2A, Spring AI, 多智能体, Java]
description: MCP 管 Agent 调工具，A2A 管 Agent 找同事。本文用 Spring AI 2.1.1 搭一套三服务协作原型，讲清分工边界、无状态 MCP 配置、超时陷阱与安全清单，读完即可动手实践。
author: smallyoung
date: 2026-12-30
dateModified: 2026-12-30
keywords: [MCP, A2A, Spring AI 2.1, 跨智能体协作, spring-ai-a2a, 无状态 MCP]
cover: //cdn.smallyoung.cn/smallyoung_blog/mcp-a2a-spring/1.png
---


> 结论先行：**调用一个确定的能力，用 MCP；把一个目标交给另一个会自己做决策的系统，用 A2A。** 两者是上下两层，不是二选一。本文用三个 Spring Boot 服务搭出这套分层，并指出版本兼容、超时和安全上的坑。
>
> 📌 **核心论文**：[A survey of agent interoperability protocols: Model Context Protocol (MCP), Agent Communication Protocol (ACP), Agent-to-Agent Protocol (A2A), and Agent Network Protocol (ANP)](https://arxiv.org/abs/2505.02279)（arXiv:2505.02279）
>
> 📌 **适合人群**：会 Spring Boot、刚接触 Agent 开发的后端工程师

![MCP 与 A2A 分层协作示意图](//cdn.smallyoung.cn/smallyoung_blog/mcp-a2a-spring/0.png)

<MindMapFloat title="MCP 与 A2A 知识图谱">

```mindmap-data
# MCP 与 A2A
## 分工判断
- 对方是否自己做决策
- 一次调用还是一个任务
- 是否跨团队边界
## 协议机制
- MCP 无状态请求
- Agent Card 发现
- 任务状态流转
## 工程落地
- 编排者走 A2A
- 专家内部走 MCP
- 三服务独立部署
## 版本与超时
- spring-ai-a2a 基线较旧
- 默认 30 秒阻塞超时
## 安全治理
- 认证需自己加
- 限制请求体大小
- 身份逐跳传递
```

</MindMapFloat>

## 关于本文档

本文面向想把“单个聊天机器人”拆成“多个协作 Agent”的 Java 开发者，重点是边界怎么划、原型怎么搭。版本信息截至 2026 年 12 月 28 日。示例中的 Java 代码已对照 Spring AI v2.1.1、spring-ai-a2a v0.4.0、A2A Java SDK v1.4.0.Final 的源码做过类型检查（Spring 框架注解以桩代替），**POM、YAML 未做构建验证，也未做端到端运行**，请按第 3 节的版本说明自行联调。

- ✅ 一张表判断该用 MCP 还是 A2A
- ✅ MCP 2026-07-28 无状态版本的服务端与客户端配置
- ✅ 用 `spring-ai-a2a` 0.4.0 暴露专家 Agent
- ✅ 用 A2A Java SDK 1.4.0 编写编排端
- ✅ 超时、版本、安全三类常见问题

## 1. 为什么一个 Agent 挂满工具会失控

### 1.1 单体 Agent 的工作方式

想象一个客服 Agent：订单、退款、物流、发票的接口全部注册成它的工具。它就像一个身兼数职的员工，每接一个问题，都要先翻一遍所有工具说明书。

```mermaid
flowchart LR
    U[👤 用户] --> A[🤖 全能 Agent]
    A --> T1[订单接口]
    A --> T2[退款接口]
    A --> T3[物流接口]
    A --> T4[发票接口]
    style A fill:#ffebee
```

### 1.2 规模变大后的三个问题

工具和业务一多，问题主要不在协议，而在职责没有边界。

| 问题 | 具体表现 | 场景举例 |
|------|----------|----------|
| 上下文膨胀 | 每次请求携带大量工具描述 | 问物流，却带着发票工具的说明 |
| 发布耦合 | 一个团队改工具，整个 Agent 要回归 | 退款规则调整影响订单查询 |
| 权限过大 | 一个进程握有所有系统凭证 | 提示注入后可波及退款系统 |

> [!IMPORTANT]
> 拆分的依据是**责任边界**。只有一个团队、几个工具时，单 Agent 加 MCP 就够了，不必上 A2A。

![为什么一个 Agent 挂满工具会失控](//cdn.smallyoung.cn/smallyoung_blog/mcp-a2a-spring/2.png)

## 2. MCP 与 A2A 的分工边界

### 2.1 插座与同事：两种协作关系

MCP 常被比作 USB-C：接上就能用。A2A 更像给另一个部门发工单：你说清目标，对方自己决定怎么做，过程中可能反问你。A2A 规范 1.0 用 Agent Card 描述能力，用带状态的 Task 承载工作。

```mermaid
flowchart TB
    subgraph 横向["🤝 A2A：Agent 之间"]
        O[编排 Agent] -->|委派目标| S[订单专家 Agent]
    end
    subgraph 纵向["🔧 MCP：Agent 到工具"]
        S -->|调用工具| M[订单 MCP Server]
        M --> D[(订单数据)]
    end
    style 横向 fill:#e3f2fd
    style 纵向 fill:#fff3e0
```

| 维度 | MCP（2026-07-28） | A2A（1.0） |
|------|------|------|
| 连接对象 | Agent 到工具、资源、提示词 | Agent 到独立的 Agent |
| 交互单位 | 一次工具调用或资源读取 | 有生命周期的任务 |
| 发现方式 | `server/discover`、`tools/list` | `/.well-known/agent-card.json` |
| 对方内部 | 暴露明确的参数结构 | 黑盒，只暴露技能 |
| 长任务 | 可选扩展 | 核心能力 |

![插座与同事](//cdn.smallyoung.cn/smallyoung_blog/mcp-a2a-spring/3.png)

### 2.2 三个问题快速判断

按顺序回答下面三个问题，多数场景就能定下来。

```mermaid
flowchart TB
    Q1{对方需要自己推理和决策吗} -->|否| M[用 MCP]
    Q1 -->|是| Q2{需要独立发布、独立授权或跨框架接入吗}
    Q2 -->|否| L[进程内子 Agent]
    Q2 -->|是| A[用 A2A]
    style M fill:#fff3e0
    style A fill:#e3f2fd
```

| 需求 | 选择 | 理由 |
|------|------|------|
| 按订单号查状态 | MCP | 输入输出确定 |
| 判断订单能否退款并解释 | A2A | 需要规则推理，归订单团队 |
| 同一应用内拆“规划”和“总结” | 进程内编排 | 加网络协议只添延迟 |

> [!CAUTION]
> 常见反模式有两个：把整个专家 Agent 包成一个普通的 MCP 工具，调用方拿不到 A2A 那套任务生命周期（MCP 可用多轮往返补充输入、用任务扩展处理长任务，但需两端支持）；或把一个查询接口包装成 A2A Agent，白白多一次模型调用。前者在简单、短耗时的场景下可以接受，但要清楚取舍。

![架构路由协议](//cdn.smallyoung.cn/smallyoung_blog/mcp-a2a-spring/4.png)

### 2.3 无状态 MCP 改变了什么

2026-07-28 版 MCP 取消了 `initialize` 握手和会话。每个请求在 `_meta` 里携带协议版本与客户端能力，任意实例都能应答，负载均衡更简单。

| 变化 | 对你的影响 |
|------|------------|
| 无会话 | 不再需要会话粘滞 |
| `server/discover` 替代握手 | 能力按需发现 |
| 反向请求改为多轮往返 | 多实例需共享 `request-state-secret` |
| 新旧协议不直接兼容 | 需两端版本匹配或实现双版本；Spring AI 中按连接选择 `LEGACY` 或 `MODERN` |

> [!NOTE]
> 无状态指的是**协议层**。订单是否已退款这类业务状态，仍需你自己持久化。

![无状态MCP带来的部署革命](//cdn.smallyoung.cn/smallyoung_blog/mcp-a2a-spring/5.png)

### 2.4 用一个退款请求走查分工

把“订单 A1001 能退款吗”拆开看，里面其实混着三类工作：理解用户想问什么、拿到订单事实、按业务规则得出结论。第一类属于直接面对用户的编排者；第二类是确定性的查询，输入订单号就应当得到同样结构的记录；第三类需要结合规则解释原因，并且规则由订单团队维护，会随促销、品类和地区不断调整。

所以边界落在这里：编排者不需要知道“签收 7 天内可退”这条规则，它只需要知道有一个专家能回答退款问题。订单团队哪天把期限改成 15 天、换了模型，或者在内部增加风控查询，编排者一行代码都不用动。反过来，如果编排者直接调用订单查询工具，规则就会被复制到编排者的提示词里，两个团队从此要一起发版。

| 工作 | 归属 | 用什么 | 变化时谁发版 |
|------|------|--------|--------------|
| 理解意图、组织回复 | 编排 Agent | 模型 | 平台团队 |
| 判断退款资格 | 订单专家 | A2A 暴露 | 订单团队 |
| 读取订单记录 | 订单 MCP Server | MCP 暴露 | 订单团队 |

划分时还要算一笔账。每多一层 Agent，就多至少一次模型调用，延迟、费用和出错点都会增加。因此建议先问“这一跳换来了什么”：如果换来的只是代码目录更整齐，用进程内模块就够了；换来独立发布、独立授权或跨框架接入时，这笔开销才值得。

![案例解构](//cdn.smallyoung.cn/smallyoung_blog/mcp-a2a-spring/6.png)

## 3. 原型架构与版本选型

### 3.1 三个服务各管什么

原型场景：用户问“订单 A1001 能退款吗”。编排者只负责找对人，订单专家负责判断，MCP Server 只负责给数据。

```mermaid
sequenceDiagram
    participant U as 👤 用户
    participant O as 编排 Agent :8080
    participant S as 订单专家 :10002
    participant M as MCP Server :8081
    U->>O: A1001 能退款吗
    O->>S: A2A 发送任务
    S->>M: MCP 调用 queryOrder
    M-->>S: 订单数据
    S-->>O: Artifact（结论）
    O-->>U: 回复
```

![三层原型架构拓扑](//cdn.smallyoung.cn/smallyoung_blog/mcp-a2a-spring/7.png)

### 3.2 版本清单与兼容风险

Spring AI 2.1.0 于 2026 年 11 月 20 日 GA，当前维护版是 2.1.1。社区项目 `spring-ai-a2a` 的 0.4.0 标签则是基于 Spring AI 2.0.1、Spring Boot 4.1.1 构建的。

| 组件 | 版本 | 说明 |
|------|------|------|
| JDK | 21 | 示例使用 record |
| Spring Boot | 4.2.1 | 2.1.1 的构建基线 |
| Spring AI | 2.1.1 | 含现代 MCP 客户端与服务端 |
| spring-ai-a2a | 0.4.0 | 社区项目，非 Spring AI 核心 |
| A2A Java SDK | 1.4.0.Final | 0.4.0 使用的版本 |

> [!WARNING]
> “spring-ai-a2a 0.4.0 + Spring AI 2.1.1”这一组合**未经本文验证**。另外，`v0.4.0` 标签内的 README 快速开始仍是旧版 SDK 写法，主分支已在 [PR #25](https://github.com/spring-ai-community/spring-ai-a2a/pull/25) 中更新，请看主分支文档。若遇到兼容问题，可整体退回 Spring AI 2.0.4 或更高的 2.0.x（更早版本含已知 CVE）和 Spring Boot 4.1.x，把 MCP 服务端改为 `STATELESS` 协议、删掉 `modern` 配置段和客户端的 `protocol: MODERN`。

三个服务共用下面的依赖管理：

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>4.2.1</version>
</parent>
<dependencyManagement>
  <dependencies>
    <!-- 统一 Spring AI 版本 -->
    <dependency>
      <groupId>org.springframework.ai</groupId>
      <artifactId>spring-ai-bom</artifactId>
      <version>2.1.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

## 4. 动手搭建订单协作原型

### 4.1 订单 MCP Server：只提供事实

三段程序都要放在具名包里（Spring Boot 不支持在默认包上做组件扫描）。

依赖为 `spring-ai-starter-mcp-server-webmvc`。工具像仓库管理员：你报单号，它给记录，不做判断。

```yaml
server:
  port: 8081
spring:
  ai:
    mcp:
      server:
        protocol: MODERN          # 启用 2026-07-28 版本
        modern:
          max-request-size: 1MB   # 默认 16MB，按业务收紧
```

```java
package com.example.ordermcp;

import java.util.Map;
import org.springframework.ai.mcp.annotation.McpTool;
import org.springframework.ai.mcp.annotation.McpToolParam;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class OrderMcpApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderMcpApplication.class, args);
    }
}

// 实际项目中请拆成独立文件
@Component
class OrderTools {

    record Order(String id, String status, int daysSinceDelivery) {}

    // 演示数据，生产环境换成数据库查询
    private final Map<String, Order> orders =
            Map.of("A1001", new Order("A1001", "DELIVERED", 3));

    @McpTool(name = "queryOrder", description = "按订单号查询订单状态和签收天数")
    public Order queryOrder(@McpToolParam(description = "订单号") String orderId) {
        // 查不到时返回明确状态，避免模型猜测
        return orders.getOrDefault(orderId, new Order(orderId, "NOT_FOUND", -1));
    }
}
```

### 4.2 订单专家 Agent：内用 MCP，外开 A2A

在依赖管理之外，加入以下依赖（另加 `spring-boot-starter-webmvc`）：

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-mcp-client</artifactId>
</dependency>
<dependency>
  <groupId>org.springaicommunity</groupId>
  <artifactId>spring-ai-a2a-server-autoconfigure</artifactId>
  <version>0.4.0</version>
</dependency>
```

```yaml
server:
  port: 10002
  servlet:
    context-path: /orders-agent
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
    mcp:
      client:
        streamable-http:
          connections:
            orders:
              url: http://localhost:8081
              protocol: MODERN      # 不写则默认走旧协议
a2a:
  authorization:
    required: false           # 仅限本机演示，见下方说明
  blocking:
    agent:
      timeout:
        seconds: 90                 # SDK 默认 30 秒
```

> [!CAUTION]
> A2A Java SDK 默认**拒绝所有任务操作**：没有 `TaskAuthorizationProvider` Bean 时，连发送任务都会返回 `TaskNotFoundError`。原型用 `a2a.authorization.required: false` 放开，这会让任何调用者都能读取和取消任务。生产环境必须删掉这一项，改为实现 `TaskAuthorizationProvider`，并接入认证。

```java
package com.example.orderagent;

import java.util.List;
import org.a2aproject.sdk.server.agentexecution.AgentExecutor;
import org.a2aproject.sdk.spec.*;
import org.springaicommunity.a2a.server.executor.DefaultAgentExecutor;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.tool.ToolCallbackProvider;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class OrderAgentApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderAgentApplication.class, args);
    }

    // 1. 名片：告诉别人“我是谁、会什么、在哪里”
    @Bean
    AgentCard agentCard() {
        return AgentCard.builder()
                .name("order-agent")
                .description("查询订单并判断是否符合退款条件")
                .version("1.0.0")
                .supportedInterfaces(List.of(new AgentInterface(
                        "JSONRPC", "http://localhost:10002/orders-agent/")))
                .capabilities(AgentCapabilities.builder().streaming(false).build())
                .defaultInputModes(List.of("text"))
                .defaultOutputModes(List.of("text"))
                .skills(List.of(AgentSkill.builder()
                        .id("refund_check")
                        .name("退款资格判断")
                        .description("根据订单号判断能否退款，只做判断不执行退款")
                        .tags(List.of("order", "refund"))
                        .build()))
                .build();
    }

    // 2. 执行器：把 A2A 任务交给 ChatClient
    @Bean
    AgentExecutor agentExecutor(ChatClient.Builder builder, ToolCallbackProvider mcpTools) {
        ChatClient chatClient = builder.clone()
                .defaultSystem("""
                        你是订单专家。必须先用工具查询订单，禁止编造。
                        规则：状态为 DELIVERED 且签收不超过 7 天才可退款。
                        """)
                .defaultTools(mcpTools)   // 传 Provider，让工具按请求解析
                .build();

        return new DefaultAgentExecutor(chatClient, (chat, ctx) ->
                chat.prompt()
                    .user(DefaultAgentExecutor.extractTextFromMessage(ctx.getMessage()))
                    .call()
                    .content());
    }
}
```

> [!TIP]
> 退款期限这类硬规则，生产环境应写在 Java 代码里校验。提示词适合解释结论，不适合当风控。

### 4.3 编排 Agent：通过 A2A 找同事

依赖为 Web、OpenAI starter，以及 `org.a2aproject.sdk` 下的 `a2a-java-sdk-client` 与 `a2a-java-sdk-client-transport-jsonrpc`（均为 `1.4.0.Final`）。远程 Agent 在这里被封装成一个本地方法，模型据此决定何时委派。

```java
package com.example.orchestrator;

import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.TimeoutException;
import java.util.function.BiConsumer;
import java.util.stream.Collectors;
import org.a2aproject.sdk.A2A;
import org.a2aproject.sdk.client.*;
import org.a2aproject.sdk.client.config.ClientConfig;
import org.a2aproject.sdk.client.transport.jsonrpc.JSONRPCTransport;
import org.a2aproject.sdk.client.transport.jsonrpc.JSONRPCTransportConfig;
import org.a2aproject.sdk.spec.*;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Component;

@Component
public class OrderAgentClient {

    private static final Logger log = LoggerFactory.getLogger(OrderAgentClient.class);
    private static final String URL = "http://localhost:10002/orders-agent";

    @Tool(description = "把订单与退款资格问题交给订单专家，task 需包含订单号")
    public String askOrderAgent(String task) {
        try {
            // 1. 发现：读取 Agent Card（生产环境应缓存）
            AgentCard card = A2A.getAgentCard(URL);
            CompletableFuture<String> result = new CompletableFuture<>();

            // 2. 响应可能是直接消息，也可能是任务
            BiConsumer<ClientEvent, AgentCard> consumer = (event, c) -> {
                if (event instanceof MessageEvent m) {
                    result.complete(text(m.getMessage().parts()));
                } else if (event instanceof TaskEvent t) {
                    Task task0 = t.getTask();
                    if (task0.status().state() == TaskState.TASK_STATE_COMPLETED) {
                        result.complete(task0.artifacts().stream()
                                .map(a -> text(a.parts()))
                                .collect(Collectors.joining("\n")));
                    } else {
                        // 失败或未完成都要显式告知，不能当成功处理
                        result.complete("订单专家尚未完成，任务 " + task0.id()
                                + "，状态 " + task0.status().state() + "。请勿重复提交");
                    }
                }
            };

            // 3. 非流式的 sendMessage 会一直阻塞，放到另一线程，下面的超时才有效
            //    原型用公共线程池；生产环境请换专用线程池，并配置 HTTP 超时
            CompletableFuture.runAsync(() -> {
                try (Client client = Client.builder(card)
                        .clientConfig(new ClientConfig.Builder()
                                .setAcceptedOutputModes(List.of("text")).build())
                        .withTransport(JSONRPCTransport.class, new JSONRPCTransportConfig())
                        .addConsumers(List.of(consumer))
                        .build()) {
                    client.sendMessage(Message.builder()
                            .role(Message.Role.ROLE_USER)
                            .parts(List.of(new TextPart(task)))
                            .build());
                } catch (Exception e) {
                    result.completeExceptionally(e);
                }
            });
            return result.get(100, TimeUnit.SECONDS);  // 略大于服务端超时
        } catch (TimeoutException e) {
            log.warn("等待订单专家超时", e);
            return "订单专家响应超时，任务可能仍在执行，请勿重复提交";
        } catch (Exception e) {
            log.error("调用订单专家失败", e);
            return "调用订单专家失败，请稍后重试";
        }
    }

    private static String text(List<Part<?>> parts) {
        return parts.stream()
                .filter(TextPart.class::isInstance)
                .map(p -> ((TextPart) p).text())
                .collect(Collectors.joining());
    }
}
```

```java
package com.example.orchestrator;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;

@SpringBootApplication
@RestController
public class OrchestratorApplication {

    private final ChatClient chat;

    OrchestratorApplication(ChatClient.Builder builder, OrderAgentClient orderAgent) {
        this.chat = builder
                .defaultSystem("订单和退款问题交给订单专家，不要自行判断。")
                .defaultTools(orderAgent)
                .build();
    }

    @GetMapping("/ask")
    String ask(@RequestParam String q) {
        return chat.prompt().user(q).call().content();
    }

    public static void main(String[] args) {
        SpringApplication.run(OrchestratorApplication.class, args);
    }
}
```

编排端不写配置文件时监听 8080，OpenAI 密钥从环境变量 `OPENAI_API_KEY` 读取。

### 4.4 启动顺序与分层验证

按 8081、10002、8080 的顺序启动，并从底层向上验证，出错时能快速定位。

```bash
# 1. 看专家的名片是否可读
curl http://localhost:10002/orders-agent/.well-known/agent-card.json

# 2. 端到端提问
curl -G http://localhost:8080/ask --data-urlencode "q=订单 A1001 能退款吗"
```

| 检查点 | 失败时看哪里 |
|--------|--------------|
| 名片返回 404 | `context-path` 与依赖是否生效 |
| 专家答不出订单 | MCP 连接的 `url` 和 `protocol` |
| 约 30 秒后返回 `TASK_STATE_WORKING` | `a2a.blocking.agent.timeout.seconds` 是否生效 |
| 立即调用失败，日志含 `TaskNotFoundError` | `a2a.authorization.required` 或授权提供者 |

## 5. 上线前的超时与安全清单

### 5.1 超时要一层层对齐

超时像接力赛：外层必须比内层跑得久，否则外层先放弃，内层还在白白消耗 token。

```mermaid
flowchart LR
    A[编排等待 100s] --> B[A2A 服务端 90s] --> C[MCP 单次请求 20s]
    style A fill:#e3f2fd
    style C fill:#fff3e0
```

| 位置 | 配置 | 默认值 |
|------|------|--------|
| A2A 服务端阻塞等待 | `a2a.blocking.agent.timeout.seconds` | 30 秒 |
| MCP 单次交换 | `spring.ai.mcp.client.request-timeout` | 20 秒 |
| MCP 整次调用 | `spring.ai.mcp.client.modern.call-timeout` | 无 |
| 编排端等待 | 代码中的 `result.get`（发送须在另一线程） | 自定 |

另外，模型调用自身和编排端 HTTP 传输也有超时，联调时应一并确认。A2A 服务端阻塞等待超时后**不会报错**，而是返回当时的任务状态（通常是 `WORKING`），任务继续在后台执行。

耗时更长的任务不应继续调大数字。注意 `spring-ai-a2a` 0.4.0 不支持流式，默认的推送发送器也是空实现；可以让客户端立即返回后用 `GetTask` 轮询（需保存任务标识），或换用支持流式的实现。

![生产级护栏：超时配置的接力赛](//cdn.smallyoung.cn/smallyoung_blog/mcp-a2a-spring/11.png)

### 5.2 版本升级修掉了哪些漏洞

2.1.1 修复了三个 CVE，其中两个与 MCP 服务端直接相关。

| CVE | 问题 |
|-----|------|
| CVE-2026-59490 | Streamable HTTP 启动器缺少会话空闲超时和数量限制 |
| CVE-2026-59493 | WebMVC MCP 传输的请求体无上限，可耗尽堆内存 |
| CVE-2026-59491 | PDF 段落读取器处理不可信文件时可被拒绝服务 |

> [!WARNING]
> “会话超时和数量限制”针对的是**有会话**的 Streamable HTTP，不是无状态 MCP 的新特性。不要以为切到 `MODERN` 就自动获得限流，仍需在网关做速率与并发限制。

### 5.3 三服务之间的信任

本文原型**没有任何认证**，并且关闭了任务授权检查，只能本机演示。上线前至少补齐下面几项。

| 风险 | 措施 |
|------|------|
| 任何人可给专家派任务 | 用 Spring Security 保护 A2A 端点 |
| 用户身份在跨跳时丢失 | 逐跳传递令牌，MCP 侧用 `McpHttpRequestCustomizer` |
| 远程 Agent 返回恶意指令 | 把返回内容当数据，敏感操作需人工确认 |
| Agent Card 被冒充 | 固定可信地址，使用 HTTPS |

> [!CAUTION]
> 现代 MCP 服务端默认拒绝带 `Origin` 头的请求（返回 403）。浏览器直连时应配置允许来源的白名单，不要直接用 `NOOP` 关闭校验。

![生产级护栏：跨越原型的信任边界](//cdn.smallyoung.cn/smallyoung_blog/mcp-a2a-spring/12.png)

### 5.4 任务状态不能只看成功

A2A 的价值有一大半在任务状态上。原型里的专家是“一问一答”，但真实业务中它经常做不完：缺订单号、需要二次授权，或者超出职责范围。编排端应该对不同状态做不同处理，而不是一律回复“系统繁忙”。

| 状态 | 含义 | 编排端建议动作 |
|------|------|----------------|
| `COMPLETED` | 已完成 | 读取 Artifact 回复用户 |
| `INPUT_REQUIRED` | 需要补充信息 | 向用户追问，并带上同一任务标识继续 |
| `AUTH_REQUIRED` | 需要授权 | 引导用户完成授权 |
| `REJECTED` | 对方拒绝 | 说明超出范围，转人工或换专家 |
| `FAILED` | 执行出错 | 记录任务标识，按幂等性决定是否重试 |
| `WORKING` | 仍在处理 | 轮询、订阅或等待推送，不要重新派单 |

需要注意，示例代码只把 `COMPLETED` 当成功，其余状态原样报告；`DefaultAgentExecutor` 也只覆盖开始、完成、失败和取消。如果专家需要向用户追问，应当自己实现 `AgentExecutor`，并在编排端保存任务标识和会话上下文。

> [!IMPORTANT]
> 超时不等于失败。对方可能仍在执行，如果任务会产生退款、下单这类副作用，重试前必须先查任务状态，并用业务幂等键防止重复执行。

![超越成功与失败：A2A任务状态机](//cdn.smallyoung.cn/smallyoung_blog/mcp-a2a-spring/13.png)

### 5.5 从原型走向生产

原型刻意省掉了很多东西，方便看清协议边界。迁移到生产环境时，建议按下面的顺序补齐，每一步都有可验证的结果。

| 顺序 | 要做的事 | 验收方式 |
|------|----------|----------|
| 1 | 把服务地址移到配置，Agent Card 使用对外地址 | 换环境不改代码 |
| 2 | 缓存 Agent Card，并设置刷新时间 | 专家短暂重启不影响启动 |
| 3 | 加认证与按技能授权 | 无令牌请求被拒绝 |
| 4 | 任务存储持久化 | 重启后仍能查到任务 |
| 5 | 跨三个服务串联链路追踪 | 一次提问能看到完整调用链 |
| 6 | 建立回归问题集 | 改提示词或换模型后结论一致 |

其中第 4 步容易被忽略。MCP 协议层无状态，不代表 A2A 服务端也可以随意扩容：任务记录如果只在内存里，多实例部署时查询请求落到另一台机器就会找不到任务。扩容前应先确认任务存储和事件队列的实现方式。

评估时也要分层：MCP 工具用普通单元测试验证返回数据；专家 Agent 用固定问题集验证结论，例如已签收 3 天、已签收 10 天、订单不存在三种情况；编排端只验证有没有找对专家、有没有如实转述。分层测试能让你在结论出错时，很快知道是数据、规则还是路由的问题。

![从原型走向生产的六步阶梯](//cdn.smallyoung.cn/smallyoung_blog/mcp-a2a-spring/14.png)

## 6. 总结与下一步

### 6.1 一页速记

| 概念 | 一句话 |
|------|--------|
| MCP | Agent 用工具和数据的接口 |
| A2A | Agent 委派任务给另一个 Agent |
| Agent Card | Agent 的名片 |
| Task | 带状态的工作单 |
| 分层原则 | 对外 A2A，对内 MCP |

### 6.2 进阶方向

Spring 团队另有孵化项目 Spring AI Agent，0.8.1 增加了 A2A 的 JSON-RPC、HTTP+JSON 与 gRPC 服务端传输，值得跟踪。

| 方案 | 优点 | 代价 |
|------|------|------|
| spring-ai-a2a 0.4.0 | 代码少，示例直接 | 社区项目，基线为 2.0.x |
| Spring AI Agent 0.8.1 | 面向 2.1，传输更多 | 仍在孵化，接口可能变动 |

> [!TIP]
> 学习路径：先跑通 MCP Server，再让单个 Agent 调它，最后才拆出 A2A。每一步都能独立验证。

![架构总结与未来演进](//cdn.smallyoung.cn/smallyoung_blog/mcp-a2a-spring/15.png)

## 7. 参考资料

### 规范与论文

| 资料 | 内容 |
|------|------|
| [MCP 2026-07-28 规范](https://modelcontextprotocol.io/specification/2026-07-28) | 无状态协议定义 |
| [A2A 规范](https://a2a-protocol.org/latest/specification/) | Agent Card 与任务模型 |
| [协议综述（arXiv:2505.02279）](https://arxiv.org/abs/2505.02279) | 2025 年的四协议对比，版本细节早于现行规范 |

### 官方文档与源码

- [Spring AI 2.1.1 发布公告](https://spring.io/blog/2026/12/18/spring-ai-2-1-1-and-2-0-4-available-now/)
- [现代 MCP 服务端文档](https://docs.spring.io/spring-ai/reference/mcp/server/modern.html)
- [现代 MCP 客户端文档](https://docs.spring.io/spring-ai/reference/mcp/client/modern.html)
- [spring-ai-a2a 仓库](https://github.com/spring-ai-community/spring-ai-a2a)
