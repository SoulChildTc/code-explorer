# 覆盖度

自足的前提是**知道总共有多少**。这一节解决两件事：怎么清点，怎么算够不够。

---

## 一、清点：先列全

### CLI：先分清有没有子命令

```bash
TOOL=<命令名>

# 有没有子命令？没有的话（单层命令类工具）跳过第 2 步
$TOOL --help | grep -qE "^\s{2,}[a-z][a-z-]+\s{2,}\S" && echo "有子命令" || echo "没有子命令"
```

**有子命令时：**

```bash
# 1. 列出子命令
$TOOL --help | grep -oE "^\s{2,}[a-z][a-z-]+" | tr -d ' ' | sort -u

# 2. 每个子命令的参数（逐个跑，全部保存）
$TOOL --help > /tmp/help-root.txt
for c in $($TOOL --help | grep -oE "^\s{2,}[a-z][a-z-]+" | tr -d ' ' | sort -u); do
  $TOOL "$c" --help > "/tmp/help-$c.txt" 2>/dev/null
done
```

**数总数（两种都要用这个）：**

```bash
# 只数「看起来像参数」的行首，去重
# 不要用 grep -c "^\s+(-|--)" —— 那会把说明行也算进去
cat /tmp/help-*.txt 2>/dev/null | grep -oE '^\s+-{1,2}[A-Za-z0-9][A-Za-z0-9_-]*' \
  | tr -d ' ' | sort -u | wc -l
```

为什么不能直接数行：`--help` 里描述换行后常以 `-` 开头，会被算成参数。
粗数和真实值可能差三成 —— 分母错了，后面覆盖度全废。

**数出来的数字要能对得上。** 抽完写进 `coverage.md` 时，
如果发现「参数 106 项」但表里只列了 80 行，说明漏了，回去补。

### 库 / SDK

```bash
# Python：导出面
python3 -c "import pkg; print(len([x for x in dir(pkg) if not x.startswith('_')]))"
grep -c "^def \|^class " pkg/__init__.py

# TypeScript
grep -c "^export " index.d.ts

# Go
grep -c "^func [A-Z]" *.go
```

### 配置项

```bash
# Python (pydantic 之类)
grep -cE "^\s+[a-z_]+:" config.py
# JSON schema
python3 -c "import json;print(len(json.load(open('schema.json'))['properties']))"
```

### 环境变量

**要给全，只 grep Python/JS 会漏掉 Rust、Go、C。**

```bash
{
  # Python / JS
  grep -rhoE "environ\.get\(['\"][A-Z_]+|getenv\(['\"][A-Z_]+|process\.env\.[A-Z_]+" \
    --include="*.py" --include="*.js" --include="*.ts" 2>/dev/null
  # Rust
  grep -rhoE 'env::var\("[A-Z_]+' --include="*.rs" 2>/dev/null | sed 's/.*"//'
  # Go
  grep -rhoE 'Getenv\("[A-Z_]+' --include="*.go" 2>/dev/null | sed 's/.*"//'
} | grep -oE "[A-Z_]{3,}" | sort -u > /tmp/envars.txt

wc -l < /tmp/envars.txt
```

只 grep 一种语言会得到 0 项，而那个项目确实有环境变量。
**先看这是什么语言写的，再决定 grep 哪些扩展名。**

### 计数规则

`total` 算的是**能力项**，不是帮助文本行数：

| 算什么 | 例子 |
|---|---|
| 一个子命令 = 一项 | `<命令> <子命令>` |
| 一个参数 = 一项 | `--<参数名>` |
| 一个导出符号 = 一项 | `<函数名 / 类名>` |
| 一个配置字段 = 一项 | `<字段名>` |
| 一个环境变量 = 一项 | `<UPPER_SNAKE>` |
| 帮助文本的换行、示例 | **不算** |

---

## 二、记录：coverage.md

```markdown
# 覆盖清单 · <项目> <版本>

清点日期：<日期>
清点来源：`<命令> --help` 全部输出、<入口文件>、<配置文件>

### 命令（N 项）

| 项 | 状态 | 位置 |
|---|---|---|
| `<子命令一>` | ✅ | 第二关第 3 页 |
| `<子命令二>` | ✅ | 第三关第 2 页 |
| `<子命令三>` | 📝 | 仅参考栏 |
| `<子命令四>` | ❌ | 需要特定环境才能验证 |

### 参数（N 项）
...

### 环境变量（N 项）
...
```

状态定义：

| 标记 | 含义 |
|---|---|
| ✅ | 参考栏有条目，且正文有讲解或可跑例子（**两者取其一即可**） |
| 📝 | 只在参考栏，正文没展开 |
| ❌ | 不写，**必须写原因** |

✅ 不再要求「正文讲解 + 例子 + 参考条目」三样齐全。理由是正文和附录分属两套
标准（见 SKILL.md「这个 skill 做什么」）：正文要读得顺，附录要全。有些参数
正文里不该展开（低频、边界场景），但在参考栏必须有条目、能查。

`❌` 只允许三种原因：

1. 需要特定硬件或环境才能验证
2. 闭源、不可验证
3. 已废弃

---

## 三、统计：coverage.json

```json
{
  "total": 104,
  "written": 101,
  "skipped": [
    {"item": "--engine", "reason": "需要特定硬件"},
    {"item": "--legacy-env", "reason": "已废弃"}
  ]
}
```

- `total` = 清点出的总数
- `written` = ✅ + 📝 的数量
- `skipped` = ❌ 的项，每条必须有 `reason`

跑校验：

```bash
python3 $SKILL/scripts/verify.py index.html --coverage coverage.json
```

---

## 四、判定

| 覆盖度 | 结果 | 处理 |
|---|---|---|
| ≥ 95% | 通过 | 剩下的都是 ❌ 且有原因 |
| 80–95% | 通过但提醒 | intro 里列出没覆盖什么 |
| < 80% | 不合格 | 继续写；写不完就分轮追加章节 |

**中间轮次只看到提醒是正常的。** 第 1 轮写了 3 章，覆盖度 40% 不奇怪；
闸门卡的是 80%，交付卡的是 95%。

`coverage.json` 本身也要自洽，否则数字随便填就能过：

| 检查 | 例子 |
|---|---|
| `written` 不能超过 `total` | `written:99, total:10` → 拒绝 |
| `written + skipped 数` 不能超过 `total` | 96 + 5 > 100 → 拒绝 |
| 每个 `skipped` 要有 `item` 和 `reason` | 只有 reason → 拒绝 |
| `total` 不能低于 8 | `total:1, written:1` 等于没闸门 → 拒绝 |

---

## 五、常见错误

| 错误 | 为什么错 | 改法 |
|---|---|---|
| 用「常用 30 条」代替清点 | 不知道总数，无法算覆盖度 | 先跑 `--help` 数出 total |
| 把 help 的行数当条目数 | 一个参数可能占 5 行 | 按参数名去重再数 |
| 只数命令不数参数 | 参数才是最难查的部分 | 命令和参数分开算，都计入 total |
| 覆盖度 < 80% 就交付 | 不满足自足 | 继续写，或明确降级为「速览」并告知用户 |
| `skipped` 不写原因 | 无法判断是真不需要还是偷懒 | 每条都必须有 reason |

---

## 分轮写

轮次按总章数定，规则见 SKILL.md「分轮写，但只有一本书」。这里只讲每轮内部怎么做。

### 每轮开始前必做

**🔴 先读一遍已有的 `content.json`。**

不是看一眼，是完整读。要确认：

- 用了哪些术语，定义在哪一章
- 前面承诺过「后面会讲 X」，X 现在要讲到了吗
- 章节编号到哪儿了
- `sources` 里已有哪些 key，新写的别重复

不读就写，会忘掉前面的约定，写出来的东西和前面接不上。

### 每轮结束时

1. 把新章节追加到 `stages` 数组
2. 更新 `coverage.json` 的 `written`
3. 跑 `python3 $SKILL/scripts/book.py all content.json`
4. 告诉用户：「已写 N 章 M 节，覆盖 X/Y 项。还差 Z。」

### 章节顺序

**新章节必须接在合理的位置，不能一律往末尾追加。**

比如第 1 轮写了「跑起来」，第 2 轮要加「镜像」——镜子应该在「容器的一生」之前。
这时要**插入到中间**，不是 append。

顺序规则见 SKILL.md 第四步「概念台账」：引入必须先于使用。

