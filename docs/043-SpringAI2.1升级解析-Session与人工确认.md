---
title: Spring AI 2.1 升级解析：Session API 与人工确认
category: 人工智能
tags: [Spring AI, Session API, Human-in-the-Loop, Java, Agent]
description: Spring AI 2.1 弃用 ChatMemory，引入事件日志式 Session API 与工具调用确认机制。本文用 Java 示例讲清迁移步骤、审批暂停与恢复、并发和安全陷阱，帮你制定可落地的升级计划。
author: smallyoung
date: 2026-12-23
dateModified: 2026-12-23
keywords: [Spring AI 2.1, Session API, ChatMemory 迁移, Human-in-the-Loop, 工具调用确认]
cover: //cdn.smallyoung.cn/smallyoung_blog/spring-ai-session/1.png
---

# Spring AI 2.1 升级解析：告别 ChatMemory，拥抱 Session API 与人工确认

> Spring AI 2.1 用 **Session API** 取代 `ChatMemory`，并新增 **工具调用确认（Tool Call Confirmation）** 来实现 Human-in-the-Loop（人工介入，HITL）。`ChatMemory` 目前只是弃用、仍可运行，计划在 3.0.0 移除，所以你有时间分步迁移。本文覆盖原理、迁移、审批接口实现和上线注意事项。
>
> 📌 **核心论文**：[MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)（arXiv:2310.08560）
> 📌 **适合人群**：用过 Spring Boot、正在开发对话应用或 Agent 的 Java 开发者

![Spring AI 2.1 Session API 与人工确认架构封面](//cdn.smallyoung.cn/smallyoung_blog/spring-ai-session/0.png)

<MindMapFloat title="Spring AI 2.1 升级知识图谱">

```mindmap-data
# Spring AI 2.1 升级
## 升级动因
- 滑动窗口会丢弃旧消息
- Agent 需要保留工具轨迹
- 危险操作需要人来拍板
## 会话模型
- 追加式事件日志
- 活动视图决定模型看到什么
- 按轮次压缩
## 审批机制
- 整条回复暂停
- 逐个调用给出决定
- 恢复是一次普通请求
## 迁移路径
- 依赖与 Advisor 替换
- 旧表数据不会自动读取
- 部分存储暂无对应实现
## 生产防线
- 同一会话串行执行
- 审批人鉴权
- 工具幂等
```

</MindMapFloat>

## 关于本文档

本文基于 Spring AI 2.1.1 官方参考文档与源码整理（2026 年 12 月）。示例的包名和关键方法签名已对照 v2.1.1 源码，但**整个示例工程未经编译和运行**，请在本地验证后再使用。

- ✅ 2.1 中与记忆、工具相关的关键变化
- ✅ Session API 的事件日志与压缩机制
- ✅ 从 `ChatMemory` 迁移的对照表
- ✅ 一套带审批接口的退款助手代码
- ✅ 并发、重放、鉴权等上线陷阱

## 1. 客服 Agent 为什么会“失忆”和“手滑”

设想一个售后助手：用户聊了三十多轮后说“按最开始那个订单号退款”。这里有两个风险：订单号可能早被窗口挤掉了；模型也可能在没人复核时直接退款。

对话类应用上线初期往往感觉不到问题：测试时只聊三五轮，一切正常。等真实用户开始长时间对话、让 Agent 连续调用工具时，“记不住”和“乱动手”才会暴露出来。2.1 的两项新能力正是针对这两个阶段性问题。

### 1.1 ChatMemory 像一块小白板

`MessageWindowChatMemory` 按会话 ID 保存一份消息列表，只留最近 N 条。就像一块小白板，写满了就擦掉最早的内容。

```mermaid
flowchart LR
    A["💬 新消息"] --> B["📋 消息列表"]
    B --> C{"超过窗口？"}
    C -->|是| D["🗑️ 丢弃旧消息"]
    C -->|否| E["🤖 发给模型"]
    D --> E
    style D fill:#ffebee
    style E fill:#e8f5e9
```

### 1.2 两类痛点对应两项新能力

| 痛点 | 真实场景 | 2.1 的应对 |
|------|----------|------------|
| 旧消息丢失 | 找不到最初的订单号 | Session 保留完整日志 |
| 模型直接执行敏感操作 | 误退款、误删文件 | 工具调用确认 |
| 等待审批占用线程 | 主管第二天才处理 | 暂停即返回普通响应 |

> [!IMPORTANT]
> 核心矛盾是：“模型这次该看什么”和“系统实际发生过什么”是两件事，不应该共用一份会被裁掉的列表。

### 1.3 2.1 还带来了哪些连带变化

升级不只是换记忆组件。2026 年 11 月发布的 2.1 系列同时调整了基线和消息模型，详见[官方升级说明](https://docs.spring.io/spring-ai/reference/upgrading/spring-ai-2-1.html)。

| 变化 | 你需要做什么 |
|------|--------------|
| 基于 Spring Boot 4.2 | Boot 与 Spring AI 一起升级 |
| 消息改为有序的 `MessagePart` | 检查修改 `getMedia()`、`getToolCalls()` 返回列表的代码 |
| Anthropic 模块使用 Java SDK 3.x | 删除配置和代码中的 `temperature`、`topP`、`topK` 选项，否则值会被丢弃并打警告 |
| Google GenAI（2.1.1）使用 SDK 2.x | 自建 `Client` 时检查 API 版本 |
| 新增 `DecisionModel`、OpenAI Responses API | 按需采用，无需强制迁移 |

## 2. Session API：把记忆变成事件账本

这个思路和 MemGPT 论文相通：上下文窗口是稀缺资源，窗口之外的信息应当另行保存、按需取回。论文是背景参考，并不代表 Spring AI 实现了 MemGPT。

### 2.1 日志和视图分开

Session 好比银行流水：流水只追加，你在 App 里看到的“最近账单”只是一个视图。每条消息是一个 `SessionEvent`，带 ID、时间戳和元数据。

```mermaid
flowchart TB
    subgraph Store["📚 事件日志（完整保留）"]
        E1["第 1 轮"] --> E2["第 2 轮"] --> E3["第 N 轮"]
    end
    subgraph View["👀 活动视图"]
        V["摘要或最近若干轮"]
    end
    Store --> View --> M["🤖 模型"]
    style Store fill:#e3f2fd
    style View fill:#fff3e0
```

分开之后有两个直接好处。第一，排查问题时可以回看完整经过，例如“模型当时为什么发起退款”。第二，调整窗口大小或摘要方式只影响发给模型的内容，不会改写历史，所以可以放心试验不同策略。代价是存储量持续增长，需要自己规划归档和清理周期，涉及个人信息时还要支持按用户删除。会话默认有效期 60 天，可通过 `spring.ai.session.time-to-live` 调整；执行过期清理前，请确认日志留存要求。

### 2.2 两个 Advisor 各管一段

Advisor 相当于 `ChatClient` 调用链上的拦截器。`SessionAdvisors` 会一次装配两个。

| Advisor | 位置 | 职责 |
|---------|------|------|
| `SessionTurnAdvisor` | 工具循环外 | 管理一整轮、触发压缩、补齐悬挂的调用 |
| `SessionMemoryAdvisor` | 工具循环内 | 每次调模型前读视图，并写入消息和工具结果 |

会话 ID 必须在每次请求中显式传入，漏传会抛出 `IllegalStateException`。这是有意为之：如果提供一个默认会话，不同用户的历史就会悄悄混在一起。不存在的会话会在首次使用时自动创建。

> [!NOTE]
> 记忆 Advisor 在循环内，所以暂停前已经执行过的查询类工具，其结果也会记入会话，恢复时模型仍能看到。

### 2.3 压缩不等于删除

当轮次过多时，触发器决定“何时压缩”，策略决定“视图里留什么”。裁剪总是落在轮次边界上，一轮包括用户提问、中间的工具往返和最终回复，因此模型不会看到孤立的工具结果。下面表示超过阈值后保留最近 10 轮。

```java
// 触发器和策略必须成对设置
SessionAdvisors.builder(sessionService)
    .compaction(new TurnCountTrigger(20),
                WindowCompactionStrategy.builder().lastTurns(10).build())
    .build();
```

> [!WARNING]
> 日志保留了旧内容，不代表模型能看到它。窗口策略移出视图的订单号，仍需通过摘要、会话检索工具（`conversation_search`）或业务数据库找回。

## 3. 从 ChatMemory 迁移

迁移的代码改动不大，会话键的取值甚至保持不变，沿用 `ChatMemory.CONVERSATION_ID` 的请求也能传到 Session Advisor。真正需要花时间的是数据和存储选型，建议先盘点现有仓储类型，再决定迁移节奏。

### 3.1 API 对照

| 旧写法 | 新写法 |
|--------|--------|
| `MessageChatMemoryAdvisor` | `SessionAdvisors.builder(sessionService)` |
| `ChatMemory.CONVERSATION_ID` | `SessionAdvisors.session(id)` |
| `chatMemory.get(id)` | `sessionService.getActiveMessages(id)` |
| `chatMemory.clear(id)` | `sessionService.delete(id)` |
| `InMemoryChatMemoryRepository` | `InMemorySessionRepository` |

```java
// 迁移前（已弃用）
ChatClient.builder(chatModel)
    .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
    .build();

// 迁移后
ChatClient.builder(chatModel)
    .defaultAdvisors(SessionAdvisors.builder(sessionService).build())
    .build();
```

详细对照见[官方迁移指南](https://docs.spring.io/spring-ai/reference/upgrading/session-memory.html)。`VectorStoreChatMemoryAdvisor` 没有被弃用。

### 3.2 存储与历史数据

| 原存储 | 2.1.1 中的情况 |
|--------|----------------|
| PostgreSQL、MySQL、MariaDB、SQL Server、H2、HSQLDB（JDBC） | 有 `JdbcSessionRepository` |
| Cassandra、Neo4j、MongoDB、Redis | 暂无官方实现，计划在 3.0.0 前提供 |
| Oracle、SQLite 方言 | 暂无，可自行实现 `JdbcSessionRepositoryDialect` |

> [!CAUTION]
> 两套表并不共享。切换后，`SPRING_AI_CHAT_MEMORY` 里的历史不会被 Session 读到，看起来就像用户突然“失忆”。

### 3.3 回填历史会话

需要延续旧对话时，可以写一次性任务：读旧消息，创建会话，再逐条追加。

```java
// userId 需来自你自己的业务表；sessionId 规则要与线上接口一致
void migrate(String oldId, String userId) {
    String sessionId = userId + ":" + oldId;
    // 已迁移过就跳过，避免重复追加
    if (!sessionService.getActiveMessages(sessionId).isEmpty()) return;
    sessionService.findOrCreate(CreateSessionRequest.builder()
            .id(sessionId)
            // 2.1 中没有 userId()，用户归属记在元数据里
            .metadata(Map.of(SessionAttributes.PRINCIPAL_NAME, userId))
            .build());
    // 需 import org.springframework.ai.chat.messages.SystemMessage;
    // Session 默认禁止存储 SystemMessage，迁移时需过滤
    chatMemory.get(oldId).stream()
            .filter(m -> !(m instanceof SystemMessage))
            .forEach(m -> sessionService.appendMessage(sessionId, m));
}
```

> [!WARNING]
> 社区版 Session 项目里的 `userId` 在进入 Spring AI 后改成了 `PRINCIPAL_NAME` 元数据，照搬旧示例会编译失败。旧窗口已经丢弃的消息无法找回；任务中途失败时，需删除该会话后重跑。

## 4. Human-in-the-Loop：调用工具前先问人

HITL 好比公司报销：员工可以填单，付款要主管签字。以往要实现这件事，通常得关掉框架的自动工具循环，自己判断、暂存、再续上。2.1 把判断点放进了 `ToolCallingManager`，自动循环、自定义循环都能复用。

### 4.1 暂停与恢复的流程

```mermaid
flowchart TB
    A["用户：帮我退款"] --> B["🤖 模型请求 refund"]
    B --> C{"需要确认？"}
    C -->|否| D["执行工具"]
    C -->|是| E["⏸️ 返回暂停回复"]
    E --> F["👤 人工批准或拒绝"]
    F --> G["executeToolCalls 带决定执行"]
    G --> H["结果发回模型"]
    D --> H
    style E fill:#fff3e0
    style H fill:#e8f5e9
```

框架在等待期间不持有线程或额外状态。只要会话被持久化，应用重启后仍可恢复。参见[工具调用确认文档](https://docs.spring.io/spring-ai/reference/tools/confirmation.html)。

### 4.2 三条必须知道的规则

| 规则 | 含义 |
|------|------|
| 整条回复一起暂停 | 同一回复里的查询工具也先不执行 |
| 每个调用都要有决定 | 包括原本无需确认的调用 |
| 恢复时不再询问策略 | 以你提交的决定为准 |

```java
// 一条回复里有两个调用时，两个都要决定
ToolCallDecisions.of(
    ToolCallDecision.allow("call_1"),
    ToolCallDecision.deny("call_2", "主管未批准本次退款"));
```

### 4.3 哪些调用需要确认

| 方式 | 适用场景 |
|------|----------|
| `@Tool(requiresConfirmation = true)` | 自己写的工具 |
| `spring.ai.tools.confirmation.tools` | 无法加注解的工具，如 MCP 工具 |
| `ToolCallConfirmationPolicy` Bean | 按参数判断，如大额转账 |

> [!TIP]
> 先确认“写操作、花钱、对外发送”三类工具。只读查询一般不必打扰用户，否则审批者容易习惯性点同意。

## 5. 实战：带审批的退款助手

### 5.1 依赖与配置

以 OpenAI 和 H2 文件库为例。JDBC Session Starter 已包含 Session Advisor。

```xml
<!-- parent: spring-boot-starter-parent 4.2.1，Java 17+ -->
<!-- parent: spring-boot-starter-parent 4.2.1，Java 17+ -->
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.ai</groupId>
      <artifactId>spring-ai-bom</artifactId>
      <version>2.1.1</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-session-jdbc</artifactId>
  </dependency>
  <dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
  </dependency>
</dependencies>
```

```properties
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.datasource.url=jdbc:h2:file:./data/agent
spring.ai.session.repository.jdbc.initialize-schema=always
# 仅用于本地演示的账号
spring.security.user.name=demo
spring.security.user.password=demo-only
```

### 5.2 工具与客户端

```java
// OrderTools.java
package demo;

import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Component;

@Component
public class OrderTools {

    @Tool(description = "查询订单状态")
    public String orderStatus(String orderId) {
        return "订单 " + orderId + " 已签收";   // 演示数据
    }

    // 标记后，模型请求该工具时会暂停
    @Tool(description = "为订单退款", requiresConfirmation = true)
    public String refund(String orderId) {
        // 真实系统：这里要校验订单归属，并以 orderId 做幂等
        return "订单 " + orderId + " 退款已提交";
    }
}
```

```java
// AgentConfig.java
package demo;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.session.SessionService;
import org.springframework.ai.session.advisor.SessionAdvisors;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class AgentConfig {

    @Bean
    ChatClient chatClient(ChatClient.Builder builder, SessionService sessions, OrderTools tools) {
        return builder
            .defaultAdvisors(SessionAdvisors.builder(sessions).build())
            .defaultTools(tools)
            .build();
    }

    // 仅为方便 curl 演示而关闭 CSRF，生产环境请按认证方式配置
    @Bean
    SecurityFilterChain security(HttpSecurity http) throws Exception {
        return http.csrf(c -> c.disable())
            .authorizeHttpRequests(a -> a.anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults())
            .build();
    }
}
```

工具方法自身仍要做业务校验。审批解决的是“这次能不能做”，不能代替“这个订单是否属于当前用户”“金额是否超过可退上限”这类规则，因为审批者也可能看漏参数。

另需一个常规的 `@SpringBootApplication` 启动类。

### 5.3 对话与审批接口

关键点：暂停回复**从服务端会话读取**，绝不接收客户端传来的工具名和参数。

```java
// ChatController.java
package demo;

import java.security.Principal;
import java.util.List;
import java.util.Map;
import java.util.concurrent.locks.ReentrantLock;
import java.util.function.Supplier;
import java.util.stream.Stream;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.messages.AssistantMessage;
import org.springframework.ai.chat.messages.Message;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.model.Generation;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.model.tool.ToolCallDecision;
import org.springframework.ai.model.tool.ToolCallDecisions;
import org.springframework.ai.model.tool.ToolCallingChatOptions;
import org.springframework.ai.model.tool.ToolCallingManager;
import org.springframework.ai.session.EventFilter;
import org.springframework.ai.session.SessionService;
import org.springframework.ai.session.advisor.SessionAdvisors;
import org.springframework.ai.support.ToolCallbacks;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.server.ResponseStatusException;

@RestController
@RequestMapping("/conversations/{cid}")
public class ChatController {

    record ChatRequest(String message) {}
    // 演示简化为整批审批
    record Approval(String pauseId, List<String> keys, boolean approved) {}

    private final ChatClient chatClient;
    private final SessionService sessions;
    private final ToolCallingManager toolManager;
    private final OrderTools tools;
    // 单实例演示用固定分段锁；多实例请换成数据库锁或分布式锁
    private final ReentrantLock[] locks = Stream.generate(ReentrantLock::new)
        .limit(64).toArray(ReentrantLock[]::new);

    ChatController(ChatClient chatClient, SessionService sessions,
                   ToolCallingManager toolManager, OrderTools tools) {
        this.chatClient = chatClient;
        this.sessions = sessions;
        this.toolManager = toolManager;
        this.tools = tools;
    }

    @PostMapping("/messages")
    Object chat(@PathVariable String cid, @RequestBody ChatRequest req, Principal user) {
        String sid = user.getName() + ":" + cid;   // 会话与登录用户绑定
        return locked(sid, () -> {
            if (pending(sid) != null) {
                throw new ResponseStatusException(HttpStatus.CONFLICT, "请先处理待审批操作");
            }
            ChatResponse response = chatClient.prompt()
                .user(req.message())
                .advisors(SessionAdvisors.session(sid))
                .call()
                .chatResponse();                    // 不要用 content()，看不出是否暂停
            return view(sid, response);
        });
    }

    // 演示中由用户本人确认；主管审批需另做角色与归属校验
    @PostMapping("/approval")
    Object approve(@PathVariable String cid, @RequestBody Approval req, Principal user) {
        String sid = user.getName() + ":" + cid;
        return locked(sid, () -> {
            // 1. 从会话日志取出暂停回复，并校验暂停事件 ID 与调用键
            AssistantMessage paused = pending(sid);
            if (paused == null
                    || !lastEventId(sid).equals(req.pauseId())
                    || !ToolCallDecisions.toolCallKeys(paused).equals(req.keys())) {
                throw new ResponseStatusException(HttpStatus.CONFLICT, "审批单已失效");
            }
            // 2. 为每个调用生成决定
            ToolCallDecision[] decisions = req.keys().stream()
                .map(k -> req.approved()
                    ? ToolCallDecision.allow(k)
                    : ToolCallDecision.deny(k, "用户拒绝执行"))
                .toArray(ToolCallDecision[]::new);
            // 3. 执行（拒绝的调用不会运行）
            var options = ToolCallingChatOptions.builder()
                .toolCallbacks(ToolCallbacks.from(tools))
                .build();
            var result = toolManager.executeToolCalls(
                new Prompt(List.of(), options),
                new ChatResponse(List.of(new Generation(paused))),
                ToolCallDecisions.of(decisions));
            // 4. 只发送最后一条工具结果，历史由 Session 提供
            List<Message> history = result.conversationHistory();
            ChatResponse response = chatClient.prompt()
                .messages(history.get(history.size() - 1))
                .advisors(SessionAdvisors.session(sid))
                .call()
                .chatResponse();
            return view(sid, response);             // 可能再次暂停
        });
    }

    // 会话最后一条是带工具调用的回复，即视为待审批
    private AssistantMessage pending(String sid) {
        List<Message> messages = sessions.getActiveMessages(sid);
        if (messages.isEmpty()) return null;
        return messages.get(messages.size() - 1) instanceof AssistantMessage m && m.hasToolCalls()
            ? m : null;
    }

    private String lastEventId(String sid) {
        var events = sessions.getEvents(sid, EventFilter.active());
        return events.get(events.size() - 1).getId();
    }

    private Object view(String sid, ChatResponse response) {
        if (response == null || response.getResult() == null) {
            throw new ResponseStatusException(HttpStatus.BAD_GATEWAY, "模型未返回有效响应");
        }
        AssistantMessage msg = response.getResult().getOutput();
        if (ToolCallDecisions.awaitingDecision(response).isEmpty()) {
            return Map.of("status", "DONE", "answer", String.valueOf(msg.getText()));
        }
        return Map.of("status", "PENDING",
            "pauseId", lastEventId(sid),
            "keys", ToolCallDecisions.toolCallKeys(msg),
            "calls", msg.getToolCalls());           // 展示工具名和参数给审批人
    }

    private <T> T locked(String key, Supplier<T> action) {
        ReentrantLock lock = locks[Math.floorMod(key.hashCode(), locks.length)];
        lock.lock();
        try {
            return action.get();
        } finally {
            lock.unlock();
        }
    }
}
```

这段代码做了三个取舍。其一，待审批状态不另建表，直接从会话末尾推断，少一份需要同步的数据；如果需要审批列表、超时提醒或多级审批，就应该单独建审批单表。其二，有待审批操作时拒绝新消息，交互简单但略显生硬；也可以先用拒绝决定结束旧调用，再接收新问题。其三，锁在整个模型调用期间持有，且 64 个分段中哈希到同一段的不同会话也会互相等待，只适合演示；高并发服务应改用按会话的带超时分布式锁或任务队列。

### 5.4 用 curl 验证

| 步骤 | 期望现象 |
|------|----------|
| 发起退款 | 返回 `PENDING`、`pauseId` 和 `keys` |
| 审批前继续聊天 | 返回 409 |
| 提交批准 | 执行工具并返回 `DONE` |
| 重复提交批准 | 返回 409 |

```bash
# 发起退款
curl -u demo:demo-only -H 'Content-Type: application/json' \
  -d '{"message":"请给订单 A1001 退款"}' http://localhost:8080/conversations/c1/messages

# 把上一步返回的 pauseId 和 keys 填进来
curl -u demo:demo-only -H 'Content-Type: application/json' \
  -d '{"pauseId":"替换为返回值","keys":["替换为返回值"],"approved":true}' http://localhost:8080/conversations/c1/approval
```

## 6. 上线前的防线

### 6.1 并发与废弃的审批

同一会话的两个并发请求可能让框架把正在执行的调用误判为已废弃。官方要求应用自己串行化。

| 情况 | 框架行为 | 建议 |
|------|----------|------|
| 暂停后直接发新消息 | 自动补一条“没有记录结果” | 先显式拒绝，或像示例一样返回 409 |
| 之后又批准旧审批 | 结果已被补齐，不应再恢复 | 校验审批单是否仍有效 |
| 只提交部分决定 | 抛出 `IllegalArgumentException` | 一次提交整条回复的决定 |

> [!TIP]
> 给审批单设置过期时间。过期后用拒绝决定结束它，让模型知道发生了什么。

### 6.2 安全与幂等

框架不负责认证审批人，也不防重放。

| 风险 | 错误做法 ❌ | 正确做法 ✅ |
|------|-----------|-----------|
| 参数被篡改 | 客户端回传暂停回复 | 从服务端会话读取 |
| 越权审批 | 知道会话 ID 就能批 | 校验身份、角色与订单归属 |
| 重复退款 | 依赖内存锁 | 业务幂等键加唯一约束 |
| 提示注入 | 把拒绝理由当可信文本 | 视为普通模型输入 |

> [!CAUTION]
> 如果工具已经执行、结果还没写入会话时进程崩溃，这次调用看起来仍是“待审批”。没有幂等保护就可能退两次款。

### 6.3 流式响应与测试

流式场景要检查**最后一个分片**是否带待审批标记；`stream().content()` 只会正常结束。

```java
// 从完整分片列表的末尾判断是否暂停
List<ChatResponse> chunks = chatClient.prompt()
    .user("请给订单 A1001 退款")
    .advisors(SessionAdvisors.session(sid))
    .stream().chatResponse().collectList().block();
List<String> awaiting = (chunks == null || chunks.isEmpty())
    ? List.of()
    : ToolCallDecisions.awaitingDecision(chunks.get(chunks.size() - 1));
```

> [!WARNING]
> 批处理任务里没有人可审批时，不要随手设置 `spring.ai.tools.confirmation.enabled=false`，它会让带注解的敏感工具直接执行。

## 7. 总结与升级路线

### 7.1 该不该现在迁移

| 你的情况 | 可考虑的路线 | 代价 |
|----------|--------------|------|
| 新项目 | 直接使用 Session | 需熟悉新模型 |
| 老项目，用 JDBC | 规划数据回填后迁移 | 双表过渡 |
| 依赖 Redis 等记忆库 | 暂留旧 API 或自研仓储 | 前者有技术债，后者要维护 |
| 只需要审批功能 | 旧仓储支持工具消息时可先启用；JDBC 记忆须同时迁移 Session | 仍需在 3.0.0 前迁移记忆 |

保留旧 API 时注意：`MessageChatMemoryAdvisor` 默认在工具循环外，暂停前几轮的工具调用和结果不会存入记忆。可用 `.order(ToolCallingAdvisor.DEFAULT_ORDER + 100)` 放到循环内，并确认仓储支持工具消息。

### 7.2 分步清单

```mermaid
flowchart LR
    A["⬆️ 升级 Boot 4.2 与 Spring AI 2.1"] --> B["🧪 回归测试"]
    B --> C["📚 迁移 Session"]
    C --> D["🔐 敏感工具加审批"]
    D --> E["📈 灰度上线"]
    style A fill:#e3f2fd
    style E fill:#e8f5e9
```

> [!IMPORTANT]
> 记住三句话：日志保存事实，视图控制上下文，审批保护动作。

## 8. 参考资料

### 8.1 官方文档

| 文档 | 用途 |
|------|------|
| [升级到 2.1](https://docs.spring.io/spring-ai/reference/upgrading/spring-ai-2-1.html) | 全部变更 |
| [Session API](https://docs.spring.io/spring-ai/reference/memory/session/index.html) | 概念与快速开始 |
| [ChatClient 集成](https://docs.spring.io/spring-ai/reference/memory/session/chat-client.html) | Advisor 行为 |
| [记忆迁移指南](https://docs.spring.io/spring-ai/reference/upgrading/session-memory.html) | 新旧对照 |
| [工具调用确认](https://docs.spring.io/spring-ai/reference/tools/confirmation.html) | HITL 与安全事项 |

### 8.2 论文

| 论文 | 年份 | 与本文的关系 |
|------|------|--------------|
| [MemGPT](https://arxiv.org/abs/2310.08560) | 2023 | 分层记忆与上下文管理的背景 |
