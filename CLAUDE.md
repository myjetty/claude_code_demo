# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个单页面前端应用，用于上传书籍文件（PDF/MD）到后端知识库系统进行处理。页面通过拖拽或点击上传文件，并实时显示处理进度和日志。

## 后端 API 约定

前端连接 `http://127.0.0.1:8000`，需要以下接口：

```
POST /upload
  - 接收 multipart/form-data，字段名为 "file"
  - 返回 { "task_id": string }

GET /status/{task_id}
  - 返回 {
      "status": "processing" | "completed" | "failed",
      "done_list": string[],      // 已完成的处理节点
      "running_list": string[],   // 正在处理的节点
      "durations": { [step: string]: number }  // 各节点耗时(秒)
    }
```

## 前端逻辑要点

- **节点数差异**：PDF 文件 8 个节点（含 pdf_to_md 转换），MD 文件 7 个节点
- **进度计算**：`(已完成节点数 / 总节点数) * 100`
- **轮询间隔**：1.5 秒轮询 `/status/{taskId}` 直到任务完成或失败



123456