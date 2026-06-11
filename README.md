# ai-remind
Hermes 会话监控 → 飞书提醒

## 功能
- 监控 Hermes 活跃会话（最近10分钟有交互的）
- 会话超时（>3分钟无更新）→ 飞书通知
- clarify 等待超时（agent 问了问题但用户>3分钟没回复）→ 飞书通知
- 通过飞书企业自建应用推送消息

## 本地运行
```bash
pip install -r requirements.txt

# 设置环境变量
export FEISHU_APP_ID="your_app_id"
export FEISHU_APP_SECRET="your_app_secret"
export FEISHU_CHAT_ID="your_chat_id"

python monitor.py
```

## GitHub Actions 运行
1. 在仓库 Settings → Secrets and variables → Actions 中添加：
   - `FEISHU_APP_ID`
   - `FEISHU_APP_SECRET`
   - `FEISHU_CHAT_ID`
   - `FEISHU_RECEIVE_TYPE` (默认 chat_id)

2. 推送代码后，workflow 会每2分钟自动运行
3. 也可以在 Actions 页面手动触发

## 获取 chat_id
在飞书群中 @机器人 发消息，然后调用 API 获取群 chat_id：
```
GET https://open.feishu.cn/open-apis/im/v1/chats
```
或直接用飞书开放平台的 API 调试台获取。
