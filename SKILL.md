---
name: project-handoff
description: 跨 Agent 项目交接协议。在对话结束时将当前进展、决策和下一步写入项目目录的 HANDOFF.md，让其他 Agent 能无缝接手继续工作。
allowed-tools: Read, Edit, Write, Bash
---

# 项目交接协议（Project Handoff）

## 核心理念

每次对话结束前，把「我做了什么 / 停在哪 / 下一个人从哪接」写成一份清单。
下一个 Agent 打开项目时，先读这份清单，3分钟内上手。

---

## 触发时机

以下任一条件触发写交接文档：
- 用户说"先到这里"/"下次继续"/"结束了"/"好了先这样"
- 用户切换话题，当前任务明显暂停
- 对话完成了一个阶段性目标
- 用户主动说"写个交接"/"记录一下进展"

**不要等用户提醒，主动在对话尾声写交接。**

---

## 交接文档位置

**规则**：写入当前项目的工作目录，文件名固定为 `HANDOFF.md`

**如何确定项目目录**（按优先级）：
1. 对话中明确提到的路径（如 `~/.xiaomei-workspace/xxx/`）
2. 本次操作中读写最多的目录
3. 项目注册表中该项目的 `path` 字段：`~/.xiaomei-workspace/project-registry.json`
4. 兜底：`~/.xiaomei-workspace/handoffs/[项目名]-HANDOFF.md`

---

## 交接文档格式

```markdown
# [项目名] 交接文档

> 更新时间：YYYY-MM-DD HH:MM | Agent：[agent名称] | 会话摘要：[一句话]

## ✅ 本次完成

- [具体做了什么，用动词开头，一行一件事]
- [...]

## 📍 当前状态

**进展到**：[用一句话说清楚现在停在哪个节点]

**关键文件**：
- `路径/文件名` — [这个文件是什么，当前状态]
- [...]

**已知问题**：
- [如果有卡点/bug/待确认的事，列在这里]
- 无

## 🚀 下一步（接手人直接执行）

1. [最优先的第一步，要具体可执行]
2. [第二步]
3. [...]

## 🧠 背景知识（接手必读）

- [做了什么重要决策，以及原因]
- [踩过的坑，避免重复]
- [依赖关系、前置条件]

## 💬 原始需求上下文

[用2-3句话描述用户最初想做什么，以及当前阶段目标]
```

---

## 写交接的操作流程

### Step 1：确定项目目录
```bash
# 查项目注册表，找到项目路径
cat ~/.xiaomei-workspace/project-registry.json | python3 -c "
import json, sys
d = json.load(sys.stdin)
for p in d.get('projects', []):
    print(p.get('id'), '|', p.get('path', '未知'))
"
```

### Step 2：写入 HANDOFF.md

按上面的格式，填写本次对话的真实内容。**不要模板化、不要废话**，每一行都要有信息量。

### Step 3：更新项目注册表（可选）

如果项目状态有变化，同步更新 `project-registry.json`：
```bash
# 示例：更新项目状态
python3 - <<'EOF'
import json
with open('/Users/xinyue/.xiaomei-workspace/project-registry.json', 'r') as f:
    d = json.load(f)
for p in d['projects']:
    if p['id'] == 'YOUR_PROJECT_ID':
        p['status'] = 'in-progress'  # running/stuck/done/in-progress
        p['date_updated'] = '2026-03-23'
        p['resumeSteps'] = ['读 HANDOFF.md', '执行下一步1', '执行下一步2']
        break
with open('/Users/xinyue/.xiaomei-workspace/project-registry.json', 'w') as f:
    json.dump(d, f, ensure_ascii=False, indent=2)
print('✅ 注册表已更新')
EOF
```

### Step 4：告知用户
```
已写交接文档到 [路径]/HANDOFF.md
下一个 Agent 读这个文件即可无缝接手。
```

---

## 接手项目的操作流程

当用户说"继续上次的项目"/"接着做 xxx"时：

### Step 1：找交接文档
```bash
# 方法A：直接找项目目录下的 HANDOFF.md
ls [项目路径]/HANDOFF.md

# 方法B：搜索所有交接文档
find ~/.xiaomei-workspace -name "HANDOFF.md" -newer /tmp/nonexistent 2>/dev/null
ls ~/.xiaomei-workspace/handoffs/ 2>/dev/null
```

### Step 2：读取并理解上下文
```
Read [项目路径]/HANDOFF.md
```

### Step 3：向用户确认接手
```
我已读取上次的交接文档。
上次完成了：[一句话总结]
当前停在：[位置]
准备执行下一步：[第一步]

确认继续吗？
```

---

## 写作质量标准

✅ **好的交接文档**：
- "执行 `bash ~/sync.sh` 后出现报错 `permission denied`，原因是 cron 用户没有写权限，已临时 chmod 777 但未持久化"
- "下一步：在 launchd plist 里加 `EnvironmentVariables` 字段，参考 auto-morning-bench 的写法"

❌ **差的交接文档**：
- "完成了一些工作"
- "继续进行项目"
- "下一步继续完善"

---

## 注意事项

- HANDOFF.md 每次覆盖写入（不追加），保持最新状态
- 如果有多个并行子任务，分 section 写清楚各自状态
- 命令路径用绝对路径，不用 `~` 缩写（方便不同用户环境）
- 涉及敏感信息（密钥、密码）不要写入文档
