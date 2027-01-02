# 《余温》AFTERGLOW · 全身 3D 低多边形建模与骨骼动画规范（方案 2）

> 适用对象：3D 美术 / WorkBuddy / 建模与绑骨管线 ｜ 整理：[Antigravity]
> 依据 `docs/character-designs.md` 与 `prototype/index.html`（Three.js 3D 骨骼框架）制定。

---

## 一、现有模型诊断与定位分工

实测仓库中已有的 `assets/models/林夏-3D.glb`：
- **现状**：glTF 2.0，9,853 三角面，13.8 MB，仅包含腰部以上半身胸像，`skins: 0`（无骨骼），`animations: 0`（无动画）。
- **结论与分工**：
  1. **保留现有半身胸像**：直接用于 **FM 87.6 电台播报窗、NPC 对话框、图鉴 3D 检视**（建议后续将贴图压缩至 1024px，体积压到 ≤ 1.5 MB）。
  2. **大地图可动角色必须单独输出「全身 A-Pose 绑骨 GLB」**：遵循下方统一规范，保证 **8 位核心角色 + 空壳敌人共用同一套人形动作库**。

---

## 二、全身 3D 模型建模规范

| 项目 | 规范要求 |
|---|---|
| **格式** | `.glb`（glTF 2.0 二进制，单文件内嵌贴图） |
| **姿态** | **标准全身 A-Pose**（双臂自然下垂约 45°，双脚略分开、脚底平贴 `Y = 0` 地面） |
| **朝向与单位** | 面向 **`+Z`**，头顶朝 **`+Y`**；单位为米（**1 单位 = 1 米**），成人身高 **`1.72m – 1.80m`** |
| **面数预算** | 核心角色 **`1,800 – 3,200` 三角面**；普通空壳 **`1,200 – 2,200` 三角面** |
| **着色风格** | 硬边低多边形（Flat / Low-Poly Faceted）或带轻微法线硬边，与 `assets/characters/lowpoly/` 视觉一致 |
| **材质与贴图** | 单材质球 PBR（`BaseColor` + 可选 `Roughness` + 可选 `Emissive` 用于辉石青蓝 `#5ec7d6` / 提灯暖橙 `#dfa45b`）；贴图尺寸 `512×512` 或 `1024×1024`（WebP/JPEG 压缩），单个 `.glb` 目标体积 **≤ 1.2 MB** |
| **手持道具分离** | 武器/收音机/锄头/白旗不要与手掌网格焊死，单独导出到 `assets/models/props/`，在引擎中挂接到 `RightHand` / `LeftHand` 骨骼插槽 |

---

## 三、统一骨骼命名规范（Mixamo / glTF Humanoid 兼容）

为了实现 **“一套动作库驱动所有角色”**，导出骨骼必须遵循以下层级与命名（可直接用 Mixamo / Blender Rigify / AccuRIG 自动绑定后导出）：

```text
Hips (根骨骼，位于骨盆)
├── Spine
│   └── Spine1 (胸腔)
│       ├── Neck
│       │   └── Head
│       ├── LeftShoulder -> LeftArm -> LeftForeArm -> LeftHand
│       └── RightShoulder -> RightArm -> RightForeArm -> RightHand
├── LeftUpLeg -> LeftLeg -> LeftFoot -> LeftToeBase
└── RightUpLeg -> RightLeg -> RightFoot -> RightToeBase
```

---

## 四、基础动作库清单（M0–M1 必备）

动作片段命名统一使用英文小写，支持 Three.js `AnimationMixer` 与 Godot 4 `AnimationPlayer` 自动识别：

| 动画名 | 类型 | 时长建议 | 用途 |
|---|---|---|---|
| `idle` | 循环 | 2.0–3.0s | 站立呼吸、警惕环顾 |
| `walk` | 循环 | 0.9–1.0s | 正常行走（中速、中噪音） |
| `run` | 循环 | 0.6–0.7s | 奔跑冲刺（前倾、大噪音） |
| `sneak` | 循环 | 1.1–1.2s | 压低重心潜行（低噪音） |
| `melee_swing` | 单次 | 0.45–0.55s | 钉板球棒/近战武器挥击 |
| `interact` | 单次 | 0.8–1.0s | 蹲下搜刮 / 点火 / 撬锁 |
| `hit` | 单次 | 0.35s | 受击硬直 |
| `death` | 单次 | 1.2s | 倒地死亡（触发继承者界面） |

> 空壳敌人复用同一套骨架，只需额外制作 2 个动作：`hollow_shamble`（拖步蹒跚）、`hollow_lunge`（扑击抓挠）。

---

## 五、目录与命名约定

```text
assets/models/
├── 林夏-3D.glb                        # 现有半身胸像（保留作电台/对话 3D 头像）
├── characters/
│   ├── lin_xia_rigged.glb             # 林夏全身 A-Pose 绑骨模型
│   ├── chen_jin_rigged.glb            # 陈烬全身 A-Pose 绑骨模型
│   ├── zhao_he_rigged.glb             # 赵禾全身 A-Pose 绑骨模型
│   └── hollow_base_rigged.glb         # 空壳基础全身绑骨模型
└── props/
    ├── nailed_bat.glb                 # 钉板球棒（挂接 RightHand）
    ├── lantern.glb                    # 暖橙提灯（挂接 LeftHand）
    └── handcrank_radio.glb            # 手摇收音机
```

> 只要按本规范导出 `.glb`，即可直接在 `prototype/index.html` 中点击右上角 **「📂 加载绑骨 GLB」** 实时替换当前 3D 骨骼角色并播放走路/奔跑/挥击动作。

---

*规范 v1.0 · 作者 GG [Antigravity]*
