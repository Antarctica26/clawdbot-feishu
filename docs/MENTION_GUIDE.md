# @提及（Mention）功能指南

## 功能说明

飞书插件已完整支持机器人@其他人的能力。当用户在消息中@某人时，机器人的回复会自动@这些人。

## 使用场景

### 1. 群聊中@多人回复

**用户消息：**
```
@机器人 @张三 @李四 请帮我安排明天的会议
```

**机器人回复：**
```
@张三 @李四 好的，我已记录会议安排请求...
```

### 2. 私聊中转发@（需要明确@机器人）

在私聊场景中，如果消息中@了其他人，机器人也会自动转发@。

## 实现原理

1. **接收消息时**：解析消息中的 `mentions` 字段，提取被@的用户信息
2. **回复时**：自动在回复的第一条消息中包含这些@标签
3. **避免重复**：仅在第一条消息块中包含@标签，后续消息块不再重复

## 技术细节

### 消息格式

**文本消息格式：**
```
<at user_id="ou_xxx">@用户名</at> 消息内容
```

**卡片消息格式：**
```
<at id=ou_xxx></at> 消息内容
```

### 相关代码文件

- `src/mention.ts` - @功能的完整实现
- `src/bot.ts` - 接收消息时解析@信息
- `src/reply-dispatcher.ts` - 回复时自动包含@标签
- `src/send.ts` - 发送带@的消息

## 配置要求

无需额外配置，该功能默认启用。只需确保机器人有以下权限：

- `im:message:send_as_bot` - 以机器人身份发送消息
- `contact:user.base:readonly` - 获取用户基本信息（用于解析用户名）

## 示例代码

### 直接使用 mentions 参数

```typescript
import { sendMessageFeishu } from './send.js';

// 发送带@的消息
await sendMessageFeishu({
  cfg: yourConfig,
  to: 'oc_xxx',
  text: '请查看此消息',
  mentions: [
    { openId: 'ou_xxx', name: '张三', key: '@_user_1' },
    { openId: 'ou_yyy', name: '李四', key: '@_user_2' }
  ]
});
```

### 构建@消息文本

```typescript
import { buildMentionedMessage, formatMentionForText } from './mention.js';

const targets = [
  { openId: 'ou_xxx', name: '张三', key: '@_user_1' }
];

// 自动在消息前添加@标签
const message = buildMentionedMessage(targets, '你好');
// 结果: <at user_id="ou_xxx">@张三</at> 你好
```

## 注意事项

1. **@所有人**：不支持@所有人（`all`），仅支持@特定用户
2. **重复@**：机器人不会重复@同一个人
3. **消息拆分**：当消息被拆分为多个块时，仅在第一块包含@标签
4. **机器人自己**：机器人不会@自己（自动过滤）

## 测试

在群聊或私聊中测试：

1. @机器人 + @其他用户
2. 发送消息
3. 等待机器人回复
4. 验证回复中是否包含了@的其他用户

## 常见问题

**Q: 机器人回复时没有@其他人？**
A: 确保您的消息中确实包含了@标签，并且消息格式正确。

**Q: 在私聊中@功能不生效？**
A: 私聊中需要明确@机器人，机器人才会转发@其他人。

**Q: 可以@所有人吗？**
A: 不支持。机器人仅支持@特定用户。
