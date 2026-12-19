# 口袋车控 iOS 16 移植版（PocketCarControl）

基于开源项目 [zjs215/pocket-car-control](https://github.com/zjs215/pocket-car-control)（Apache-2.0）的公开资料
（README / 品牌适配包 / 更新日志）重新实现的 **iOS 16 · TrollStore（巨魔）** 版 App。

> 非官方、无关联：原项目是独立开发者维护的非官方开源辅助工具，与车企、小米、OPPO 无官方关联。
> 本移植版同样是社区性质的个人移植，不是官方 iOS 版。

## iOS 版与 Android 原版的区别（先看）

Android 原版的核心是 **AppWidgetHost 托管官方 App 的桌面小组件 + 代点官方按钮**（以及米家/小布语音、
小米手环/手表同步、吉利银河/领克蓝牙钥匙自动控锁）。

**iOS 没有 AppWidgetHost 这类能力**：App 读不到其它 App 的界面，也代点不了其它 App 的按钮。
所以原版的核心车控在 iOS 上做不到。本移植版只保留 iOS 合法可做的部分：

| 功能 | iOS 16 移植版 |
| --- | --- |
| 用车账本（加油 / 充电 / 洗车，CSV 导出） | ✅ 完整移植 |
| 车况速记（续航 / 电量历史记录） | ✅ 新增（本地 JSON） |
| 品牌库（4 内置 + 17 在线适配包资料） | ✅ 完整数据 |
| 蓝牙近场信号检测（只读 RSSI） | ✅ 实验功能 |
| AppWidgetHost 小组件车控 | ❌ iOS 无此能力 |
| 米家 / 小布语音、快捷磁贴 | ❌ 依赖 Android |
| 小米手环 / 手表同步 | ❌ 依赖 Android / Vela |
| 银河 / 领克蓝牙钥匙自动控锁 | ❌ 只做 RSSI 扫描，不自动控锁 |

## 功能（iOS 16 版）

- **车控**：车辆品牌选择；品牌适配资料（官方 App 版本、小组件类型、车控动作清单）；
  车况速记（续航 km + 电量 % + 备注，本地历史）；车控动作清单（仅展示，iOS 不代点）。
- **账本**：用车账本——加油 / 充电 / 洗车记录（日期、金额、数量、里程、备注），
  总支出 / 本月支出、按类型筛选、左滑删除、一键导出 CSV（ShareLink）。
- **品牌**：内置 4 品牌（吉利银河、中国版领克、吉利汽车、极氪）+ 在线适配包 17 品牌
  （理想、深蓝、长安引力域、长城、蔚来、乐道、岚图、比亚迪、奇瑞、阿维塔、小鹏、MG、小米汽车、
  长安启源、沃尔沃、荣威、极越），可搜索、可看详情与动作清单。
- **设置**：版本 / 来源 / iOS 版边界说明 / 清空数据 / 蓝牙近场检测入口。

数据全部本地保存：`Documents/ledger.json`、`Documents/readouts.json`（UIFileSharingEnabled 已开）。

## 目录结构

```
PocketCarControl-iOS/
├── project.yml                         # XcodeGen 工程定义
├── Sources/
│   ├── PocketCarApp.swift              # @main 入口
│   ├── ContentView.swift               # TabView：车控 / 账本 / 品牌 / 设置
│   ├── HomeView.swift                  # 车控 + 车况速记（含 AddReadoutView / ReadoutListView）
│   ├── LedgerView.swift                # 用车账本 + AddLedgerView
│   ├── BrandListView.swift             # 品牌库 + BrandDetailView
│   ├── BrandData.swift                 # 4 内置 + 17 在线品牌资料
│   ├── AppStore.swift                  # JSON 持久化 / 统计 / CSV
│   ├── SettingsView.swift              # 设置
│   └── BleScanView.swift               # 蓝牙近场检测（CoreBluetooth）
├── Resources/
│   ├── Info.plist
│   └── Assets.xcassets/AppIcon.appiconset
├── PocketCarControl.entitlements        # full（platform-application + no-sandbox）
├── PocketCarControl.minimal.entitlements # 最小权限（默认）
├── Scripts/build_tipa.sh               # macOS 本机一键编译打包
└── .github/workflows/build-tipa.yml    # GitHub Actions 云端出 .ipa
```

## 怎么得到 .ipa

### 方式 A：GitHub Actions 云端构建（没有 Mac 也能用）

1. 把 `PocketCarControl-iOS/` 打成 `PocketCarControl-iOS-src.zip` 推到 GitHub 仓库 `main`。
2. 仓库 → **Actions** → `build-tipa` → **Run workflow**。
3. 完成后在该次运行页底部 **Artifacts** 下载 `PocketCarControl-iOS-tipa`，解压得
   `PocketCarControl.tipa` / `PocketCarControl.ipa`。
4. 传到 iPhone，用 **TrollStore** 打开安装。

### 方式 B：任意一台 Mac 本机构建

```bash
brew install xcodegen ldid-procursus
cd PocketCarControl-iOS
bash Scripts/build_tipa.sh
# 产物: build/PocketCarControl.tipa 和 build/PocketCarControl.ipa
```

若首次安装后启动异常，试 `ENT_MODE=full bash Scripts/build_tipa.sh`（或保持默认 minimal）。

## 安装到 iPhone（TrollStore / 巨魔）

1. 系统 iOS 16（支持 TrollStore 的版本）。
2. 把 `PocketCarControl.ipa` 传到手机，TrollStore 里点开 → **Install**。
3. 首次打开会请求蓝牙（可选，用「蓝牙近场检测」才需要）。

## 说明

- Bundle ID：`com.yg.pocketcarcontrol`；版本 1.0.0 (1)；最低 iOS 16.0；仅 iPhone。
- 本移植版没有复制 Android 原版的 Java 代码，而是按原项目公开的功能/品牌资料用 SwiftUI 重写。
- 原项目许可证：Apache-2.0；原项目地址：https://github.com/zjs215/pocket-car-control
