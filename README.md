# 上下文对齐设计探针系统

用于 HCI 形成性研究的中文交互原型。系统模拟使用 AI 策划公司年终晚会的连续任务，并记录用户如何确认、修正、保留、排除与分类上下文。

## 启动

```bash
npm install
npm run dev
```

打开 `http://localhost:3000`。

## 已实现的研究流程

- 任务框定与初始 Context Cards
- 预设的正式方案与轻松互动方案
- Used-context Indicator
- Rejected Context Probe 与新主线确认
- Fragment-to-Framing 片段标注与重组
- Edit-as-Context 确认
- Save / Forget 回顾与分类
- Probe Rating 评价页
- localStorage 持久化与 JSON 导出

所有数据只保存在当前浏览器，且没有接入真实 LLM 或后端服务。
