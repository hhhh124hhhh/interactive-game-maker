# 扣子编程第一轮Prompt模板

## 使用说明
创建新项目后，第一轮就发这个prompt。不要先发简单需求再逐步加，会走弯路。

---

## 模板

创建一个互动影游web应用。

【故事主题】{一句话核心主题}
【主角】{主角描述}
【参考风格】隐形守护者/Late Shift/底特律变人

### 核心架构

1. **引擎**：Next.js + React + TypeScript
2. **剧本独立模块**：`src/lib/story-data.ts`，纯数据（场景/对话/选项/关系值/结局），与引擎完全解耦
3. **资源路径集中管理**：`src/lib/image-paths.ts`，所有图片/音频路径唯一配置源
4. **html标签**：加 `suppressHydrationWarning` 防hydration报错

### 视觉风格（最重要）

- **零UI全屏沉浸**，不是视觉小说/Galgame
- **角色用小圆形头像嵌入字幕条**，不要大立绘叠加在场景上
- **对话用极简字幕条**，底部居中，半透明黑底+白字+小头像，电影字幕感
- **选项用浮动文字**，融入画面，不要弹出式选择框
- **首页是电影海报**，巨字标题+tagline，不要游戏菜单（新游戏/继续/设置）
- **章节卡**：全屏黑底+白字一句话点题，淡入淡出

### 场景过渡

不要直接切画面。三步走：
1. 黑屏遮罩覆盖旧场景（0.5s淡出）
2. 电影章节卡（2s停留）
3. 淡入新场景（1s淡入）

### 数值系统

- 关系值范围0-100，每个角色一个维度
- 条件分支：选项可用条件=关系值≥阈值
- 灰色禁用选项：条件不满足时显示但不可点，让玩家知道有另一条路
- 隐藏计数器（如nonViolentChoices），用于解锁关键选项
- 关系值变化时Toast提示

### BGM系统

- 每个场景节点有bgm字段，进入场景自动切换
- 切换时1秒淡出+2秒淡入
- 关键选择点设 `bgm: 'none'`，只有环境音，制造压迫感
- 全局音乐开关按钮（右上角音符图标）
- B键快捷切换静音
- 先用Web Audio API程序化合成占位，后期替换真实mp3

### TTS语音

- 每句对话自动触发语音朗读
- 不同角色不同音色
- 打字机等待TTS音频加载完成后再启动，确保声文同步
- M键或按钮切换静音

### 存档系统

- 自动存档：每次场景切换自动保存
- 手动存档：3个槽位，显示章节名+时间+关系值快照
- 结局图鉴：已解锁结局的展示页面

### QTE系统

- 特定场景（如拳场打斗）触发限时按键
- 成功/失败影响关系值和后续剧情

### 4个结局

- Good结局：核心条件满足
- Normal结局：部分条件满足
- Bad结局：关键条件不满足
- Hidden结局：极苛刻条件

### 剧本数据结构

```typescript
interface Scene {
  id: string;
  chapterTitle?: string;  // 电影章节卡标题
  bg: string;             // 背景图key
  bgm: string;            // BGM key或'none'
  dialogues: Dialogue[];
  choices?: Choice[];
  ending?: Ending;
}

interface Dialogue {
  speaker: string;
  avatar: string;         // 角色头像key
  text: string;
  voiceKey?: string;      // TTS音色
}

interface Choice {
  text: string;
  nextScene: string;
  effects: Effect[];      // 关系值变化
  condition?: Condition;  // 可用条件
  disabled?: boolean;     // 灰色禁用
  disabledReason?: string;// 禁用原因提示
}

interface Effect {
  target: string;         // 关系值名
  value: number;          // 变化量
}

interface Condition {
  target: string;
  operator: '>=' | '<=' | '==' | '>';
  value: number;
}
```

### 部署检查清单

1. 首页正常显示（电影海报风格）
2. 全流程可走通
3. 点击无卡死
4. TTS和文字同步
5. 图片无破图
6. BGM切换正常
7. 关系值变化有提示
8. 存档/读档正常
9. 章节过渡干脆
10. 灰色禁用选项正确
