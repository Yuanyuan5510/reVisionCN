![logo](assets/preview.png)

# V14 - 支持 Mindustry v160（简体中文）

本分支为 reVisionCN：基于上游 reVision 14.1（原目标 Mindustry v154）的简体中文版，目标游戏版本 **Mindustry v160**，编译目标 **Java 17**。

游戏内文本位于 [assets/bundles/bundle.properties](assets/bundles/bundle.properties)，仅提供简体中文。

内部 mod ID 仍为 `revision`，内容 ID 与原版一致，因此可直接读取原版 reVision 的旧存档；只有 mod 显示名改为 reVisionCN。

## 作者与许可

| 角色 | 作者 |
|---|---|
| 原作者（reVision） | Slava0135 |
| 简体中文版（reVisionCN） | Yecho |

与原作者一致采用 MIT 许可，详见 [LICENSE](LICENSE)。

## 编译完整版

需要 JDK 17 与 Android SDK（`build-tools` 中的 `d8`），把 `d8` 所在目录加入 PATH 后执行：

```bash
gradlew deploy
```

产物为 `build/libs/reVisionCN.jar`（同时包含桌面版与安卓版）。

## 新增内容

#### 黑客（Hacker）
* 俘获敌方单位

#### 煤炭液化器（Coal Liquefier）
* 将煤炭液化为石油

#### 多重钻头（Multi Drill）
* 在更大范围内同时开采多种资源

#### 收集器（Collector）
* 击杀单位以获取废料

#### 风力发电机（Wind Turbines）
* 原始发电机。发电效率取决于周围固体方块的数量

#### 雪球（Snowballs）
* 开采雪或冰雪方块即可获得。可作为粉碎炮的弹药，也能融化回水

#### 冷冻器（Freezer）
* 用水制造雪球

#### 加热器（Heater）
* 将雪球融化回水

#### 可建造的废料墙

#### 刮削器（Scraper）
* 用废料制成的小型钻头

#### 粉碎炮（Shredder）
* 用废料制成的小型炮塔，射速极快但精度很差

#### 筛沙机（Sieve）
* 处理沙子，产出废料

#### 过滤器（Filter）
* 净化污染水，产出钍

#### 污染水混合器（Tainter）
* 用孢子荚将水转化为污染水

#### 地刺（Thorns）
* 对踩在其上的所有单位造成伤害

#### 再生墙（reWall）
* 可自我修复的墙体，有两种尺寸
