# 布鲸 Bujing

**内容应用的创建与持续运营平台** —— 可视化编排、自托管 Runtime、服务端驱动 UI（SDUI），让机构**不懂开发，也能拥有并持续更新自己的 App**。

[官网](https://bujing.run) · [文档](https://docs.bujing.run) · [Flutter SDK（pub.dev）](https://pub.dev/packages/bujing_sdui)

---

## 布鲸是什么

布鲸把「做一个 App」拆成三件简单的事：

```
  设计器编排            发布推送             终端呈现
┌──────────┐       ┌──────────────┐      ┌──────────────┐
│ Platform │ ────► │   Runtime    │ ───► │  App / SDK   │
│ 拖拽 + AI │       │ 机构自托管    │      │ SDUI 实时渲染 │
│ 设计页面  │       │ 内容·数据·用户 │      │ 改完即达用户  │
└──────────┘       └──────────────┘      └──────────────┘
```

1. 在**设计器**里拖拽组件、绑定内容，搭出应用的页面与结构；
2. 发布后推送到机构**自己的 Runtime**（自托管，数据不出门）；
3. App 端按 SDUI 协议实时渲染——**此后每次改版、改版式、改内容，都不用再发版、不用等应用商店审核**。

## 为什么选布鲸

### 🚀 改版不用发版，内容不用等审核

页面结构、版式、栏目、活动页全部由服务端下发。编辑改完即上线，用户打开 App 就是新版——对新闻、资讯、课程这类**时效就是生命线**的内容形态，这是与传统开发模式的代差。

### 🧩 不懂开发，也能建应用

- 可视化设计器：100+ 现成组件（轮播、分类栏、内容列表、播放器、阅读器、会员付费……）拖拽成页
- 内容、数据、用户、订单都在 Runtime 控制台里管理，不写一行代码
- 从空白到可安装的 APK/IPA，全程在平台内完成

### 🤖 为 AI 时代而建：全链条开放的 MCP

布鲸是少数把**整条链路开放给 AI agent** 的平台：通过标准 MCP 协议，agent 可以建应用、搭页面、绑数据、建数据表与脚本接口、发布、打包，甚至远程操作真机预览——配合规则校验（check_page 体检、版本冲突保护、操作审计与回收站），让 AI 干活既快又可控。你用 Claude、Cursor 或任何支持 MCP 的工具，都能直接操作自己的布鲸平台。

### 🔐 数据主权在机构自己手里

Runtime 由机构自托管：内容、用户、会员与订单数据全部落在机构自己的服务器上，平台不经手、不沉淀。一个 Runtime 可承载多个应用，按应用分桶管理。**工具是平台的，资产是你的。**

### 📱 一种编排，多种到达方式

| 形态 | 适合场景 |
| --- | --- |
| 完整 App（APK / IPA） | 从零拥有一个独立应用 |
| Flutter SDK（本仓库） | 已有 Flutter App，嵌入布鲸驱动的页面 |
| Android / iOS 原生 SDK | 已有原生应用，混合接入 |
| 运营位组件 | 在自有页面里钉一块由 Runtime 投放的内容区 |

### 📰 为内容机构而生

文章、视频、音频、电子书、漫画等内容形态原生支持；分类频道、推荐枢纽、搜索、收藏、评论、会员与付费墙一应俱全。报社、出版社、行业媒体、培训机构——内容是你们的资产，布鲸只做趁手的工具。

## 愿景：机构主权与联邦接入

布鲸正在向**联邦应用生态**演进：有资质的机构各自运营自己的 Runtime 与应用，通过统一的发现入口互相到达——**只融应用、不融内容**，排序透明且永不出售，机构的用户与数据永远属于机构自己。比入驻大平台小程序更低的门槛（无开发、无发版审核），比自建团队更轻的负担，这是我们为权威内容机构准备的下一代分发方式。

## Flutter SDK 快速开始

在已有 Flutter App 里嵌入布鲸页面（要求 Flutter ≥ 3.44.4）：

```yaml
dependencies:
  bujing_sdui: ^1.0.3
```

```dart
import 'package:bujing_sdui/bujing_sdui.dart';
import 'package:sdui_core/sdui_core.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  await BujingSdui.init(BujingSduiOptions(
    runtimeBaseUrl: 'https://your-runtime.example.com', // 你自托管的 Runtime
    env: BujingEnv.prod,
    projectId: 'prj_xxxxxxxx',
  ));
  await BujingSdui.loadConfig();

  runApp(const MyApp());
}

// 在 MaterialApp 之上挂 SduiScope，宿主保留自己的路由
SduiScope(
  registry: BujingSdui.createWidgetRegistry(),
  actionRegistry: BujingSdui.createActionRegistry(),
  child: MaterialApp(/* 你的 App */),
)

// 随时打开一个由 Runtime 驱动的页面
Navigator.of(context).push(BujingSdui.createPageRoute('home'));
```

完整的安装说明、Android 宿主配置、宿主导航通道与鉴权接入，见 [pub.dev 上的包文档](https://pub.dev/packages/bujing_sdui)。

## 了解更多

- 官网：[bujing.run](https://bujing.run)
- 文档：[docs.bujing.run](https://docs.bujing.run)
- 问题反馈：[GitHub Issues](https://github.com/KBC-loader/bujing/issues)

---

*布鲸 Bujing —— 让每一家内容机构，都拥有一款自己的 App。*
