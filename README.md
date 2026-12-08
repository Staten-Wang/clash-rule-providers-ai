# clash-rules-ai

用于在 Clash / 其他分流工具中对 AI 相关服务进行分类的规则集集合，便于根据服务类型选择 DIRECT（直连）或 proxy（代理）策略，从而提高访问稳定性与速度。

## 规则集说明

- OpenAI  
 收录 OpenAI 相关服务的域名与 IP 规则。推荐根据你的网络环境和访问需求，映射到 `DIRECT` 或代理策略。

- Gemini  
 收录 Gemini 相关服务的域名与 IP 规则。推荐根据你的网络环境和访问需求，映射到 `DIRECT` 或代理策略。

- Claude  
 收录 Claude 相关服务的域名与 IP 规则。推荐根据你的网络环境和访问需求，映射到 `DIRECT` 或代理策略。

- Antigravity  
 收录 Google Antigravity 及相关 Code Assist / Vertex AI 服务的域名规则。推荐根据你的网络环境和访问需求，映射到 `DIRECT` 或代理策略。

- AggregateAI  
 汇总 OpenAI、Gemini、Claude、Antigravity 的全部规则，适合作为统一入口直接引用。

## 使用建议

- 将不同规则集映射到不同的策略（例如：`DIRECT`、`Proxy`、或你的自定义代理组），根据网络和权限需求灵活调整。
- 若你只想管理一份总规则，优先使用 `AggregateAI`；若你希望按服务拆分控制，使用 `OpenAI`、`Gemini`、`Claude`、`Antigravity` 分开配置。
- 若遇到某个服务访问速度慢或不稳定，可临时切换到另一策略并观察效果，再决定是否调整对应规则集的引用方式。

## 示例（Clash 配置片段）

下面是一个示例，演示如何在 Clash 的 rule 中引用这些规则集（请根据实际规则名与策略名修改）：

```yaml
rules:
 # OpenAI 中的域名走直连
 - RULE-SET,OpenAI,DIRECT

 # Gemini 中的域名走代理
 - RULE-SET,Gemini,Proxy

 # Claude 根据你的网络环境选择策略
 - RULE-SET,Claude,DIRECT

 # Antigravity 中的域名走代理
 - RULE-SET,Antigravity,Proxy

 # AggregateAI 统一作为总入口
 - RULE-SET,AggregateAI,DIRECT

 # 其他默认规则
 - GEOIP,cn,DIRECT
 - MATCH,Proxy
```
