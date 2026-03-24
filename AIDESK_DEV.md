# Clove - aidesk 维护指引

本文档是 aidesk 团队维护的 Clove Fork 专属指引，含本地开发、Docker 构建和部署操作细节。Fork 地址：[aideskdevservice/clove](https://github.com/aideskdevservice/clove)。

---

## 分支策略

| 分支 | 说明 |
|------|------|
| `main` | 镜像上游 `mirrorange/clove`，只做 `fetch`，不直接修改 |
| `aidesk/main` | 所有自定义 Patch 在此分支开发、推送和构建 |

所有 aidesk 的自定义改动均标注 `[aidesk patch]` 注释，方便与上游区分。

---

## 本地开发 & Docker 构建

### 前提依赖

- Docker Desktop (已集成 WSL2 支持)
- Git

### 第一次构建

```bash
# 1. 确保已切换到 aidesk 维护分支
cd ~/clove
git checkout aidesk/main

# 2. 初始化前端子模块（front/ 是 git submodule，首次使用必须执行）
git submodule update --init --recursive

# 3. 构建本地镜像（会自动编译前端 + Python 后端）
#    注意：首次构建需要下载 node/python 基础镜像，大约 5~10 分钟
cd ~/aidesk-workspace/deployment/clove-proxy
docker compose build

# 3. 启动服务
docker compose up -d

# 4. 查看日志确认启动成功
docker logs clove -f
```

### 修改代码后重新构建

```bash
cd ~/clove
# ... 做你的代码修改，然后 commit ...

cd ~/aidesk-workspace/deployment/clove-proxy
docker compose build --no-cache   # 加 --no-cache 避免旧层缓存
docker compose up -d
```

### 停止 / 清理

```bash
cd ~/aidesk-workspace/deployment/clove-proxy
docker compose down                # 停止并移除容器（数据保留在 ./data/）
docker compose down -v             # 彻底清除（含数据卷，慎用！）
```

---

## 添加 Claude 账号

### 推荐：OAuth 登录（最优，直走原生 API）

1. 访问管理面板：[http://localhost:5201](http://localhost:5201)
2. 登录密码：`sk-clove-admin`（由 `ADMIN_API_KEYS` 环境变量控制）
3. 点击 **「OAuth 登录」** → 在弹出页面中用 Claude 账号授权
4. 成功后，账号类型应显示为 `both`（兼备 OAuth Token + Cookie）

### 备选：添加 Cookie（降级，走网页反代）

1. 浏览器登录 [claude.ai](https://claude.ai) 并开始一次对话
2. 打开开发者工具 → Network 标签 → 过滤 `chat_conversations`
3. 找一个 XHR 请求 → 复制 Request Headers 中的完整 `Cookie` 字段值
4. 回到管理面板 → **「添加 Cookie」** → 直接粘贴，若弹警告点「仍然提交」
5. Clove 会在后台异步尝试将账号升级为 `both` 模式

> **注意**：Cookie 方式只支持使用短格式模型别名（如 `claude-opus-4-6`），不支持带日期的 ID（如 `claude-opus-4-20250514`）。

---

## 调用测试

```bash
cd ~/aidesk-workspace/services/ai-service
uv run python /tmp/test_clove.py
```

---

## 同步上游更新

```bash
cd ~/clove

# 1. 拉取官方最新
git fetch upstream

# 2. 切换到我们的维护分支
git checkout aidesk/main

# 3. 把上游最新 commit 垫到底部，我们的 Patch 依然在顶
git rebase upstream/main

# 4. 若有冲突：解决后执行
git add .
git rebase --continue

# 5. 推送（force 因为 rebase 改变了 commit SHA）
git push origin aidesk/main --force-with-lease

# 6. 重新构建 Docker 镜像
cd ~/aidesk-workspace/deployment/clove-proxy
docker compose build --no-cache
docker compose up -d
```

---

## 环境变量参考

关键配置见 `deployment/clove-proxy/docker-compose.yml`：

| 变量 | 说明 | 当前值 |
|------|------|--------|
| `ADMIN_API_KEYS` | 管理面板访问密码 | `sk-clove-admin` |
| `API_KEYS` | 程序调用凭证 | `sk-clove-test` |
| `MAX_MODELS` | 要求 Max 账号才能走 OAuth 的模型列表（留空=所有模型都尝试） | `` (空) |
| `REQUEST_TIMEOUT` | 单次请求超时（秒） | `60` |
