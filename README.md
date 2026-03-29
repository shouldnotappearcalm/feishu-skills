# feishu-skills

飞书 AI 助手技能集合，用于配合 [OpenClaw](https://openclaw.ai) 或其他 AI Agent 框架，让 AI 助手可以主动向飞书用户/群组发送文件和图片。

---

## Skills

### [`feishu-send-file`](./skills/feishu-send-file)

> 飞书发送本地文件 & 图片（两步法：upload → send）

AI 助手产出图表、报告、代码文件后，通过此技能直接发送到飞书私聊或群聊，无需用户手动下载。

**核心特性：**

- 📎 发送任意文件（PDF、HTML、ZIP、CSV 等）
- 🖼️ 标准图片消息：采用飞书官方推荐的两步上传链路（`im/v1/images` -> `image_key`），确保图片在私聊和群聊中获得最佳预览。
- 🤖 全场景 ID 自动识别：支持 `ou_` 前缀（私聊）和 `oc_` 前缀（群聊），脚本自动判断 `receive_id_type`。
- 🌐 国际版 Lark：完美适配 Lark Suite 的 API 端点。

**快速使用：**

```bash
# 发图片
python3 skills/feishu-send-file/scripts/send_image.py <image_path> <receive_id> <app_id> <app_secret>

# 发文件
python3 skills/feishu-send-file/scripts/send_file.py <file_path> <receive_id> <app_id> <app_secret>
```

`receive_id` 支持 `ou_xxx`（私聊）和 `oc_xxx`（群聊），无需手动指定类型。

---

## 目录结构

```
feishu-skills/
└── skills/
    └── feishu-send-file/
        ├── SKILL.md                  # 技能说明（供 AI 读取）
        └── scripts/
            ├── send_image.py         # 发送图片脚本
            └── send_file.py          # 发送文件脚本
```

## 前置条件

- Python 3.7+
- `curl`（系统自带即可）
- 飞书自建应用的 `app_id` 和 `app_secret`，需开通以下权限：
  - `im:message:send_as_bot`（发消息）
  - `im:resource`（上传文件/图片）

## 配置

脚本从参数直接接收凭据，无需环境变量。凭据可从 OpenClaw 配置读取：

```bash
grep -A 2 '"feishu"' /root/.openclaw/openclaw.json | grep -E '(appId|appSecret)'
```

## 使用示例

```bash
# 发图片给个人
python3 skills/feishu-send-file/scripts/send_image.py \
  ./chart.png ou_xxxxxxxx $APP_ID $APP_SECRET

# 发文件到群聊
python3 skills/feishu-send-file/scripts/send_file.py \
  ./report.pdf oc_xxxxxxxx $APP_ID $APP_SECRET

# 国际版 Lark
python3 skills/feishu-send-file/scripts/send_image.py \
  ./chart.png ou_xxxxxxxx $APP_ID $APP_SECRET lark
```

## License

MIT
