# meta-kernel-cache（本地 KMETA 仓库）

本仓库是 quantum_yocto 工程的内核配置元数据（KMETA）仓库，供 `kernel-yocto` class 使用。

## 基线与来源

- **基线**：官方 `yocto-kernel-cache` 的 `yocto-6.1` 分支
- **本地分支**：`quantum-6.1`（基于 `origin/yocto-6.1`，commit `826755ff35dab24d260ab00e34f84fcc63ce9b6b`）
- **来源**：完整 clone 自 `downloads/git2/git.yoctoproject.org.yocto-kernel-cache`（裸仓库）
- **声明**：已在 `.repo/manifests/quantum_yocto.xml` 中声明为 `quantum_layers/meta-kernel-cache` project，**尚未推送到 GitHub 远端**

选择完整 fork（而非差异叠加）的原因：官方 `ktypes/`、`features/`、`bsp/` 的 `include` 路径可以直接复用，避免多 KMETA 目录的搜索顺序不确定性。

## 自有差异

本次仅新增以下自有 BSP 入口：

```
bsp/quantum/qemuarm64/
├── qemuarm64.scc        # define KMACHINE quantum-qemuarm64 / KTYPE standard / KARCH arm64
├── qemuarm64.defconfig  # 基础配置（来自 meta-quantum recipes-kernel/linux/configs/quantum_qemu_defconfig）
└── external_config.cfg  # 增量配置（来自 configs/external_config）
```

后续需要新增其他板型或内核类型时，在本仓库 `bsp/quantum/<machine>/` 下按官方 `.scc` 规范新增，不要直接修改官方 `bsp/qemuarm64/` 等目录。

## 关键约定

- `KMACHINE = "quantum-qemuarm64"`：自有 BSP 的唯一标识，避免与官方 `qemuarm64` BSP 冲突；Yocto 的 `MACHINE` 仍为 `qemuarm64`。
- 基础配置与增量配置分离：`qemuarm64.defconfig` 是 base，`external_config.cfg` 是 fragment，由 `qemuarm64.scc` 通过 `kconf hardware` 引入。
- 本仓库由 `repo` 管理（见 manifest），修改走正常 git commit；推送远端前不要执行 `repo sync` 覆盖本地分支。
