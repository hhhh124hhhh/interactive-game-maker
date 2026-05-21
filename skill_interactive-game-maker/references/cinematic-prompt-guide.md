# Cinematic Prompt范式 · 互动影游专用

## 核心原则
不是描述需求，是定义审美标准。

## 反面教材（不要）
```
一个穿黑衣服的男人站在拳击台上
28岁女性，长发，淡色连衣裙
城市夜景背景
```
结果：白底立绘，人物站得笔直，像简笔画。

## 正面范式（要）

### 结构公式
```
[Cinematic still], [人物描述], [动作/状态], [场景描述]. 
Lighting: [光源方向+色温+效果]. 
Mood: [情绪关键词2-3个]. 
Composition: [构图法则+主体位置+留白]. 
Grounded realism, emotional storytelling --ar 16:9
```

### 示例

#### 角色头像（不是立绘）
```
Cinematic portrait, a 35-year-old Chinese man, weathered face, short cropped hair, 
scar above left eyebrow, intense gaze. 
Lighting: Harsh overhead light creating deep eye socket shadows, rim light on right shoulder. 
Mood: Defiant, contained rage. 
Composition: Center frame, tight crop shoulders up, dark background.
Grounded realism --ar 1:1
```

#### 场景背景
```
Cinematic still, abandoned industrial warehouse, rusted catwalks overhead, 
single fluorescent light flickering, water dripping from pipes onto cracked concrete floor. 
Lighting: Cold blue-green fluorescent from above, warm amber spill from a doorway in the distance. 
Mood: Oppressive, foreboding, claustrophobic. 
Composition: Wide shot, deep depth of field, leading lines from catwalk drawing eye to distant doorway.
Grounded realism, environmental storytelling --ar 16:9
```

#### 情感场景
```
Cinematic still, a woman's silhouette standing in a doorway, 
one hand on the frame, looking back into a dark room. 
Lighting: Warm golden light from behind creating full silhouette, 
cold blue light from inside barely touching her face. 
Mood: Reluctant, torn, bittersweet. 
Composition: Door frame as natural border, subject off-center left, negative space in dark room.
Grounded realism, emotional storytelling --ar 16:9
```

## 关键词速查

### 光源
- side light（侧光，戏剧感）
- rim light（轮廓光，分离感）
- overhead harsh light（顶光，压迫感）
- golden hour（暖光，温情）
- neon glow（霓虹，赛博）
- single candle light（烛光，私密）

### 情绪
- defiant（反抗的）
- contained rage（压抑的怒）
- reluctant（不情愿的）
- bittersweet（苦甜参半）
- foreboding（不祥的）
- quiet determination（沉默的坚定）

### 构图
- center frame（居中，力量感）
- off-center left（偏左，留白给未来）
- tight crop（近景，亲密/压迫）
- wide shot（远景，环境叙事）
- leading lines（引导线，指向关键）
- door frame / window frame（框架构图，被束缚）

## 生图流程
1. 先用1-2张试prompt，确认风格
2. 满意后批量生成
3. 生成后立即建路径表（编号+文件名+对应场景）
4. 全部推到扣子编程项目后，统一更新image-paths.ts
