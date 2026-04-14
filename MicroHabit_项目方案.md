# MicroHabit · 微习惯打卡 App - 项目方案

> 版本：v1.0 | 日期：2026-04-14 | 最低 iOS：17.0

---

## 1. 产品概述

**一句话定位**：一款极简、离线优先的微习惯打卡工具，帮助用户通过每日打卡养成好习惯，并可探索、借鉴他人创建的微习惯。

**核心理念**：
- 记录高效 · 体验极简 · 完全免费 · 100% 离线可用
- 数据仅存用户本地 + 个人 iCloud，隐私绝对安全
- 支持匿名使用，无需注册

---

## 2. 技术栈

| 层级 | 技术 | 说明 |
|------|------|------|
| UI 框架 | **SwiftUI** | 声明式 UI，开发效率极高 |
| 数据持久化 | **SwiftData** | iOS 17 原生，完整支持 CloudKit 同步 |
| iCloud 同步 | **CloudKit**（通过 SwiftData） | 用户数据同步至个人 Apple ID |
| 动画/吉祥物 | **SwiftUI Animation + Timer** | 表情切换用 SwiftUI 动画，无需第三方 |
| 推送提醒 | **UserNotifications** | 系统级定时/循环提醒 |
| 地理位置 | **Core Location** | 打卡时可选记录地点 |
| 照片选择 | **PhotosUI / PHPickerViewController** | 打卡时附加照片 |
| 列表/数据 | **SwiftUI List / lazy stack** | 高性能列表渲染 |

> ⚠️ **无需任何第三方依赖**（除 Lottie 可选外），完全使用 Apple 原生框架。

---

## 3. 数据模型设计（SwiftData）

```swift
// ============================================
// 习惯卡片（用户创建的微习惯）
// ============================================
@Model
class Habit {
    var id: UUID
    var title: String                      // 习惯名称，如"每天早起喝杯水"
    var description: String?               // 可选描述
    var emoji: String                      // 图标，如"💧"
    var colorHex: String                   // 主题色，如"#4ECDC4"
    var createdAt: Date
    var updatedAt: Date

    var isPublic: Bool                     // 是否公开（发现页可见）
    var category: HabitCategory            // 分类

    // 统计
    var currentStreak: Int                 // 当前连续打卡天数
    var longestStreak: Int                 // 历史最长连续天数
    var totalCheckIns: Int                 // 累计打卡次数
    var level: Int                         // 当前等级

    // 关联
    @Relationship(deleteRule: .cascade) var checkIns: [CheckIn]
}

enum HabitCategory: String, Codable, CaseIterable {
    case health = "💪 健康"
    case study = "📚 学习"
    case life = "🌿 生活"
    case sport = "🏃 运动"
    case hobby = "🎨 爱好"
    case other = "📌 其他"
}

// ============================================
// 打卡记录（每次打卡产生一条）
// ============================================
@Model
class CheckIn {
    var id: UUID
    var habit: Habit?                      // 关联的习惯
    var checkInAt: Date                   // 打卡时间

    // 可选的丰富打卡内容
    var latitude: Double?                  // 打卡地点纬度
    var longitude: Double?                 // 打卡地点经度
    var locationName: String?              // 地点名称（如"公司"）

    @Relationship(deleteRule: .cascade) var photos: [PhotoRecord]
    @Relationship(deleteRule: .cascade) var choices: [ChoiceRecord]
    @Relationship(deleteRule: .cascade) var notes: [NoteRecord]
}

// ============================================
// 打卡附加：照片
// ============================================
@Model
class PhotoRecord {
    var id: UUID
    var imageData: Data                   // 压缩后的图片
    var createdAt: Date
}

// ============================================
// 打卡附加：选择题（用户自定义选项）
// ============================================
@Model
class ChoiceRecord {
    var id: UUID
    var question: String                  // 问题，如"今天感觉如何？"
    var options: [String]                 // 选项，如["很好","一般","不太好"]
    var selectedIndex: Int                // 用户选择的序号（0起）
}

// ============================================
// 打卡附加：文本备注
// ============================================
@Model
class NoteRecord {
    var id: UUID
    var content: String                   // 文本内容
    var createdAt: Date
}

// ============================================
// 用户个人资料（本地）
// ============================================
@Model
class UserProfile {
    var id: UUID
    var nickname: String                  // 昵称（匿名时为"匿名用户"）
    var avatarEmoji: String               // 头像表情
    var joinDate: Date                   // 加入日期
    var totalDaysActive: Int             // 活跃天数
    var totalHabitsCompleted: Int        // 累计完成习惯数
    var totalCheckIns: Int               // 累计打卡次数
}
```

---

## 4. UI/UX 设计

### 4.1 页面结构（TabBar 4 个 Tab）

```
┌─────────────────────────────────────────┐
│            MicroHabit                   │
├─────────────────────────────────────────┤
│                                         │
│   [ Tab 1 ]   [ Tab 2 ]   [ Tab 3 ]     │
│    今日打卡    发现      创建习惯         │
│                                         │
│                                         │
│                                         │
│                                         │
├─────────────────────────────────────────┤
│   [ Tab 4 ]                             │
│   个人中心                               │
└─────────────────────────────────────────┘
```

### 4.2 各页面说明

#### Tab 1 - 今日打卡（HomeView）
- 顶部：**吉祥物表情动画**（定时切换表情 + 文字提醒）
- 中部：**今日待打卡列表**（每个习惯一个卡片，打勾提交）
- 点击卡片 → 展开打卡表单（照片/选项/备注）

#### Tab 2 - 发现（DiscoverView）
- 顶部：**搜索栏** + **分类筛选**
- 瀑布流：别人公开的微习惯卡片
- 点击 → 查看详情 → **一键克隆**到自己的习惯库

#### Tab 3 - 创建习惯（CreateHabitView）
- 步骤引导式创建：
  1. 名称 + emoji + 颜色
  2. 打卡提醒时间（可选）
  3. 打卡表单定制（是否需要照片/选择题/备注）
  4. 公开/私密设置

#### Tab 4 - 个人中心（ProfileView）
- 头像 + 昵称 + 等级徽章
- **数据统计**：累计天数 / 连续最长 / 习惯数
- **成就列表**：里程碑徽章
- **习惯管理**：查看/编辑/删除我的习惯
- **iCloud 状态指示**：同步状态

### 4.3 吉祥物动画方案

```swift
// 吉祥物表情状态
struct MascotState {
    let emoji: String
    let message: String
}

// 不同时间段的提醒文案
static let states: [MascotState] = [
    MascotState(emoji: "😊", message: "新的一天，开始打卡吧！"),
    MascotState(emoji: "😎", message: "上午好，完成今天的任务了吗？"),
    MascotState(emoji: "🤔", message: "有个习惯还没打卡哦～"),
    MascotState(emoji: "😴", message: "快到休息时间了，别忘了打卡！"),
    MascotState(emoji: "🥳", message: "今日任务全部完成，太棒了！"),
    MascotState(emoji: "😢", message: "今天有习惯忘了打卡，明天补上吧"),
    MascotState(emoji: "🤩", message: "连续打卡7天！继续保持！"),
    MascotState(emoji: "💪", message: "养成好习惯，遇见更好的自己！"),
]

// 用 Timer 每30分钟切换一次表情
// 配合 SwiftUI 的 withAnimation 实现平滑过渡
```

---

## 5. 核心功能详解

### 5.1 打卡流程

```
用户点击习惯卡片
        ↓
    打卡表单弹窗
    ├─ ☑️ 确认打卡（默认）
    ├─ 📷 添加照片（可选，多张）
    ├─ ❓ 选择题（如果创建时添加了）
    ├─ 📝 文本备注（可选）
    └─ 📍 位置（可选，自动获取或手动）
        ↓
    提交 → 打卡成功动画 → 刷新列表
```

### 5.2 等级系统

| 等级 | 名称 | 累计打卡天数 | 徽章 |
|------|------|------------|------|
| Lv.1 | 起步 | 0 | 🌱 |
| Lv.2 | 坚持 | 7 | 🌿 |
| Lv.3 | 进阶 | 21 | 🌳 |
| Lv.4 | 达人 | 50 | ⭐ |
| Lv.5 | 大师 | 100 | 🌟 |
| Lv.6 | 传奇 | 200 | 💫 |

**里程碑结算画面**：当一个习惯达到特定天数（如7天、30天、100天），生成精美的完成结算卡片，可保存到相册或分享。

### 5.3 朋友圈分享

- 打卡完成后，一键生成**分享卡片**（图片形式）
- 包含：习惯名称 + 连续打卡天数 + 吉祥物表情 + 简洁标语
- 使用 `UIActivityViewController` 呼出系统分享面板

### 5.4 离线优先设计

```
┌──────────────────────────────────────┐
│  SwiftData (本地 SQLite)             │
│  ↓（网络可用时）                      │
│  CloudKit 自动同步到用户 iCloud       │
│  ↓                                   │
│  用户其他设备可访问（iPad等）          │
└──────────────────────────────────────┘

关键：CloudKit 同步对用户完全透明，
     开发者只需操作 SwiftData，无需手动处理网络逻辑。
```

---

## 6. 开发阶段规划

| 阶段 | 内容 | 预计时间 |
|------|------|---------|
| **Phase 1** | 项目搭建、SwiftData 模型、基础 Tab 框架 | 1 周 |
| **Phase 2** | 今日打卡页面 + 打卡表单（照片/选项/备注/位置） | 1.5 周 |
| **Phase 3** | 吉祥物动画 + 推送提醒 | 0.5 周 |
| **Phase 4** | 创建习惯流程 + 表单定制 | 1 周 |
| **Phase 5** | 发现页 + 克隆习惯功能 | 1 周 |
| **Phase 6** | 个人中心 + 等级系统 + 里程碑结算 | 1 周 |
| **Phase 7** | iCloud 同步验证 + Bug 修复 | 1 周 |
| **Phase 8** | TestFlight 内测 + 迭代 | 2 周 |

**总计**：约 9 周（可压缩）

---

## 7. 需要 Apple 开发者账号吗？

| 场景 | 是否需要 | 费用 |
|------|---------|------|
| 本地真机调试 | 需要（免费 Dev 账号即可） | 免费 |
| TestFlight 内测 | 需要（付费开发者账号） | $99/年 |
| App Store 上架 | 需要 | $99/年 |

**建议**：先开发，等快完成时再注册付费账号。

---

## 8. 下一步可以开始的工作

- [ ] **PRD 细化**：把每个页面的详细交互逻辑写清楚
- [ ] **UI 设计**：用 Figma 出高保真设计稿
- [ ] **SwiftData 模型**：建好 .swift 文件，写好 Schema
- [ ] **吉祥物资源**：准备一套 emoji 表情包（或 SF Symbols）
- [ ] **App Icon**：设计 App 图标

---

*本文档为技术方案初稿，具体实现时可根据产品反馈调整。*
