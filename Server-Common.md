
## 通用服务器配置：`server.json`

```json
{
  "timezone": "Asia/Shanghai",
  "resetTime": "04:00"
}
```

| 字段 | 类型与含义 |
| --- | --- |
| `timezone` | 必填字符串，Java ZoneId，例如 `Asia/Shanghai`、`UTC`、`Europe/London` 或 `+08:00`；生成默认值为 `Asia/Shanghai`。 |
| `resetTime` | 可选字符串，`HH:mm`，范围 `00:00`–`23:59`，默认 `00:00`；按上述时区解释。 |

签到、每日任务、商店日额度及轮换共用业务日期。例如 04:00 重置时，03:59 仍属于前一天；跨日后旧任务进度结束并分配新任务。商店周周期同样以此时间作为边界，周起始日另由商店配置指定。