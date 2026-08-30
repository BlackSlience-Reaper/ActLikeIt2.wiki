# 如何依赖 ActLikeIt2 并注册到指定 Fork

当你的 Mod 已经提供 `YourAct : ActModel` 时，接入需要完成编译引用、运行依赖和注册三部分。Fork 所属幕由 `ActRegistrationOptions.ActNumber` 决定。

## 1. 添加编译引用

直接引用 Steam 创意工坊安装的 `ActLikeIt2.dll`，在 `.csproj` 中加入：

```xml
<ItemGroup>
  <Reference Include="ActLikeIt2">
    <HintPath>...steamapps\workshop\content\2868840\3788402582\ActLikeIt2.dll</HintPath>
    <Private>false</Private>
  </Reference>
</ItemGroup>
```

`2868840` 是 Slay the Spire 2 的 Steam App ID，`3788402582` 是 ActLikeIt2 的创意工坊条目 ID。

Steam 库位于其他磁盘时，只需替换路径开头的 Steam 库目录。

`Private=false` 让该 DLL 只作为编译接口使用，发布包不会重复携带 ActLikeIt2.dll，游戏会直接加载创意工坊安装的框架 DLL。

## 2. 声明运行依赖

在 Mod 清单的 `dependencies` 数组中加入：

```json
{
  "dependencies": [
    { "id": "ActLikeIt2", "min_version": "0.1.7" }
  ]
}
```

加载器会先加载 ActLikeIt2，并在框架缺失或版本过低时报告依赖错误。

## 3. 选择目标 Fork

`ActNumber` 从 1 开始，`ActModel.Index` 从 0 开始，两者必须满足 `ActNumber == YourAct.Index + 1`。

| `ActNumber` | `YourAct.Index` | 出现位置 |
| --- | --- | --- |
| `1` | `0` | 进入第 1 幕时的 Fork |
| `2` | `1` | 进入第 2 幕时的 Fork |
| `3` | `2` | 进入第 3 幕时的 Fork |
| `4` | `3` | 第 3 幕结束后的第 4 幕 Fork，并带有直接胜利选项 |
| `5` 及以上 | `ActNumber - 1` | 对应扩展幕的 Fork，并带有直接胜利选项 |

第 1 至第 3 幕只有一个候选项时直接进入该幕；同一槽位同时存在原版幕和已注册自定义幕时显示 Fork。第 4 幕及后续幕只要存在已注册候选项就显示 Fork。

## 4. 在 Mod 初始化器中注册

在 Mod 初始化器中加入一行注册代码，把 `YourAct` 替换成你的 Act 类型，把 `4` 替换成目标幕数：

```csharp
using ActLikeIt2;
using MegaCrit.Sts2.Core.Modding;

namespace YourMod;

[ModInitializer(nameof(Initialize))]
public static class ModEntry
{
    public static void Initialize()
    {
        ActRegistry.Register<YourAct>(actNumber: 4);
    }
}
```

ActLikeIt2 会先保存 `YourAct` 类型与目标幕配置，并在 `ModelDb.InitIds` 完成后解析规范模型实例。**已有初始化器时，把这一行加入现有 `Initialize()` 即可。**

## 5. 添加 Fork 标题与说明

`ActModel.Title` 读取 `acts.json` 中的标题。下面的本地化条目分别放入你的 `localization/zhs/acts.json` 和英文回退文件 `localization/eng/acts.json`；`YOUR_ACT` 应与 `YourAct.Id.Entry` 对应：

```json
{
  "YOUR_ACT.title": "你的第四幕",
  "YOUR_ACT.choiceDescription": "选择后会进入这个自定义幕。"
}
```

需要显示独立说明时，使用完整注册配置：

```csharp
using ActLikeIt2;
using MegaCrit.Sts2.Core.Localization;

ActRegistry.Register<YourAct>(new ActRegistrationOptions
{
    ActNumber = 4,
    OptionDescription = new LocString("acts", "YOUR_ACT.choiceDescription")
});
```

6. 按运行状态控制候选项

`IsAvailable` 决定当前存档能否看到这个候选项。判断逻辑应只读取所有玩家一致的 `IRunState` 数据：

```csharp
ActRegistry.Register<YourAct>(new ActRegistrationOptions
{
    ActNumber = 4,
    IsAvailable = run => run.AscensionLevel >= 10,
    OptionDescription = new LocString("acts", "YOUR_ACT.choiceDescription"),
    ForcedBossOrder =
    [
        "YOUR_FIRST_BOSS_ENCOUNTER",
        "YOUR_FINAL_BOSS_ENCOUNTER"
    ]
});
```

### 把多个 Act 合并成一个 Fork 选项

给同一幕的多个注册项填写完全相同的非空 `SelectionGroupId`：

```csharp
ActRegistry.Register<YourFirstAct>(new ActRegistrationOptions
{
    ActNumber = 4,
    SelectionGroupId = "YourMod.Act4Alternatives",
    OptionDescription = new LocString(
        "acts",
        "YOUR_FIRST_ACT.choiceDescription")
});

ActRegistry.Register<YourSecondAct>(new ActRegistrationOptions
{
    ActNumber = 4,
    SelectionGroupId = "YourMod.Act4Alternatives",
    OptionDescription = new LocString(
        "acts",
        "YOUR_SECOND_ACT.choiceDescription")
});
```

`SelectionGroupId` 是稳定的内部标识，无需写入本地化文件。组内成员必须使用相同的 `ActNumber` 和完全相同的 `SelectionGroupId`；每个成员可以保留自己的 `OptionDescription`。ActLikeIt2 会先过滤当前不可用的成员，再使用 `runState.Rng.UpFront` 从剩余成员中预选一个，Fork 最终显示被选中 Act 的标题和说明。

日志会记录：

```text
[ActLikeIt2] [Fork] Pre-rolled group 'YourMod.Act4Alternatives' to 'YOUR_FIRST_ACT' from [YOUR_FIRST_ACT,YOUR_SECOND_ACT].
```

`CustomCreateMap` 可以返回完整 `ActMap`；返回 `null` 时继续使用标准地图生成。`ForcedBossOrder` 按 `ModelId.Entry` 指定多 Boss 顺序。

## BaseLib Mod

ActLikeIt2 会通过软兼容自动导入 BaseLib `CustomContentDictionary.CustomActs` 中的 `CustomActModel`，槽位优先读取 BaseLib 的 `ActNumber()`，缺少该扩展时使用 `ActModel.Index + 1`。需要 `OptionDescription`、`SelectionGroupId`、`IsAvailable`、自定义地图或固定 Boss 顺序时，可调用 `ActRegistry.Register<YourAct>(new ActRegistrationOptions { ... })` 补充完整配置。

## 说明

ActLikeIt2 负责修改 `RunState.Acts`、重新生成房间并调用正式 `EnterAct`。注册方负责内容模型和 `IsAvailable` 条件。

注意：注册方在相同转场中再次增删 `RunState.Acts`、拦截 `EnterAct` 或拦截 `EnterNextAct` 会破坏已选槽位。