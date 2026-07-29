# AI 味句式病灶与改法

## 1. 空开场

**病**  
> In today's rapidly evolving landscape, it is crucial to...  
> 随着人工智能技术的不断发展，我们需要...

**治**  
直接第一句写对象 + 动作 + 结果。

---

## 2. 模糊助攻

**病**  
> This may potentially help improve performance.  
> 这有助于在一定程度上提升相关能力。

**治**  
> This cache cuts median read latency from 40ms to 12ms.  
> 缓存把读延迟中位数从 40ms 降到 12ms。

---

## 3. 名词化官僚腔

**病**  
> We performed an analysis of the system and made a decision to...  
> 我们对系统进行了分析并做出了进行重构的决策。

**治**  
> We analyzed the system and decided to split the billing service.  
> 我们分析了系统，决定拆出计费服务。

---

## 4. 营销滑梯

**病**  
> A seamless, robust, next-gen solution that unlocks value.  
> 无缝、强大、新一代的一站式解决方案，全面赋能业务。

**治**  
> Replaces three manual CSV exports with one API.  
> 用一个 API 替代三次手工导出 CSV。

---

## 5. 同义轮换（假丰富）

**病**  
> The module… The component… The solution… The offering…

**治**  
全程 `module`（或你选定的一个词）。

---

## 6. 元话语 / 自我旁白

**病**  
> I'll start by explaining… Hopefully this helps!  
> 下面我将为您详细介绍… 希望对你有帮助！

**治**  
删。直接给步骤或答案。

---

## 7. 伪结构对称

**病**  
> Not only X, but also Y, and more importantly Z — all while remaining W.

**治**  
三条列表，各写事实。

---

## 8. 错误信息文学化

**病**  
> Oops! Something went wrong while we were trying to seamlessly process your request.

**治**  
> Payment failed: card declined (code 402). Try another card or contact the issuer.

---

## 9. PR 描述广告腔

**病**  
> This PR dramatically improves the developer experience by leveraging...

**治**  
> What: add retry (3x) on 503 from catalog API  
> Why: night builds fail ~8% on blips  
> Test: `make test-integration` green

---

## 10. 中文翻译腔

**病**  
> 该功能可以被用户所进行使用。  
> 基于配置的基础之上进行初始化的工作。

**治**  
> 用户可用这个功能。  
> 先读配置，再初始化。

---

## 严重度建议

| 级 | 类型 | 处理 |
|---|---|---|
| 严重 | 无事实的营销句、错误的同义轮换导致歧义 | 必须改 |
| 中 | 套话开场、名词化、AI 高频词 | 应改 |
| 低 | 略长的从句、一次 em-dash | 可改 |
