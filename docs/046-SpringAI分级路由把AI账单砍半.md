---
title: 多模型混战时代的成本解法：用 Spring AI 分级路由（Tiered Routing）把企业 AI 账单砍半
category: 人工智能
tags: [Spring AI, 模型路由, AI Agent, 成本优化]
description: 多 Agent 循环烧 Token 太贵？本文用 Spring AI 2.1 实现分级路由（Tiered Routing）：决策模型分流、失败升级、预算熔断，附可复算的成本模型，讲清什么时候能省一半、什么时候反而更贵。
author: smallyoung
date: 2026-12-31
dateModified: 2026-12-31
keywords: [Spring AI, 分级路由, Tiered Routing, LLM 成本优化, 多 Agent, DecisionModel]
cover: //cdn.smallyoung.cn/smallyoung_blog/spring-ai-tiered-routing/1.png
---

> 让便宜模型干杂活、旗舰模型只啃硬骨头，在“原本全量调用旗舰模型”的场景下，账单有机会下降一半以上。但它不是必然结果：难题占比高、或旗舰模型缓存命中率高时，分级路由可能一分不省。本文给出 Spring AI 实现和一套能套用自己数据的算账方法。
>
> 📌 **核心论文**：[FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance](https://arxiv.org/abs/2305.05176)（arXiv:2305.05176）
>
> 📌 **适合人群**：正在做 Agent 或 LLM 应用的 Java 后端开发者

![Spring AI 分级路由把任务分发给三档模型的示意图](//cdn.smallyoung.cn/smallyoung_blog/spring-ai-tiered-routing/0.png)

<MindMapFloat title="分级路由知识图谱">

```mindmap-data
# Tiered Routing
## 省钱动机
- Agent 循环放大调用次数
- 档位间单价差距大
## 分流判断
- 确定性规则优先
- 决策模型给出概率
- 拿不准走中档
## 兜底机制
- 校验失败逐级升级
- 预算熔断
- 决策失败降级到中档
## 成本核算
- 难题占比
- 缓存命中率
- 升级重试开销
## 上线风险
- 有副作用的工具不可盲目重试
- 阈值需要用自己的数据校准
```

</MindMapFloat>

## 关于本文档

本文面向“模型够用但账单太贵”的团队，从算账开始，到代码落地，再到上线检查。

- ✅ 多 Agent 为什么特别费钱
- ✅ 三档模型怎么分
- ✅ Spring AI 2.1 路由、升级与预算代码
- ✅ 可复算的成本试算（含反例）
- ✅ 上线前的常见坑

> [!NOTE]
> 版本与价格信息截至 2026-12-30。价格取自第三方汇总页面，下单前请以各厂商官方价目表为准。纯 Java 的路由策略和成本试算已在 JDK 21 上运行通过。

## 1. 账单为什么在多 Agent 时代失控

### 1.1 一次提问，几十次调用

单轮问答是一问一答。Agent 则是“规划 → 调工具 → 看结果 → 再规划”的循环，多个子 Agent 并行时调用次数继续相乘，而且每一轮往往带着越滚越长的上下文。好比开会：每多一轮发言，所有人都要把会议纪要从头读一遍。

| 费钱环节 | 表现 | 常见浪费 |
|---|---|---|
| 规划 | 拆解任务 | 简单任务也做长推理 |
| 工具循环 | 反复读结果 | 旗舰模型在做字段提取 |
| 子 Agent | 并行检索、总结 | 每个都用最贵的模型 |
| 重试 | 格式错误后重来 | 没有次数和金额上限 |

### 1.2 2026 年 12 月的价差

单位：美元 / 百万 Token。

| 模型 | 输入 | 输出 | 备注 |
|---|---|---|---|
| GPT-6.3 Astra | 8 | 40 | 输入超过 272K 时为 16 / 60 |
| Claude Opus 5.6 | 4 | 20 | 12 月 21 日发布 |
| Claude Sonnet 5.6 | 2 | 10 | 同上 |
| GPT-6.2 Sol | 2 | 10 | 本文中档示例 |
| Gemini Helium | 1.5 | 7.5 | 面向并行子 Agent |
| DeepSeek-V4.1-Flash（官方） | 0.15 / 0.30 | 0.60 / 1.20 | 闲时 / 高峰 |
| Claude Haiku 5.5 | 0.10 | 0.50 | 提示超过 100K 时为 0.50 / 2.50 |

> [!IMPORTANT]
> “新”或“专为子 Agent 设计”不等于最便宜。按上表，Gemini Helium 的单价是 DeepSeek 高峰价的 5 倍以上。分档要看单价，更要看它在你的任务上的通过率。

![2026年12月模型价差矩阵：50倍的成本悬殊](//cdn.smallyoung.cn/smallyoung_blog/spring-ai-tiered-routing/4.png)

## 2. 三档模型与路由决策

### 2.1 按任务难度分档

类比医院分诊：护士先判断，小病看全科，疑难杂症才挂专家号。

| 档位 | 典型任务 | 示例模型 | 可替换为 |
|---|---|---|---|
| L1 机械型 | 分类、抽取、格式转换 | deepseek-flash | Haiku 5.5 |
| L2 常规型 | 总结、常规代码、多数工具调用 | gpt-6.2-sol | Sonnet 5.6、Helium |
| L3 攻坚型 | 架构设计、复杂排障、长链推理 | gpt-6.3-astra | Opus 5.6 |

![架构蓝图：分诊式的三档模型体系](//cdn.smallyoung.cn/smallyoung_blog/spring-ai-tiered-routing/5.png)

### 2.2 规则、决策模型、级联三层配合

```mermaid
flowchart TB
    A["📥 任务"] --> B{"规则能直接判定?"}
    B -->|能| D["🎯 选定档位"]
    B -->|不能| C["🧭 决策模型打分"] --> D
    D --> E["🤖 调用模型"]
    E --> F{"校验通过?"}
    F -->|是| G["✅ 返回"]
    F -->|否且有预算| H["⬆️ 升一档"] --> E
    F -->|已到 L3 或超预算| I["🙋 转人工"]
    style A fill:#e3f2fd
    style G fill:#e8f5e9
    style I fill:#ffebee
```

- **规则**：任务类型在代码里已知时（如“发票字段抽取”），直接指定档位，零额外开销。
- **决策模型**：Spring AI 2.1 新增的 `DecisionModel` 不生成文本，而是对是非题、选择题、评分题给出[带概率的类型化答案](https://spring.io/blog/2026/11/26/spring-ai-decision-models-guardrails-judges)。
- **级联**：先用便宜的，校验不过再升级。级联思路来自 [FrugalGPT](https://arxiv.org/abs/2305.05176)（原文用训练出的打分器决定是否升级，本文用规则校验代替）。

| 路由方式 | 额外成本 | 优点 | 缺点 |
|---|---|---|---|
| 硬规则 | 无 | 可预测、易审计 | 覆盖不了开放输入 |
| 决策模型 | 每次一个小请求 | 适应自然语言 | 会判错，阈值要校准 |
| 级联升级 | 失败时付两次 | 以结果说话 | 需要可靠的校验器，增加延迟 |
| 训练专用路由器 | 训练与维护 | 可按偏好数据优化 | 门槛高，参见 [RouteLLM](https://arxiv.org/abs/2406.18665) |

![路由策略评估：从硬编码到FrugalGPT](//cdn.smallyoung.cn/smallyoung_blog/spring-ai-tiered-routing/7.png)

## 3. 用 Spring AI 2.1 落地

### 3.1 依赖与配置

```xml
<!-- 父工程：spring-boot-starter-parent 4.2.1；java.version 21 -->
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
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
  </dependency>
</dependencies>
```

```properties
# 聊天客户端由我们手动创建，关闭自动配置避免冲突
spring.ai.model.chat=none
spring.ai.chat.client.enabled=false
# 决策模型
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.decision.model=gpt-6-luna
# DeepSeek 密钥
app.deepseek.api-key=${DEEPSEEK_API_KEY}
```

### 3.2 路由策略（纯 Java，可单测）

```java
/** 纯 Java 路由策略：不依赖 Spring，方便单元测试 */
public final class TierPolicy {
    public enum Tier {
        L1, L2, L3;
        /** 升级一档，L3 封顶 */
        public Tier up() { return this == L1 ? L2 : L3; }
    }

    private TierPolicy() {}

    /** pMechanical：任务是机械性操作的概率；pHard：需要深度推理的概率 */
    public static Tier choose(double pMechanical, double pHard) {
        if (pHard >= 0.5) return Tier.L3;        // 先判难题，宁可多花钱
        if (pMechanical >= 0.8) return Tier.L1;  // 很有把握才下放到便宜模型
        return Tier.L2;                          // 拿不准走中档
    }
}
```

### 3.3 三档客户端

DeepSeek 提供 OpenAI 兼容接口，因此三档都能用 `OpenAiChatModel`，写法参考[多模型官方文档](https://docs.spring.io/spring-ai/reference/chatclient/multiple-models.html)。

```java
// TierClients.java
import java.util.Map;
import org.springframework.ai.chat.client.ChatClient;

public record TierClients(Map<TierPolicy.Tier, ChatClient> byTier) {}
```

```java
// TierConfig.java
import java.util.Map;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.openai.OpenAiChatModel;
import org.springframework.ai.openai.OpenAiChatOptions;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class TierConfig {

    @Bean
    TierClients tierClients(@Value("${spring.ai.openai.api-key}") String openAiKey,
                            @Value("${app.deepseek.api-key}") String deepSeekKey) {
        String openAi = "https://api.openai.com/v1";
        var deepSeek = OpenAiChatOptions.builder()
            .baseUrl("https://api.deepseek.com/v1").apiKey(deepSeekKey).model("deepseek-flash")
            .maxTokens(2000)
            // DeepSeek 默认开启思考模式，机械任务应关闭
            .extraBody(Map.of("thinking", Map.of("type", "disabled")))
            .build();
        return new TierClients(Map.of(
            TierPolicy.Tier.L1, client(deepSeek),
            TierPolicy.Tier.L2, client(openAiOptions(openAi, openAiKey, "gpt-6.2-sol")),
            TierPolicy.Tier.L3, client(openAiOptions(openAi, openAiKey, "gpt-6.3-astra"))));
    }

    private OpenAiChatOptions openAiOptions(String baseUrl, String apiKey, String model) {
        return OpenAiChatOptions.builder()
            .baseUrl(baseUrl).apiKey(apiKey).model(model)
            .maxCompletionTokens(4000)   // 含推理 Token
            .build();
    }

    private ChatClient client(OpenAiChatOptions options) {
        var chatModel = OpenAiChatModel.builder().options(options).build();
        return ChatClient.builder(chatModel).build();
    }
}
```

> [!NOTE]
> 手动 `ChatClient.builder(model)` 会绕过自动配置的可观测性。生产环境请按上述官方文档用 `ChatClientBuilderConfigurer` 接回。

### 3.4 分流、升级与预算熔断

```java
// TieredRouter.java
import java.util.Map;
import java.util.function.Predicate;
import org.springframework.ai.decision.DecisionModel;
import org.springframework.ai.decision.DecisionPrompt;
import org.springframework.ai.decision.question.YesNoQuestion;
import org.springframework.stereotype.Service;

@Service
public class TieredRouter {

    /** 美元 / 百万 Token：{输入, 输出}。忽略缓存折扣和缓存写入附加费，仅作熔断估算 */
    private static final Map<TierPolicy.Tier, double[]> PRICE = Map.of(
        TierPolicy.Tier.L1, new double[] {0.30, 1.20},
        TierPolicy.Tier.L2, new double[] {2.00, 10.00},
        TierPolicy.Tier.L3, new double[] {8.00, 40.00});

    public record Result(String text, TierPolicy.Tier tier, double costUsd, boolean passed) {}

    private static final System.Logger LOG = System.getLogger(TieredRouter.class.getName());

    private final DecisionModel decisionModel;
    private final TierClients clients;

    public TieredRouter(DecisionModel decisionModel, TierClients clients) {
        this.decisionModel = decisionModel;
        this.clients = clients;
    }

    public Result run(String task, Predicate<String> validator, double budgetUsd) {
        TierPolicy.Tier tier = route(task);
        double spent = 0;
        while (true) {
            String text = null;
            boolean passed = false;
            int in = 0, out = 0;
            try {
                var response = clients.byTier().get(tier).prompt().user(task).call().chatResponse();
                var usage = response.getMetadata().getUsage();
                in = usage.getPromptTokens();
                out = usage.getCompletionTokens();
                spent += cost(tier, in, out);   // 先记账，后续步骤出错也不漏记
                text = response.getResult().getOutput().getText();
                passed = text != null && validator.test(text);
            } catch (RuntimeException e) {
                // 超时、限流、校验器抛异常：按未通过处理，走升级
                LOG.log(System.Logger.Level.WARNING, "tier " + tier + " failed", e);
            }

            // 预估下一档费用（沿用本次 Token 数），放不下就不升级
            boolean stop = passed || tier == TierPolicy.Tier.L3
                    || spent + cost(tier.up(), in, out) >= budgetUsd;
            if (stop) {
                return new Result(text, tier, spent, passed);
            }
            tier = tier.up();
        }
    }

    private static double cost(TierPolicy.Tier tier, int in, int out) {
        double[] p = PRICE.get(tier);
        // OpenAI 输入超过 272K 时整个请求按长上下文计价
        boolean longContext = tier != TierPolicy.Tier.L1 && in > 272_000;
        return (in * p[0] * (longContext ? 2 : 1) + out * p[1] * (longContext ? 1.5 : 1)) / 1_000_000;
    }

    private TierPolicy.Tier route(String task) {
        try {
            var answer = decisionModel.call(DecisionPrompt.builder()
                .text(task)
                .question("mechanical", YesNoQuestion.of(
                    "Is this a mechanical task such as extraction, classification or reformatting?"))
                .question("hard", YesNoQuestion.of(
                    "Does this task require multi-step reasoning or system design?"))
                .build());
            return TierPolicy.choose(
                answer.getYesNo("mechanical").getProbability(),
                answer.getYesNo("hard").getProbability());
        } catch (RuntimeException e) {
            return TierPolicy.Tier.L2; // 决策服务异常或拒答时走中档
        }
    }
}
```

调用示例：要求返回 JSON 对象时，校验器可以先做最基本的检查。

```java
var result = router.run(
    "从这段文字提取订单号，只返回 JSON：订单 A1023 已发货",
    out -> out.strip().matches("\\{\\s*\"[^\"]+\"\\s*:\\s*\"A1023\"\\s*}"),
    0.05);
```

> [!WARNING]
> 预算只控制是否继续升级，首次调用不受限制，单次请求仍可能超额。超时等失败请求的费用也记不到。请在整个 Agent 工作流层面累计花费。

> [!CAUTION]
> 以上客户端走 Chat Completions，只适用于**不带工具**的请求。OpenAI 文档说明 GPT-6 Astra 在该接口不支持函数调用；Agent 需要调工具时，L2、L3 应改用 Responses API。

![核心逻辑解析：分流、升级与预算熔断](//cdn.smallyoung.cn/smallyoung_blog/spring-ai-tiered-routing/9.png)

## 4. 到底能不能省一半

### 4.1 试算假设

每月 100 万次调用，每次输入 6000、输出 800 Token。L1 取 DeepSeek 高峰价；L2 缓存价取 0.10（输入价的 5%）；决策调用按每次 6000 输入 Token（路由器收到完整任务文本）计算，Decisions API 的 gpt-6-luna 只收输入费 0.10，不收输出费。试算未计缓存写入附加费。

| 流量结构 | L1 / L2 / L3 首选占比 | L1→L2 升级率 | L2→L3 升级率 |
|---|---|---|---|
| 常规型 | 50% / 35% / 15% | 10% | 5% |
| 攻坚型 | 20% / 40% / 40% | 20% | 10% |

### 4.2 结果：有省 70% 的，也有亏的

| 场景 | 原方案月费 | 分级后月费 | 节省 |
|---|---|---|---|
| A 常规型，原全用 Astra | $80,000 | $23,580 | **70.5%** |
| B 攻坚型，原全用 Astra | $80,000 | $45,472 | 43.2% |
| C 常规型，原 Astra 缓存命中 80% | $43,520 | $23,580 | 45.8% |
| D 攻坚型，原 Astra 缓存命中 80% | $43,520 | $45,472 | **-4.5%** |
| E 常规型，原全用 Sol | $20,000 | $23,580 | **-17.9%** |

C、D 两行刻意假设分级后完全没有缓存，是偏保守的算法。实际缓存效果取决于各档的提示前缀复用情况。

> [!IMPORTANT]
> 能否砍半主要看三件事：原来用多贵的模型、难题占多大比例、缓存命中多少。先用一周真实日志统计这三个数，再决定做不做。

![灵魂拷问：分级路由真的能省一半钱吗？](//cdn.smallyoung.cn/smallyoung_blog/spring-ai-tiered-routing/10.png)

### 4.3 可运行的试算代码

保存为 `CostSim.java`，执行 `java CostSim.java`。

```java
/** 成本试算：单价单位为 美元 / 百万 Token，请按自己的账单替换 */
public class CostSim {
    record Price(double in, double cached, double out) {
        double call(int inTok, int outTok, double hit) {
            return (inTok * (1 - hit) * in + inTok * hit * cached + outTok * out) / 1_000_000d;
        }
    }
    static final Price L1 = new Price(0.30, 0.006, 1.20);  // deepseek-flash 高峰价
    static final Price L2 = new Price(2.00, 0.10, 10.00);  // gpt-6.2-sol
    static final Price L3 = new Price(8.00, 0.40, 40.00);  // gpt-6.3-astra
    static final Price ROUTER = new Price(0.10, 0.01, 0.50);
    static final int IN = 6000, OUT = 800, CALLS = 1_000_000;

    /** s1/s2/s3 为首选档位占比；e1、e2 为失败后升级的比例 */
    static double tiered(double s1, double s2, double s3, double e1, double e2) {
        double a = L1.call(IN, OUT, 0), b = L2.call(IN, OUT, 0), c = L3.call(IN, OUT, 0);
        double router = ROUTER.call(IN, 0, 0);
        return router + s1 * (a + e1 * (b + e2 * c)) + s2 * (b + e2 * c) + s3 * c;
    }

    static void row(String name, double base, double mine) {
        System.out.printf("%-22s base=$%,.0f tiered=$%,.0f saving=%.1f%%%n",
                name, base * CALLS, mine * CALLS, (1 - mine / base) * 100);
    }

    public static void main(String[] args) {
        double astra = L3.call(IN, OUT, 0);
        double astraCached = L3.call(IN, OUT, 0.8);
        double sol = L2.call(IN, OUT, 0);
        double normal = tiered(.50, .35, .15, .10, .05);
        double heavy = tiered(.20, .40, .40, .20, .10);
        row("A normal/astra", astra, normal);
        row("B heavy/astra", astra, heavy);
        row("C normal/astraCache80", astraCached, normal);
        row("D heavy/astraCache80", astraCached, heavy);
        row("E normal/allSol", sol, normal);
    }
}
```

## 5. 上线前要避开的坑

### 5.1 质量与安全

> [!CAUTION]
> 不要对带副作用的 Agent 步骤（下单、发邮件、改库）直接套用“失败就升级重跑”，否则动作可能执行两次。先做幂等，或只对只读步骤启用级联。

| 问题 | 原因 | 处理办法 |
|---|---|---|
| 便宜模型“自信地答错” | 只校验格式 | 增加业务规则校验，抽样复核 |
| 阈值不准 | 照抄示例值 0.5 / 0.8 | 用自己的标注数据校准 |
| 缓存命中下降 | 会话中途频繁换模型 | 按会话或子任务固定档位 |
| 数据合规风险 | 请求发往多家厂商 | 敏感数据限定可用供应商 |

### 5.2 灰度与监控

1. 影子模式：只记录路由结果，仍走原模型。
2. 离线回放：比较各档在真实任务上的通过率。
3. 小流量切换：从只读、低风险任务开始。
4. 持续监控下表指标。

| 指标 | 说明 |
|---|---|
| 每个成功任务的成本 | 比单次调用价格更能反映真实开销 |
| 各档占比与升级率 | 升级率持续偏高说明分档过低 |
| P95 延迟 | 级联会串行叠加耗时 |
| 人工接管率 | 质量下滑的早期信号 |

> [!TIP]
> 不想引入多家厂商？先在同一厂商内分档，例如 Haiku 5.5 / Sonnet 5.6 / Opus 5.6，运维和合规成本更低（需换用 Anthropic starter）。

![灰度上线策略：如何平稳落地分级路由?](//cdn.smallyoung.cn/smallyoung_blog/spring-ai-tiered-routing/12.png)

## 6. 总结

### 6.1 核心概念回顾

| 概念 | 一句话解释 |
|---|---|
| 分级路由 | 按难度把任务分给不同价位的模型 |
| 决策模型 | 输出类型化答案和概率的分类器 |
| 级联升级 | 便宜模型没过校验再换贵的 |
| 预算熔断 | 花费到上限就停止升级 |

### 6.2 下一步怎么做

1. 导出一周日志，算出难题占比和缓存命中率。
2. 把数字代入 `CostSim`。
3. 结果值得再上路由，从硬规则开始，最后才考虑训练专用路由器。

![总结与下一步行动：构建智能成本中枢](//cdn.smallyoung.cn/smallyoung_blog/spring-ai-tiered-routing/13.png)

## 7. 参考资料

### 7.1 论文

| 论文 | 作者 | 主要贡献 |
|---|---|---|
| [FrugalGPT](https://arxiv.org/abs/2305.05176) | Chen, Zaharia, Zou | 用级联降低推理成本，实验中节省 50%～98%（特定数据集） |
| [RouteLLM](https://arxiv.org/abs/2406.18665) | Ong 等 | 用偏好数据训练路由器，基准测试上成本降低 2 倍以上 |

### 7.2 文档与价格来源

- [Spring AI 2.1.1 发布公告](https://spring.io/blog/2026/12/18/spring-ai-2-1-1-and-2-0-4-available-now/)
- [Spring AI：OpenAI 决策模型文档](https://docs.spring.io/spring-ai/reference/api/decision/openai-decision.html)
- [GPT-6.3 Astra 价格](https://www.requesty.ai/blog/gpt-6-3-astra-pricing-api)
- [OpenAI 价格汇总](https://reflektlab.ai/blog/openai-api-pricing/)
- [Claude 价格汇总](https://www.moring.ai/blogs/claude-api-pricing-for-teams/)
- [Gemini Helium 价格](https://munderdiffl.in/blog/gemini-helium/)
- [DeepSeek 价格汇总](https://aiagentswatch.com/posts/deepseek-v4-1-flash-pricing/)
