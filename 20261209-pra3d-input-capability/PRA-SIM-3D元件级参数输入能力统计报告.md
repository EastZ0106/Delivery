# PRA-SIM 3D 元件级参数输入能力统计报告

> **统计基准**：当前工作区 `PRA-SIM` 最新源码状态（只读静态盘点，未改动主目录任何代码与配置）  
> **统计日期**：2026-12-09  
> **交付清单**：本报告（Markdown）、Excel 可读汇总表（CSV，UTF-8 BOM）、离线交互网页版报告（HTML）

---

## 一、核心结论摘要

针对系统级激光仿真中常见的 **11 类元件级输入参数**，逐行盘点 `PRA3D_main.m`、`run_pra3d_sim.m`、`PRA3D_config.m`、`+pra3d/` 全部源码及实际调用的根目录共用模块后，当前 `PRA-SIM 3D` 的原生能力格局如下：

| 能力分级 | 数量 | 包含的参数项 | 工程可用性判断 |
|---|---:|---|---|
| **直接支持（单元件级）** | **4 项** | 二维波前、光束整体指向变化、光斑质心变化、尺寸变化 | 可直接按单个访问面/元件配置；其中“光斑质心变化”和“尺寸变化”通过几何偏心/孔径/曲率实现，若需无损刚性平移或任意放大率算子则需中度扩展 |
| **部分支持（仅入口或全局）** | **2 项** | 整体退偏率、能量分布变化 | 可在种子光入口或全局增益层配置，尚未开放单元件级的任意二维透过率图或标量非相干退偏率；其中**元件级二维透过率屏合入难度低**，**非相干退偏率合入难度高** |
| **间接支持（需外部预处理换算）** | **3 项** | 元件的三维温度场、元件的三维应力场、元件的三维应变场 | 无原始 3D 物理体场接收口，但可将热/力/光弹效应离线投影为 3D 已实装的逐面 2D 共模 OPD、曲面几何或逐元件 2D 应力双折射（延迟量+快轴）后接入；内置投影前处理难度**中**，原生 3D 体传播联算难度**高** |
| **不支持** | **2 项** | 时域上的位置稳定性、时域上的指向稳定性 | 单次运行内元件位姿完全静态，输出仅保留积分边际，无逐时刻或跨发脉冲列稳定性链路；脉间独立慢漂移可用外层循环替代（**低**），脉内高频抖动合入难度**中**，连续多脉冲列合入难度**高** |

### 关键防踩坑发现（源码与文档/注释差异）

1. **二维应力双折射已实际生效（并非仅“预留”）**：`docs/PRA-SIM三维使用说明.md`（第 34 行）将 `c.pra.elements(k).opd_xy_nm` 与 `axis_xy_deg` 列为“预留”，实际源码 `+pra3d/transport.m`（L175-184、L217-275、L350-366）与 `+pra3d/apply_ops.m`（L50-61）已在 CPU/GPU 主链完整编译并施加 `jones2d` 算子，支持标量、函数句柄及 `{x_mm, y_mm, values}` 二维网格插值。
2. **三维背景折射率场尚未接通**：尽管 `PRA3D_config.m`（L118-120）配置了 `c.background.use_full_3d = true`，但 `run_pra3d_sim.m` 未载入背景场，且 `+pra3d/transport.m`（L31-33）遇到非空 `c.wave.index_field` 会直接报错 `pra3d:IndexField` 拒绝运行。
3. **外部二维入口光斑图已实际可用**：`PRA3D_config.m`（L36）注释将 `c.wave.seed_external_2d` 标为“预留”，实际 `+pra3d/seed.m`（L45-57、L74-81）已完整实现读取、线性插值与归一化。
4. **`auto` 模式无 GPU 时的精度边界**：当 `backend='auto'` 且 `precision='single'`、本机无可用 GPU 时，推进器回退为 `double`，但 `+pra3d/transport.m`（L22-26）仅在显式 `backend='cpu'` 时强制传输算子用 `double`，被动传播核可能先以 `single` 缓存。做严格双精度基准校验时，应显式指定 `backend='cpu'` 或 `precision='double'`。

---

## 二、11 项元件级参数输入能力汇总总表

> 说明：表内“接收/处理脚本”与“存储参数名”均以 **3D 主流程原生接收该原始物理量** 为准；对于需外部预处理换算的 3 项三维物理场，其原始体场在 3D 中无接收脚本（标为“无”），但在“作用层级 / 合入路径”中列明换算后的 3D 目标接口。

| 序号 | 参数名称 | 接收能力 | 作用层级 | 接收脚本名 | 处理脚本名 | 存储参数名 | 存储格式（类型/维度/单位/文件） | 存储精度（CPU / GPU / 采样） | 后续可否合入 | 合入难度 | 关键能力边界与合入路径摘要 |
|---:|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **二维波前** | 直接支持(单元件级) | 逐访问面分 R/T 支路；另有入口 OPD 与左窗片前薄相位面 | `PRA3D_config.m` (L33-36, L113-116, L135-177) | `+pra3d/compile_surface.m` (L14-191)<br>`+pra3d/transport.m` (L186-210)<br>`+pra3d/apply_ops.m` (L25-49)<br>`+pra3d/seed.m` (L16-19, L130-147) | 配置：`c.surfaces3d(k).extra_opd_R_xy_nm` / `extra_opd_T_xy_nm`；另有 `c.wave.input_opd_xy_nm`、`c.wave.loop_wavefront`<br>内部：`op.post_phase`<br>结果：`result.options.surfaces3d`、`result.seed.opd_xy_nm` | 类型：标量、可广播实数数组或函数句柄（**逐面支持 `@(u)` 或 `@(u,v)`；入口 `input_opd_xy_nm` 固定双参数调用，须为 `@(x,y)`**）<br>维度：叠加后为 `Nx×Ny`（`u: Nx×1`, `v: 1×Ny`）<br>单位：OPD `nm`、坐标 `mm`、相位 `rad`<br>文件：无原生文件加载器 | CPU：默认 `double`，重映射索引 `uint32`<br>GPU：推进屏/复场默认 `gpuArray(single)`（可选 `double`），累计回主机 `double`<br>采样：受相邻相位步长与 Nyquist 带宽保护 | 已支持 | **无需合入** | 同一物理面正反程不同访问编号须同步设置；外部不同网格测量图须先插值到足迹 `(u,v)` 或包装为插值函数句柄。 |
| 2 | **整体退偏率** | 部分支持(仅入口或全局) | 入口可设部分偏振（DoP）；元件级仅支持相干应力双折射，无标量非相干退偏率 | `PRA_config.m` (L37-40, L301-309)<br>`PRA3D_config.m` (L40-43) | `pra_wave_seed.m` (L28-33, L74-83)<br>`+pra3d/seed.m` (L74-83)<br>`+pra3d/transport.m` (L239-274)<br>`+pra3d/apply_ops.m` (L50-61)<br>`+pra3d/simulate_cpu.m` (L526-537)<br>`+pra3d/output_metrics.m` (L122-141) | 入口：`c.pra.polarization.input_stokes`<br>元件相关：`c.pra.surfaces(k).R_SP/T_SP/phase_*`、`c.pra.elements(k).opd_xy_nm/axis_xy_deg`<br>内部：`seed.modes(k).U`、`op.A/B/C/D`<br>结果：`result.metrics.polarization.dop`、`fluence_stokes_mJ_mm2` | 类型：入口为 4 元实数 Stokes 向量；无逐元件百分比或 Mueller 退偏矩阵<br>维度：入口 `1×4` `[S0,S1,S2,S3]`；局部 Jones 为 `Nx×Ny`<br>单位：无量纲（报告乘 100 为 `%`）<br>文件：无原生文件加载器 | CPU：`double`<br>GPU：复场 `gpuArray(single/double)`，计算 Stokes 时先转 `double` 累计<br>采样：按谱组与相干矩阵本征模拆分；确定性 Jones 算子对单点纯态保 DoP=1 | 较难直接合入 | **高** | 单一标量退偏率无法唯一确定 Mueller 通道；若引入真非相干退偏元件，需拆分跟踪非相干支路权重、重写共享增益耦合耗尽，并重审无串扰紧致存储与简并合并条件。 |
| 3 | **光束整体指向变化** | 直接支持(单元件级) | 逐访问面 XZ 物理法线转角、YZ 薄相位倾角或线性 OPD 坡度；另有入口主轴角 | `PRA3D_config.m` (L137-152)<br>`+pra3d/validate_config.m` (L121-134)<br>`PRA_config.m` (L25-32) | `+pra3d/transport.m` (L162-172, L283-298)<br>`pra_wave_surface.m` (L17-32)<br>`+pra3d/compile_surface.m` (L47-79)<br>`+pra3d/apply_ops.m` (L25-49)<br>`+pra3d/simulate_cpu.m` (L47-57)<br>`+pra3d/output_metrics.m` (L67-90) | 配置：`c.surfaces3d(k).tilt_xz_deg`、`tilt_yz_deg`、`extra_opd_R/T_xy_nm`<br>入口：`c.wave.input_theta_rad`<br>内部：`out.theta_rad`、`op.post_phase`、`detector_carrier_freq_x`<br>结果：`metrics.angle_x/y.centroid`、`output.angular_energy_mJ` | 类型：面倾角为实数标量；线性坡度可用 2D OPD 或句柄<br>维度：每面 2 标量；相位图 `Nx×Ny`<br>单位：面倾角 `deg`、入口角 `rad`、OPD `nm`、输出角 `mrad`<br>文件：无原生文件加载器 | CPU：`double`，索引 `uint32`<br>GPU：复场/屏 `gpuArray(single/double)`，角谱累计 `double`<br>采样：XZ 跟踪主光线；Y 通过包络相位进 2D 角谱，受相位步长与近轴角限约束 | 已支持 | **无需合入** | YZ 倾角为薄屏近似且不更新独立 Y 主光线；光阑面（`S` 型）因两侧等折射率，几何 Y 透射倾斜项系数为零，需改用线性 OPD。 |
| 4 | **光斑质心变化** | 直接支持(单元件级) | 逐访问面几何中心与孔径偏心；入口支持 X/Y 平移；无任意复场无损刚性平移算子 | `PRA3D_config.m` (L25-36, L137-159)<br>`PRA_config.m` (L25-30) | `+pra3d/transport.m` (L162-171)<br>`pra_wave_surface.m` (L12-30, L37-45)<br>`+pra3d/compile_surface.m` (L22-32)<br>`+pra3d/apply_ops.m` (L25-49)<br>`+pra3d/seed.m` (L45-68)<br>`+pra3d/output_metrics.m` (L26-52)<br>`pra_distribution_metrics.m` (L10-15) | 配置：`c.surfaces3d(k).x_mm`、`y_mm`、`z_mm`<br>入口：`c.wave.seed_y_center_mm`、`mapping_offset_mm`、`seed_external_2d`<br>内部：`g.footprint_mm`、`op.screen_s/p`、`op.ix1/ix2/wx1/wx2`<br>结果：`metrics.spot_x/y.centroid` | 类型：实数标量坐标（相对基准求差得变化量）<br>维度：每面 3 标量；裁剪在 `Nx×Ny`，X 有一维重映射<br>单位：`mm`<br>文件：无单面平移表文件加载器（入口 `rayOut.mat` 仅为源样本） | CPU：`double`，索引 `uint32`<br>GPU：屏/复场 `gpuArray(single/double)`，探测质心 `double`<br>采样：孔径按局部 `(u,v)` 判定；Y 网格不随面偏心重采样 | 已支持（注：若需无损纯刚性平移需合入） | **无需合入**（若加刚性平移算子：**中**） | 元件物理偏心已直接支持；但足够大且均匀的平片偏心不会移动光束。若需在指定面无损刚性横移复场 $(\Delta x, \Delta y)$，需在 `apply_ops` 新增带边界保护的频域相移算子（难度**中**）。 |
| 5 | **尺寸变化** | 直接支持(单元件级) | 逐访问面口径、面型、双轴曲率/弧矢或二次 OPD；入口可调缩放与半宽；无元件目标束宽/纯放大率输入 | `PRA3D_config.m` (L25-36, L137-152, L168-178)<br>`+pra3d/validate_config.m` (L123-184)<br>`PRA_config.m` (L25-30) | `+pra3d/compile_surface.m` (L22-64, L98-119)<br>`+pra3d/apply_ops.m` (L25-49)<br>`+pra3d/transport.m` (L217-235)<br>`+pra3d/seed.m` (L45-83)<br>`+pra3d/output_metrics.m` (L46-65)<br>`pra_peak_width.m` (L10-28) | 配置：`c.surfaces3d(k).aperture_shape`、`aperture_x/y_mm`、`aperture_edge_y_mm`、`surface_type`、`sag_x/y_mm`、`radius_x/y_mm`<br>入口：`mapping_scale`、`seed_y_half_width_mm`、`seed_y_order`<br>内部：`op.screen_s/p`、`op.post_phase`、`op.min_jac_x`<br>结果：`metrics.spot_size_x/y.width`、`spot_2d.effective_area_mm2` | 类型：口径/半径/弧矢为标量，面型与口径形状为字符串选项<br>维度：每面标量参数；场在 `Nx×Ny`<br>单位：口径/半径/弧矢/束宽 `mm`，`mapping_scale` 无量纲<br>文件：无原生文件加载器 | CPU：`double`，索引 `uint32`<br>GPU：复场/屏 `gpuArray(single/double)`，输出指标 `double`<br>采样：X 用通量守恒 Jacobian 重映射；Y 经口径与曲率相位衍射；默认 FW5% 束宽 | 已支持（注：若需纯横向放大率算子需合入） | **无需合入**（若加双轴放大率算子：**中**） | 几何口径截光与球/柱/环面焦度均已支持（注意设曲率时须选匹配 `surface_type`，`plane` 会被校验清零）。若需不改曲率直接指定双轴横向放大率，需新增双轴重采样与通量 Jacobian 算子（难度**中**）。 |
| 6 | **能量分布变化** | 部分支持(仅入口或全局) | 入口支持实测 2D 强度图；增益支持解析 X/Y 分布；单面仅支持均匀 `R_SP/T_SP` 及固定形状孔径，无任意逐面 `T(u,v)` 掩膜 | `PRA3D_config.m` (L25-36, L40-52, L137-152)<br>`PRA_config.m` (L199-215) | `+pra3d/seed.m` (L45-57, L74-83)<br>`pra_wave_surface.m` (L35-42)<br>`pra_surface_coefficients.m` (L9-23)<br>`+pra3d/compile_surface.m` (L80-95)<br>`+pra3d/apply_ops.m` (L25-49)<br>`+pra3d/gain_profile_2d.m` (L1-20)<br>`+pra3d/simulate_cpu.m` (L228-239, L354-382) | 入口：`c.wave.seed_y_profile`、`seed_external_2d.{x_mm,y_mm,intensity}`、`input_energy_mJ`<br>元件受限：`c.pra.surfaces(k).R_SP/T_SP`、`c.surfaces3d(k).aperture_*`<br>增益：`c.pra.gain.*`<br>内部：`density`、`op.screen_s/p`、`Q`、`g`<br>结果：`output.fluence_stokes_mJ_mm2` | 类型：入口为内存结构体 `{x_mm,y_mm,intensity}`；逐面镀膜为标量或 `[s p]`；增益为解析参数<br>维度：入口图 `M×N` 重采样至 `Nx×Ny`；通量 `Nx×Ny×4`<br>单位：坐标 `mm`、R/T 无量纲、通量 `mJ/mm²`、增益 `m⁻¹`<br>文件：2D 强度图无原生文件加载器 | CPU：`double`（入口图显式转 `double`）<br>GPU：振幅屏/波场 `gpuArray(single/double)`；增益与探测累计 `double`<br>采样：入口按 `(x,y)` 线性插值；单面不可向 `T_SP` 传入 2D 矩阵 | 可以合入 | **低**（被动透过率屏） | 只需在 `surfaces3d`、`validate_config`、`compile_surface` 增加逐面 2D 透过率/振幅图字段，按局部 `(u,v)` 采样开方后乘入现有 `op.screen_s/p`，CPU/GPU 乘法通路完全现成（需检查 `R+T≤1`）。若需有源逐面饱和增益则涉及储能账本耦合，难度升至高。 |
| 7 | **时域上的位置稳定性** | 不支持 | 无时变位置轨迹、位移 RMS 或脉冲列漂移输入；也无逐时刻/逐发质心稳定性输出 | 无 | 无 | 无 | 无（输入类型、维度、单位、外部文件格式均无） | 无（CPU/GPU 均无对应时变存储与采样） | 可以合入 | **高**（分口径：脉间慢漂移 **低** / 脉内抖动 **中** / 连续脉冲列 **高**） | 当前元件位姿在单次运行内静态固定，探测端只存脉冲积分空间图，无 `X×Y×t` 或逐 `t` 质心。脉间独立慢漂移可外层循环调用（低）；脉内动态位移需按飞行时步更新屏/平移并累加逐时刻一阶矩（中）；完整跨发连续脉冲列（带时钟与储能延续）难度**高**。 |
| 8 | **时域上的指向稳定性** | 不支持 | 无逐面 $\theta_x(t), \theta_y(t)$ 指向轨迹或抖动统计输入；现有 `coherence_slices` 仅为零均值发散展宽，非指向漂移 | 无 | 无 | 无 | 无（输入类型、维度、单位、外部文件格式均无） | 无（CPU/GPU 均无对应时变存储与采样） | 可以合入 | **高**（分口径：脉间慢漂移 **低** / 脉内微倾角 **中** / 连续脉冲列 **高**） | 当前角谱跨全脉冲累加，无法恢复时序指向抖动；`coherence_realizations` 为独立重载平均而非脉冲列。脉间独立慢漂移可外层改静态倾角循环跑（低）；脉内小角度抖动可按到面时刻叠加动态线性 OPD 并记录逐时刻角质心（中）；完整连续脉冲列与跨发相关抖动难度**高**。 |
| 9 | **元件的三维温度场** | 间接支持(需外部预处理换算) | 无原始 $T(x,y,z)$ 体网格接收口与热求解器；可离线换算为逐面 2D 共模 OPD 或曲面参数后接入 | 无（原始温度体无原生接收脚本；换算后走 `extra_opd_R/T_xy_nm` 或曲面几何） | 无（原始温度体无原生处理脚本；`+pra3d/transport.m` L31-33 拒绝非空 `index_field`） | 无（原始温度体无存储字段；换算后落入 `c.surfaces3d(k).extra_opd_R/T_xy_nm` 或曲率/弧矢） | 原始体场：无（注：根目录 2D `load_refractive_index_field.m` 仅读 `x,y,z,n` CSV 且切为单层 XZ 面，未接入 3D） | 原始体场：无（换算后 2D OPD 在 CPU 为 `double`，GPU 默认 `single` 可设 `double`） | 可间接合入(需前置物理转换) | **中**（内置热光投影转 2D 薄屏：**中**；3D 体折射率步进/热传导联算：**高**） | 推荐先合入离线/前置热光投影模块：给定参考温度、$dn/dT$、热膨胀形变与光路，沿局域光线积分得到每面/支路的 2D 共模 OPD[nm] 接入现有界面。直接做 3D 体网格折射率分层步进与热传导耦合需改写传播内核，难度**高**。 |
| 10 | **元件的三维应力场** | 间接支持(需外部预处理换算) | 无原始 6 分量应力张量 $\sigma_{ij}(x,y,z)$ 接收口；但 3D 已原生实装元件级 2D 应力双折射（延迟量+快轴） | 无（原始应力体无原生接收脚本；换算后走 `PRA3D_config.m` L54-57 与 `PRA_config.m` L218-239） | 无（原始应力体无原生处理脚本；换算后的 2D 双折射由 `+pra3d/transport.m` L175-184, L217-275, L350-366 与 `+pra3d/apply_ops.m` L50-61 实际执行） | 无（原始应力体无存储字段；换算后落入 `c.pra.elements(k).opd_xy_nm`、`axis_xy_deg` 等，编译为 `op.A/B/C/D`） | 原始体场：无（换算后 2D 双折射支持标量、句柄或 `{x_mm,y_mm,values}` 网格结构体，单位 `nm`/`deg`） | 原始体场：无（换算后 `jones2d` 系数主机 `double`，GPU 推进默认 `gpuArray(single)` 可设 `double`） | 可间接合入(需前置物理转换) | **中**（内置光弹投影转 2D 双折射：**中**；逐层 3D 张量体传播/力学联算：**高**） | 现有 3D 元件级 `jones2d` 链路已跑通 `event` 与 `bulk` 两种模式；`bulk` 模式按实际材料路长与 `stress_reference_length_mm` 之比缩放 `opd_xy_nm`（须按参考厚度标定，不可直接填整程积分值导致二次缩放），`event` 模式每次遇面施加一次须防重复计数。若沿程快轴剧烈旋转导致非对易效应显著，需升级分层 3D 张量步进（**高**）。 |
| 11 | **元件的三维应变场** | 间接支持(需外部预处理换算) | 无原始 6 分量应变张量 $\varepsilon_{ij}(x,y,z)$ 或 3D 位移场接收口；可外部拆解为面形位移 + 共模 OPD + 2D 双折射后接入 | 无（原始应变体无原生接收脚本；换算后分别走 `c.surfaces3d(k)` 与 `c.pra.elements(k)`） | 无（原始应变体无原生处理脚本；换算后由 `+pra3d/compile_surface.m` 与 `+pra3d/transport.m` 的现有算子处理） | 无（原始应变体无存储字段；换算后落入面位姿/曲率/`extra_opd_R/T_xy_nm` 及元件 `opd_xy_nm`/`axis_xy_deg`） | 原始体场：无（换算后分别按面局部 `(u,v)` 与元件 `(X,Y)` 的 `Nx×Ny` 光学图接入，单位 `mm`/`nm`/`deg`） | 原始体场：无（换算后 CPU `double`，GPU 默认 `gpuArray(single)` 可设 `double`） | 可间接合入(需前置物理转换) | **中**（内置应变-位移-光弹投影：**中**；任意形变网格求交与 3D 应变体求解：**高**） | 仅有应变张量通常无法唯一还原刚体位移，需配合边界条件或有限元节点位移；外部拆解为几何/共模 OPD + 差分双折射时需做好 `(u,v)` 与 `(X,Y)` 配准且防重复计入形变。内置任意形变面求交与 3D 应变体传播难度**高**。 |

---

## 三、PRA-SIM 3D 底层架构与精度口径速查

理解以下四项底层约束，就能看清上述 11 项参数为何处于当前能力层级，以及后续合入的真实工程门槛：

1. **光场与偏振模型**：传播量为局部横截面上的双横向分量 **Jones 复包络** `[Nx, Ny, 2, K]`（s、p 两分量，无纵向电场分量）。入口 Stokes 相干矩阵在 `pra_wave_seed.m`（L28-33）被分解为至多 2 个非相干本征模；表面反射/透射和元件应力双折射均表现为确定性 2×2 Jones 算子（`surface3d`、`jones2d`），探测端按 Stokes/能量累加。
2. **空间网格与时间模型**：
   - 横向复场：`fast` 预设 `5632×704`（32×26 mm），`full` 预设 `6144×768`（32×28 mm）。
   - 三维共享增益储能：`gain_x_cells × gain_y_cells × nz`（`fast` 为 `512×64×4`，`full` 为 `1024×128×4`），该三维数组仅存储受激增益（单位 `m⁻¹`），不存温度或应力。
   - 时间轴：由增益段飞行时间决定步长 `dt_ns = mean(n)·(L/nz)/299.792458`；正功率步循环取 `coherence_slices` 个预编随机相位入口帧模拟多模角展宽；`coherence_realizations` 是从零储能重跑多次取平均，**没有跨发连续时钟和储能继承**。
3. **29 面表面表与 8 物理元件映射**：
   - 表面表 `c.surfaces3d(1..29)` 包含 18 个配置字段：`id`, `z_mm`, `x_mm`, `y_mm`, `tilt_xz_deg`, `tilt_yz_deg`, `aperture_shape`, `aperture_x_mm`, `aperture_y_mm`, `aperture_edge_y_mm`, `surface_type`, `sag_x_mm`, `sag_y_mm`, `radius_x_mm`, `radius_y_mm`, `type`, `extra_opd_R_xy_nm`, `extra_opd_T_xy_nm`。
   - 镀膜表 `c.pra.surfaces(1..29)` 另存 `interface_model`、`R_SP`、`T_SP`、`phase_R/T_rad`、`common_phase_R/T_rad`。
   - 元件表 `c.pra.elements(1..8)` 通过 `c.pra.surface_element` 映射到 29 个访问面（OC 基片、折叠反射镜、输入棱镜、扩束棱镜、左窗片、右窗片、回折棱镜、输出棱镜），承载应力双折射参数。
   - **重要**：同一物理光学面在光路往返中对应不同访问编号（如 OC 为 2/28，左窗片为 9/10/21/22），修改逐面参数时必须同步对应编号。
4. **数值精度分层与探测指标支路范围**：
   - 默认模式：`backend = 'gpu'`、`precision = 'single'`。复场与算子屏在显存中为 `gpuArray(single)`（每复数 8 字节），可切换为 `double`（16 字节）；**储能、能量账本、近场 Stokes 积分、远场角谱与时间波形累计始终保持 `double`**，最终 `gather` 回主机 `double`。
   - 显式 `backend = 'cpu'` 时，传输屏、核与推进场全流程 `double`，重映射索引为 `uint32`。
   - **探测支路口径**：输出报告中的二维近场光斑、远场角谱与偏振 DoP（如 `spot_x/y.centroid`、`angle_x/y.centroid`、`polarization.dop`）仅统计**环路放大出耦支路**；首遇 OC 的直出反射支路仅单独计入直出功率与能量（`direct_power_W`、`direct_energy_mJ`）。

---

## 四、11 项参数逐项核查明细与合入评估

### 1. 二维波前（直接支持 · 单元件级）
- **实装现状**：每个访问面在 `c.surfaces3d(k)` 中提供 `extra_opd_R_xy_nm`（反射支路）与 `extra_opd_T_xy_nm`（透射支路），在 `+pra3d/compile_surface.m`（L55-64）直接叠加到几何 OPD 上，经相位采样步长检查后转为 `op.post_phase` 施加（例如基准配置中第 29 面已通过 `@(u,v)` 函数句柄施加了等效 $R_x=35\text{ m}$ 的透射波前）。此外，入口有 `c.wave.input_opd_xy_nm`，左窗片前（9/22 号面）有专用的 `c.wave.loop_wavefront`。
- **使用注意点**：
  - 传入数值数组时，支持标量或可与 `Nx×Ny` 几何项广播的数值数组（与几何 OPD 叠加后校验为 `Nx×Ny`，且须已按实际入射足迹 `(u, v)` 排序）；对自带不同网格的测量图，更推荐使用匿名函数包装 `griddedInterpolant` 来插值采样。
  - **函数句柄签名区别**：逐面 `extra_opd_R/T_xy_nm` 同时兼容单参数 `@(u)` 与双参数 `@(u,v)`（`+pra3d/compile_surface.m` L57-58）；而入口 `c.wave.input_opd_xy_nm` 固定按双参数 `W(x,y)` 调用（`+pra3d/seed.m` L17），不可传入单参数句柄。
  - 生成配置 `c = PRA3D_config()` 后，若去改旧二维表 `c.pra.surfaces(k).extra_opd_*_nm` 不会生效（`compile_surface.m` L15-16 会将其清零），必须改 `c.surfaces3d(k).extra_opd_*_xy_nm`。
- **合入评估**：**已支持，无需合入**。若需提升易用性，可按需补一个统一的 `.mat`/结构体波前图读取助手（极低工作量）。

### 2. 整体退偏率（部分支持 · 仅入口或全局）
- **实装现状**：入口可通过 `c.pra.polarization.input_stokes = [S0 S1 S2 S3]` 设置任意部分偏振态（`pra_wave_seed.m` L28-33 分解为 2 个非相干本征模）。在元件层，已有确定性二维应力双折射（`c.pra.elements(k).opd_xy_nm`、`axis_xy_deg` -> `jones2d`）和各向异性镀膜（`R_SP/T_SP`、`phase_R/T_rad`）。
- **核心局限**：确定性 Jones 算子不会对单点纯偏振光产生本征退偏（局部 DoP 保持 1），仅能靠空间/光谱/多圈平均间接拉低全光斑积分 DoP；**不支持直接给某个光学元件输入“整体退偏率 = X%”或 Mueller 退偏矩阵**。
- **合入评估**：**较难直接合入，难度：高**。
  - 单一标量退偏率在物理上不能唯一确定 4×4 Mueller 通道（各向同性退偏 vs 轴对称退偏 vs 偏振散射行为不同）。
  - 工程上，每次经过非相干退偏元件都会拆分出新的互不相干偏振分支，必须在多圈反馈与共享增益饱和中同步追踪各支路能量与公共耗尽，并重审当前 `simulate_cpu.m` 中的单通道紧致存储和简并模式合并优化。

### 3. 光束整体指向变化（直接支持 · 单元件级）
- **实装现状**：逐访问面支持 `tilt_xz_deg`（进入 `arrive` 与 `pra_wave_surface.m` 真正重算主光线求交与偏折方向）、`tilt_yz_deg`（进入 `compile_surface.m` L55 以薄相位斜坡 $v\tan(\theta_{yz})$ 施加）以及 `extra_opd_R/T_xy_nm` 中的线性梯度项。入口另有 `c.wave.input_theta_rad`。探测端输出 `result.metrics.angle_x.centroid` 与 `angle_y.centroid`（单位 `mrad`）。
- **使用注意点**：YZ 倾角采用薄相位屏近似，不更新独立 Y 主光线，受网格相邻相位步长（`max_phase_step_rad`）与近轴角（`max_paraxial_angle_rad`）限制；等折射率光阑面（`type='S'`）的透射系数为零，须用线性 OPD 施加 Y 偏折。
- **合入评估**：**已支持，无需合入**。

### 4. 光斑质心变化（直接支持 · 单元件级，附口径说明）
- **实装现状**：每个访问面可直接设置三维中心坐标 `z_mm`、`x_mm`、`y_mm`，分别影响主光线求交点与局部通光孔径中心 $(u, v=q_y-y_{\text{mm}})$；入口可通过 `c.wave.seed_y_center_mm`、`c.wave.mapping_offset_mm` 或外部二维光斑图平移光束。输出为 `result.metrics.spot_x/y.centroid`（`mm`）。
- **双口径边界**：
  - **口径 A（元件物理偏心/光阑偏心引起光斑质心偏移）**：**已直接支持，无需合入**。但需注意若元件孔径远大于光斑且面型平坦均匀，移动元件中心本身不会带动光束平移。
  - **口径 B（在某元件处人为指定一个“无损刚性横移量 $(\Delta x, \Delta y)$”直接平移复场）**：**当前无原生算子**。
- **合入评估**：按物理偏心口径**无需合入**；若需新增口径 B 的无损刚性二维平移算子，可在 `+pra3d/apply_ops.m` 借助二维 FFT 线性相移实现并补充窗口边缘能量检查，**难度：中**。

### 5. 尺寸变化（直接支持 · 单元件级，附口径说明）
- **实装现状**：每个访问面可直接设置通光口径（`aperture_shape` 支持 `'rect'`/`'circle'`，后者当 $a_x \neq a_y$ 时实际为椭圆；`aperture_x_mm`、`aperture_y_mm`、`aperture_edge_y_mm`）以及面型与双轴焦度（`surface_type`: `'plane'`/`'sphere'`/`'cylinder_x'`/`'cylinder_y'`/`'toroid'`，配合 `radius_x/y_mm` 或 `sag_x/y_mm`，或二次 `extra_opd_R/T_xy_nm`），由 X 通量 Jacobian 重映射与 2D 角谱衍射共同决定输出光斑尺寸（默认 FW5%）。入口也可通过 `mapping_scale`、`seed_y_half_width_mm` 调整入射束宽。
- **双口径边界**：
  - **口径 A（元件口径截光或聚焦/扩束焦度引起的尺寸变化）**：**已直接支持，无需合入**（注意设置曲率时必须同步选择匹配的 `surface_type`，否则 `'plane'` 会在 `validate_config.m` L150-151 中把曲率清零）。
  - **口径 B（不改变波前曲率，直接给某元件指定横向放大率 $(M_x, M_y)$ 或“强制输出束宽变化 $\Delta D$”）**：**当前无原生算子**。
- **合入评估**：按物理口径/焦度口径**无需合入**；若需新增口径 B 的双轴纯缩放重采样算子（含能量守恒 Jacobian 与带宽防混叠保护），**难度：中**。

### 6. 能量分布变化（部分支持 · 仅入口或全局）
- **实装现状**：
  - 入口层已支持导入任意二维实测强度分布 `c.wave.seed_external_2d`（`seed_y_profile = 'external_2d'`，`+pra3d/seed.m` L45-57 负责非负校验、线性插值与面积归一化）。
  - 增益层支持 X/Y 独立解析分布（`flat_top`/`gaussian`/`uniform`，`+pra3d/gain_profile_2d.m`）。
  - **元件层受限**：单个光学表面在 `interface_model='coated'` 分支下仅支持均匀的偏振反射/透射常数 `c.pra.surfaces(k).R_SP/T_SP`（`fresnel` 分支按两侧折射率与局部入射角自动计算，而 `type='S'` 的光阑面跳过镀膜系数计算），配合固定几何形状孔径，**不支持输入空间变化的二维透过率/振幅衰减掩膜 $T(u, v)$**（例如局部镀膜损伤、污染黑斑、空间切趾片）。
- **非 3D 对照**：根目录 `pra_coupled_apply.m` 仅有逐面入射辐照统计（属于输出监测，非输入掩膜）。
- **合入评估**：**可以合入，难度：低**（针对被动静态衰减/透过率屏）。
  - **合入路径**：在 `c.surfaces3d(k)` 扩展 `extra_T_R_xy` / `extra_T_T_xy`（支持函数句柄或 `{u_mm, v_mm, values}` 结构体），在 `validate_config.m` 检查 $[0, 1]$ 与 $R+T \le 1$ 物理约束，在 `+pra3d/compile_surface.m` L80-95 采样开方后直接乘入现有 `op.screen_s` / `op.screen_p`。下游 `apply_ops.m` 的 CPU/GPU 乘法与能量账本完全现成，无需动求解器内核。
  - 注：若要支持任意非解析、逐面或体分布的**有源饱和增益图**，则需改造储能网格与泵浦注入，难度上升为高。

### 7. 时域上的位置稳定性（不支持）
- **实装现状**：3D 引擎中所有元件位置与入口光斑中心在单次运行期间严格静态固定；`pra_tis_seed.m` 仅读取一维时间-功率包络；探测输出 `fluence_stokes_mJ_mm2` 是**沿时间积分**得到的二维空间通量分布（`Nx×Ny×4`），`time_stokes_W` 是**沿空间积分**得到的一维瞬时时间波形（`Nt×4`），两者均**不保存 `X×Y×t` 或逐时刻质心轨迹**；多实现（`coherence_realizations`）仅做独立重算平均且只单列各实现总能量与 TIS，不是带时间戳的连续脉冲列。
- **非 3D 对照**：二维 `pra_coupled_simulate.m` 曾输出 `stokes_W_mm`（`X×t×4`），允许后处理提取单发内 X 质心随时间演变，但同样不支持元件时变移动，且该数组在 3D 因显存/内存爆炸未被保留。
- **合入评估**：**可以合入，综合难度：高**（按物理口径明确分三档）：
  1. **脉间独立慢漂移（难度：低）**：假设单脉冲内（几十 ns）机械位姿不变、各发独立，可用外层脚本按统计分布（如高斯 RMS 或实测序列）逐发改静态位姿循环调用 `run_pra3d_sim`，汇总各发输出质心离散度。
  2. **单脉冲内高频微抖动（难度：中）**：把元件位移轨迹插值到飞行时间步 `dt_ns`，在薄屏近似下动态平移掩膜或复场，并在 `simulate_cpu.m` 的 `detect` 阶段同步累加逐时刻的能量与 X/Y 一阶矩。
  3. **完整连续多脉冲序列（难度：高）**：需建立跨发统一时钟、引入热/增益/储能状态延续与相关抖动随机过程、扩展逐发诊断输出。

### 8. 时域上的指向稳定性（不支持）
- **实装现状**：无逐面或入口的 $\theta_x(t), \theta_y(t)$ 时变角度输入，也无逐时刻/逐发指向角抖动输出。需要特别避免误解：`PRA3D_config.m` 中的 `coherence_slices`（80 或 52 切片）是在脉内循环切换**零均值随机相位切片**以模拟多模发散角展宽（`+pra3d/seed.m` L150-241），其平均指向并未按指定时间轨迹漂移。
- **合入评估**：**可以合入，综合难度：高**（同样分三档）：
  1. **脉间独立慢漂移（难度：低）**：外层脚本逐发调整静态 `tilt_xz_deg`/`tilt_yz_deg` 批量跑并统计输出 `angle_x/y.centroid` 的 RMS/PV。
  2. **单脉冲内微角度抖动（难度：中）**：小角度下在静态面算子旁按到达时刻实时乘以动态线性相位斜坡（CPU/GPU 通用），在探测端同步记录逐时刻角谱一阶矩；若涉及大角度动态重定向，则需实时更新光路延时与载波。
  3. **完整连续多脉冲列（难度：高）**：同第 7 项，需跨发时钟、状态延续与逐发角质心序列统计。

### 9. 元件的三维温度场（间接支持 · 需外部预处理换算）
- **实装现状**：3D 主流程**不接收**原始 $T(x,y,z)$ 体网格文件，无材料 $dn/dT$ 或热传导模块；材料折射率仅由 `pra_caf2_index.m` 按波长求均匀标量；三维数组 `g` 仅存增益。根目录虽有 `load_refractive_index_field.m`（读 `x,y,z,n` 四列 CSV）和 `propagate_refractive_index_field.m`，但仅用于 2D XZ 切片光追，且在 3D `+pra3d/transport.m`（L31-33）被明确报错拦截。
- **现有间接通道**：外部工具可将 $T(x,y,z)$ 沿局部光路积分成热光程差 $\Delta \text{OPD}(u,v)=\int \frac{dn}{dT}\Delta T\,ds$，合并表面热膨胀变形后，以 2D 共模波前形式输入 `c.surfaces3d(k).extra_opd_R/T_xy_nm`（或若为纯球面/柱面变形，调整面曲率半径）。
- **合入评估**：**可间接合入，内置投影前处理难度：中；完整 3D 体传播/热传导联算难度：高**。
  - **推荐路线（中）**：开发独立前置模块，读取标准 3D 温度场（如 COMSOL/ANSYS 导出的 CSV/MAT）+ 材料热光系数 + 元件几何坐标，自动完成光路投影积分，生成各访问面 `extra_opd_R/T_xy_nm` 写入 `PRA3D_config`；注意区分几何形变与相位屏，严禁重复计入。
  - **深度路线（高）**：放开 `transport.m` 对非均匀介质的限制，在材料段内实现 3D 折射率体网格的分步角谱/分步傅里叶传播（Split-Step），甚至联立瞬态热传导方程。

### 10. 元件的三维应力场（间接支持 · 需外部预处理换算）
- **实装现状**：3D 主流程**不接收**原始 6 分量应力张量 $\sigma_{ij}(x,y,z)$。但极为利好的是，**3D 已经完整实装并验证了元件级二维应力双折射接口**：`c.pra.elements(k).opd_xy_nm`（延迟量，`nm`）与 `axis_xy_deg`（快轴角，`deg`），在 `+pra3d/transport.m`（L350-366）原生支持 `{x_mm, y_mm, values}` 结构化网格线性插值，并按 `event`（单次事件）或 `bulk`（按 `segment_step_mm` 沿材料路长分段 `J → FFT2D → J`）在 CPU/GPU 双后端通过 `jones2d` 施加。
- **现有间接通道**：外部按材料光弹张量、晶向（如 CaF₂ `<111>`/`<100>`）和光线传播方向将 3D 应力场投影为 2D 等效延迟量与快轴角，再按所选 `stress_mode` 的物理口径填入 `c.pra.elements(k).opd_xy_nm` 和 `axis_xy_deg`（各向同性平均折射率变化则以共模 OPD 走 `surfaces3d(k).extra_opd_*_xy_nm`）：
  - **透射元件默认 `bulk` 模式（关键防错口径）**：除折叠反射镜 S4（元件 2）外，其余 7 个透射元件默认均为 `bulk`。求解器在材料段内会按**实际材料路长 $L$ 与 `stress_reference_length_mm` 的比值**对 `opd_xy_nm` 做缩放（`+pra3d/transport.m` L217-236，`fraction = h / (2 * stress_reference_length_mm)`，全段累计倍率 $L / L_{\text{ref}}$）。因此，**切忌把已沿整段光路积分的总差分 OPD 直接填入默认 `stress_reference_length_mm=10 mm` 的 `opd_xy_nm`**（否则会造成延迟量被二次缩放且不报错）；正确做法是按参考路长 `stress_reference_length_mm` 折算为参考厚度延迟量，或将 `stress_reference_length_mm` 显式设为该元件单程实际材料路长。
  - **`event` 模式（折叠反射镜 S4 默认）**：每访问一次属于该元件的表面即施加一次完整 `opd_xy_nm`（`fraction = 1`，`+pra3d/transport.m` L175-184，不受 `stress_reference_length_mm` 缩放）。适合反射面事件或薄延迟器，配置多访问面元件时须注意避免同一物理延迟重复计数。
- **合入评估**：**可间接合入，内置光弹投影前处理难度：中；原生 3D 分层张量步进/力学联算难度：高**。
  - **关键物理前提**：若厚元件内部沿光程方向应力主轴剧烈旋转，多层线性延迟器不对易，简单平均轴角会失真，此时需将元件沿厚度切片成多片等效 Jones 矩阵串接（仍在 `transport.m` `bulk` 步进框架内可扩展，难度中高），或升级为完整 3D 张量体步进。

### 11. 元件的三维应变场（间接支持 · 需外部预处理换算）
- **实装现状**：3D 主流程**不接收**原始 6 分量应变张量 $\varepsilon_{ij}(x,y,z)$ 或 3D 节点位移场。且 `intersect_spherical_surface.m` 仅支持有限平面与球冠截面求交，无法直接对任意有限元变形曲面做光线求交。
- **现有间接通道**：外部结合结构力学边界条件（仅靠应变无法唯一反演刚体位移，通常需配合有限元输出的节点位移场），将光学后果一分为三：① 刚体位移/大尺度曲率写入 `z_mm/x_mm/y_mm`、`radius_x/y_mm`；② 残余面形误差与各向同性弹光光程写入 `extra_opd_R/T_xy_nm`；③ 各向异性弹光双折射写入 `c.pra.elements(k).opd_xy_nm` 与 `axis_xy_deg`（须同第 10 项遵守 `bulk` 参考路长标定或 `event` 防重复计数规则）。
- **合入评估**：**可间接合入，内置应变-位移-光弹投影前处理难度：中；任意形变网格求交与 3D 应变体求解难度：高**。
  - **关键风险**：面形（局部足迹 `(u,v)`）与元件体延迟（全局 `(X,Y)`）两套坐标须严格配准，且几何面形与相位屏不得重复计入同一表面位移。

---

## 五、后续合入建议路线图（按投入产出比排序）

如果下一步计划打通更多元件级输入以开展全链路系统敏感度研究，建议按以下三阶段推进：

| 阶段 | 建议合入项 | 难度 | 预期收益 | 核心改造点 |
|---|---|---:|---|---|
| **第一阶段（速赢）** | 1. 元件级二维透过率/振幅屏（能量分布）<br>2. 脉间慢漂移批处理封装（位置/指向稳定性）<br>3. 统一 `.mat`/CSV 2D 波前图加载助手 | **低** | 极小改动即可补齐“空间衰减分布”和“脉冲间慢漂移统计”两大高频工程场景 | 扩展 `surfaces3d` + `compile_surface.m` 乘入 `screen_s/p`；新增独立外层批跑统计脚本（不改核心物理引擎） |
| **第二阶段（核心增强）** | 1. 3D 热/力/应变 → 2D 光学效应前置投影工具链<br>2. 单脉冲内动态微抖动（位置/指向）+ 逐时刻质心记录<br>3. 可选无损刚性平移/双轴纯缩放算子 | **中** | 打通有限元（热/应力/应变）到 `PRA-SIM 3D` 的标准工程接口，并具备单发内高频抖动仿真能力 | 新增独立前置物理投影模块（输出标准 `extra_opd_*_xy_nm` 与 `opd_xy_nm/axis_xy_deg`）；扩展 `apply_ops.m` 与 `simulate_cpu.m` 的 `detect` 逐时刻一阶矩 |
| **第三阶段（架构升级）** | 1. 元件级非相干退偏率（Mueller/多支路混合）<br>2. 3D 折射率/双折射体场分步传播（Split-Step）<br>3. 连续多脉冲列（跨发时钟与热/储能延续） | **高** | 覆盖强非相干退偏、厚介质强热透镜与高重频热累积动态演化 | 重构光场多支路非相干追踪与增益耦合、放开 `transport.m` 均质背景限制、建立跨发状态机 |
