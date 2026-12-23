# GROMACS Precompiled Binary (HIP / ROCm 7.14 / `gfx1030` / Ubuntu 24.04)

针对 **AMD Radeon RX 6900 XT (`gfx1030`, RDNA 2)** 与 **Ubuntu 24.04 (WSL2)** 环境编译并验证通过的 GROMACS（HIP 后端）预编译归档与依赖记录。

> **重要提示**：本归档仅打包了 `/usr/local/gromacs`，**不包含** `/opt/rocm` 运行时与系统动态库。恢复使用时需先在目标系统安装匹配版本的系统库与 ROCm 7.14 运行时（WSL2 下尤其不要混装旧版 `rocdxg-roct`）。

---

## 文件清单与作用

| 文件名 | 作用说明 |
| :--- | :--- |
| `gromacs-hip-gfx1030-ubuntu2404.tar.gz` | 预编译的 GROMACS 主程序压缩包，打包根目录为 `/usr/local/gromacs`（保留权限与软链接） |
| `gromacs-hip-gfx1030-ubuntu2404.tar.gz.sha256` | 主压缩包的 SHA-256 校验值，用于下载后校验文件完整性 |
| `gmx_version.txt` | `gmx --version` 完整输出，包含精确的 GROMACS 版本号、精度、SIMD 指令集、编译器与 CMake 构建选项 |
| `gmx_ldd.txt` | `ldd /usr/local/gromacs/bin/gmx` 输出，记录运行该二进制所需的所有动态共享库路径 |
| `gmx_apt_pkgs.txt` | 根据 `gmx_ldd.txt` 反查出的 Ubuntu `apt` 依赖包清单（用于新系统补齐基础库） |
| `rocm_pkgs.txt` | 构建与测试时已安装的 ROCm / WSL 包版本、`/opt/rocm/lib` 软链接状态及 `/etc/ld.so.conf*` 配置快照 |
| `README_restore.txt` | 精简版环境基线与实测最优 `mdrun` 启动参数备忘 |

---

## 预编译 GROMACS 属性

> 精确的 GROMACS 版本号、单/双精度、CPU SIMD 指令集及 CMake 参数请直接查阅本仓库中的 `gmx_version.txt`。

| 属性项 | 规格 / 配置 |
| :--- | :--- |
| **默认安装路径** | `/usr/local/gromacs`（建议解压至原路径以保持 `GMXRC` 与内置路径有效） |
| **构建操作系统** | Ubuntu 24.04 (`noble`) on WSL2 |
| **构建机 CPU** | AMD Ryzen 9 5950X（16 核 / 32 逻辑线程） |
| **GPU 加速后端** | `HIP` |
| **目标 GPU 架构** | `gfx1030`（AMD Radeon RX 6900 XT, RDNA 2；`largeRegisterPool: no`, `ECC: no`） |
| **GPU FFT 库** | `VkFFT internal (1.3.1)`（HIP 后端，`Multi-GPU FFT: none`） |
| **非键计算配置** | `NBNxM` `super-cluster 2x2x2 / cluster 8`（`cluster-pair splitting on`），`8x4` short-range kernels |
| **并行方式** | Thread-MPI（`-ntmpi`）+ OpenMP（`libgomp`，`-ntomp`） |
| **验证通过的 ROCm 栈** | `repo.radeon.com` (`26.13/noble`)：`amdrocm-runtime7.14` + `amdrocm-wsl7.14`（`7.14.0~pre3-29052710811`，内含 `librocdxg.so.1.1.0`） |
| **验证时的 Windows 驱动** | AMD Software: Adrenalin Edition `26.12.1`（Windows 显示驱动 `32.0.21045.35002`, `2026/12/10`） |

### 兼容性说明

* **操作系统**：在同为 Ubuntu 24.04 的环境中一般可直接复用；若迁移到其他大版本 Ubuntu，部分系统库版本号可能不兼容，可能需要补充对应库或重新编译。
* **显卡架构**：二进制针对 `gfx1030` 编译，通常不适用于 NVIDIA GPU 或其他不同架构的 AMD 显卡（如 RDNA 3 `gfx1100`）。
* **CPU 指令集**：编译于 Ryzen 9 5950X，若在指令集更老的 CPU 上运行可能触发 `Illegal instruction` 错误。
* **原生双系统 Ubuntu 24.04**：若在原生 Linux 中使用，无需安装 `amdrocm-wsl7.14`；通常只需安装对应的 `amdgpu` 内核驱动与接口兼容的原生 ROCm 7.14 运行时即可尝试复用（以 `ldd` 检查结果为准）。

---

## 下载与安装方法

### 1. 校验压缩包完整性

将本仓库文件（或从 Releases 下载的归档与校验文件）放在同一目录下执行：

```bash
sha256sum -c gromacs-hip-gfx1030-ubuntu2404.tar.gz.sha256
```

输出应包含：

```text
gromacs-hip-gfx1030-ubuntu2404.tar.gz: OK
```

### 2. 安装系统基础依赖与 ROCm 运行时

先参考 `gmx_apt_pkgs.txt` 安装非 ROCm 的系统动态库（建议先 `cat gmx_apt_pkgs.txt` 确认包名无冲突）：

```bash
sudo apt update
grep -vE "^(amdrocm|rocdxg|rocm|hip|hsa)" gmx_apt_pkgs.txt | xargs -r sudo apt install -y
```

然后根据场景安装 ROCm 7.14 运行时（具体包版本可对照 `rocm_pkgs.txt`）：

* **WSL2 Ubuntu 24.04**：配置好 AMD `repo.radeon.com`（`26.13/noble`）软件源后，安装配套的运行时与 WSL 支持库：

  ```bash
  sudo apt install -y amdrocm-runtime7.14 amdrocm-wsl7.14
  sudo ldconfig
  ```

  > **注意**：在本次测试的 `7.14.0~pre3` 环境中，额外安装的独立包 `rocdxg-roct`（`1.2.1`）曾与运行时/驱动不匹配导致核函数提交后卡死在 `AqlToPm4Thread` 与 `BusyWaitSignal`。请保持使用 `amdrocm-wsl7.14` 自带的 `librocdxg.so.1.1.0`，避免两者混装。

* **原生 Ubuntu 24.04**：按 AMD 官方文档安装原生 Linux `amdgpu` 驱动与 ROCm 7.14 运行时（不要安装 `amdrocm-wsl7.14`）。

### 3. 解压 GROMACS 至原路径

请解压到 `/usr/local/gromacs`（通过 `-C /` 还原）：

```bash
sudo tar -xzpf gromacs-hip-gfx1030-ubuntu2404.tar.gz -C /
sudo ldconfig
```

### 4. 配置环境变量

```bash
echo 'source /usr/local/gromacs/bin/GMXRC' >> ~/.bashrc
source ~/.bashrc
```

### 5. 验证安装状态

```bash
# 检查动态库是否全部解析成功
ldd /usr/local/gromacs/bin/gmx | grep "not found" || echo "动态库依赖完整"

# 检查 GROMACS 与 HIP 支持
gmx --version | head -n 25

# 检查 ROCm 是否正确识别 GPU
rocminfo | grep -E "Agent|Name:|Marketing Name:"
```

预期可看到 `GPU support: HIP` 以及 `gfx1030` / `AMD Radeon RX 6900 XT`。

---

## 运行建议与实测性能（WSL2）

### 推荐启动命令

在 Ryzen 9 5950X + RX 6900 XT 的 WSL2 环境下，以下参数组合表现最好（无需额外设置 `OMP_WAIT_POLICY=PASSIVE` 或 `HSA_ENABLE_SDMA=0`）：

```bash
gmx mdrun -v -s step7_production.tpr -deffnm step7_production_opt \
  -ntmpi 1 -ntomp 8 -pin off -nstlist 200 \
  -nb gpu -pme gpu -bonded gpu -update gpu
```

* **`-pin off` 是关键**：在 WSL2 下，`-pin on` 容易导致 OpenMP 自旋线程与 `librocdxg` 后台命令转译线程争抢核心，`Launch PP GPU ops.` 耗时显著升高；改为 `-pin off` 后性能提升最明显。
* **`-nstlist 200` 使用前提**：运行时会自动增大 `rlist` 缓冲半径（本次测试从 `1.209 nm` 扩至 `1.718 nm`）。若日志出现 `rlist` 接近半盒长等 `WARNING`，请移除 `-nstlist 200` 退回默认值。
* **全 GPU 卸载前提**：`.mdp` 中需使用兼容 `-update gpu` 的恒压器（例如 `pcoupl = C-rescale`）；若使用 `Parrinello-Rahman`，可将 `-update gpu` 改为 `-update auto`。

### 基准性能参考

测试体系：约 12.8 万原子（`dt = 0.002 ps`，`V-rescale`，半各向同性 `C-rescale`，`Lincs` `order=4 / iter=1`，均开启全 GPU 卸载与 PME 自动调优）。

| 启动配置 | 测速范围 | 速度 (`ns/day`) | `ms/step` | `Launch PP GPU ops.` | `Wait GPU state copy` |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `-pin on -ntomp 16`（默认 `nstlist=100`） | 186,000 步完整运行 | 66.099 | 2.614 | 40.4% | 47.4% |
| `-pin off -ntomp 8`（默认 `nstlist=100`） | 10,000 步（`-resetstep 7000`） | 111.372 | 1.552 | 7.0% | 77.8% |
| **`-pin off -ntomp 8 -nstlist 200`** | **10,000 步（`-resetstep 7000`）** | **114.859** | **1.504** | **6.4%** | **83.0%** |

*注：优化前任务管理器显示 `Compute 0` 约 `57%`、`Copy` 约 `12%`、`CPU` 约 `83%`（`62 °C`）；应用上述参数正式运行后，`Compute 0` 提升至约 `86%`、`Copy` 约 `19%`、`CPU` 降至约 `59%`，专用显存占用约 `1.5/16.0 GB`，GPU 温度约 `69 °C`。*

---

## 常见问题排查

1. **提示缺少 `libamdhip64.so.7` 或 `libhsa-runtime64.so.1`**
   检查 `/opt/rocm/lib` 软链接及动态库搜索路径是否存在（若此前卸载过 `rocdxg-roct`，可能连带移除了这两项）：

   ```bash
   ls -l /opt/rocm/lib /etc/alternatives/rocm-lib
   # 若 /opt/rocm/lib 缺失且 /etc/alternatives/rocm-lib 正常指向 /opt/rocm/core-7.14/lib：
   sudo ln -s /etc/alternatives/rocm-lib /opt/rocm/lib
   grep -rn "rocm" /etc/ld.so.conf /etc/ld.so.conf.d/ || echo "/opt/rocm/lib" | sudo tee /etc/ld.so.conf.d/rocm-lib.conf
   sudo ldconfig
   ```

2. **运行 GPU 程序或 `mdrun` 卡死无输出（CPU 占用偏高）**
   检查 `dpkg -l | grep -iE "rocdxg|amdrocm-wsl"`，确认未混装旧版 `rocdxg-roct`，且 `/opt/rocm/lib/librocdxg.so` 指向 `amdrocm-wsl7.14` 提供的 `librocdxg.so.1.1.0`。

3. **短测使用 `-nsteps 4000 -resethway` 报错 `PME tuning was still active`**
   做短步数基准对比时，可追加 `-notunepme`，或将步数拉长并使用 `-resetstep`（如 `-nsteps 10000 -resetstep 7000`）。

---

## 许可证与说明

GROMACS 本体遵循 GNU LGPL 协议，本仓库仅分发个人编译归档与环境记录文件，不附带官方技术支持，也不包含任何 AMD 专有驱动或闭源组件。
