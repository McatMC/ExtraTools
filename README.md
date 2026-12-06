# ExtraTools · 天工开物维护版

本仓库 fork 自 [SlimefunGuguProject/ExtraTools](https://github.com/SlimefunGuguProject/ExtraTools)（原作者项目：[Alessio-Colombo/ExtraTools](https://github.com/Alessio-Colombo/ExtraTools)），基于上游 `8cc97da`。`tiangong` 分支是 MiaoMC「天工开物」服务器使用的版本，下方保留上游原有说明。

## 相对上游的改动

### 修复
- **铁锤破坏石质粘液科技方块时吞掉机器**：铁锤会把石头、圆石、安山岩、沙砾、泥土、下界岩等材质的方块改为掉落沙砾、沙子或粉末，并关闭原掉落，但没有排除粘液科技方块。材质属于这些类型的机器被铁锤破坏后只掉 1 个替换物，粘液科技随即移除方块数据，却因原掉落被关闭而不掉落机器本身，机器丢失。现在铁锤遇到带粘液科技方块数据的方块时不替换掉落，按粘液科技原有方式掉落机器。

## 验证
本版未附自动化测试。

## 构建
```sh
mvn clean package
```
依赖坐标沿用上游 `pom.xml`：`io.github.Slimefun:Slimefun4:RC-30`（provided）。

## 许可证
沿用上游 MIT 许可证，见 LICENSE。

---

> 以下为上游原 README。

# ExtraTools 额外工具

额外工具是一个 Slimefun4 附属插件，提供了一些有用的工具，尽管有些可能没有用，但这些工具一定能提升你的粘液科技游玩体验。

## 下载

[下载 ExtraTools](https://resources.guizhanss.com/plugin/ExtraTools)

## 内容

### 物品

- 铁锤 - 粉碎圆石、沙砾、泥土

### 机器

- 黄金转化器 - 可以将粘液科技的金顶转化为原版金锭，也可以反向转换;
- 电动堆肥机 - 堆肥机，但是电动的 (duh!);
- 圆石生成器 - 通电后可以自动生产圆石
- 蒸馏器 - 可以产盐与硫酸盐
- 混凝土搅拌机 - 可以将混凝土粉末变为混凝土，一次性可搅拌8个;
- 方块过筛机 - 可以将方块变为沙子
