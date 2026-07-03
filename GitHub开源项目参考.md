# GitHub 上 AI 短剧生成相关开源项目

> 更新时间：2026年7月
> 注：大部分是通用型AI短剧工具，需要自行定制医学内容

---

## 🥇 重点推荐

### 1. LumenX — 阿里巴巴开源
- **地址**：[github.com/alibaba/lumenx](https://github.com/alibaba/lumenx)
- **定位**：AI 短漫剧一站式生产平台
- **亮点**：阿里出品，国产友好，中文支持好
- **支持模型**：10+ 种（Wan、可灵、Vidu 等）
- **启动方式**：
  ```bash
  git clone https://github.com/alibaba/lumenx.git
  cd lumenx
  cp .env.example .env
  # 编辑 .env，填入 DASHSCOPE_API_KEY
  npm run dev
  ```
- **推荐指数**：⭐⭐⭐⭐⭐

### 2. Koma Studio — 最完整桌面端工具
- **地址**：[github.com/M-JYuan/Koma](https://github.com/M-JYuan/Koma)
- **定位**：本地桌面端 AI 短剧创作工具
- **流程**：剧本 → 资产 → 分镜 → 生成 → 配音 → 剪辑 → 导出
- **支持模型**：OpenAI/Claude/Gemini/可灵/Runway/Pika/Sora
- **推荐指数**：⭐⭐⭐⭐⭐

### 3. LocalMiniDrama — 完全本地运行
- **地址**：[github.com/xuanyustudio/LocalMiniDrama](https://github.com/xuanyustudio/LocalMiniDrama)
- **定位**：下载 exe 直接运行，数据不出本机
- **推荐指数**：⭐⭐⭐⭐

---

## 🥈 其他值得关注

| 项目 | 地址 | 特点 |
|:----|:----|:----|
| Jellyfish | [github.com/Forget-C/Jellyfish](https://github.com/Forget-C/Jellyfish) | 解决角色一致性，医学短剧最需要 |
| Viral Shorts Engine | [github.com/abc-kkk/viral-shorts-engine](https://github.com/abc-kkk/viral-shorts-engine) | 工业级生产线，支持剪映导出 |
| AI Shorts Factory | [github.com/sanyo4ever/ai-shorts-factory](https://github.com/sanyo4ever/ai-shorts-factory) | 生产级工作流引擎 |
| Yihen-Drama | [github.com/CszYihen/Yihen-Drama](https://github.com/CszYihen/Yihen-Drama) | 企业级架构，Docker一键部署 |

---

## 📊 对比推荐（对你来说）

| 项目 | 上手难度 | 有界面 | 国产友好 | 本地运行 | 推荐 |
|:----|:-------:|:-----:|:--------:|:-------:|:---:|
| **LumenX**（阿里） | ⭐⭐ | ✅ | ✅✅ | ❌需API | 🥇 |
| **Koma Studio** | ⭐⭐ | ✅ | ✅ | ✅ | 🥇 |
| **LocalMiniDrama** | ⭐ | ✅ | ✅ | ✅✅ | 🥈 |
| **Jellyfish** | ⭐⭐⭐ | ✅ | ✅ | ✅ | 🥈 |
| **Viral Shorts** | ⭐⭐⭐ | ✅ | ❌ | ✅ | 🥈 |

---

## 💡 建议路线

**短期（今天就能做）：**
Claude 写剧本 → 即梦出图 → 剪映合成 → 抖音发布

**中期（尝试工具）：**
部署 LumenX 或 Koma Studio，半自动化流程

**长期（规模化）：**
建立病例库 + 标准化制作流程 + 教学平台
