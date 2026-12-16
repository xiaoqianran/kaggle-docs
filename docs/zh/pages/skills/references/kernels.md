<!-- kaggle-docs: machine-translated zh-CN from English source -->

# 内核 CLI 参考

使用 `kaggle kernels` 或别名 `kaggle k` 列出内核，检查输出文件，
初始化元数据，推送笔记本/脚本代码，拉取代码，下载输出，
检查运行状态、流日志、阅读讨论和删除内核。

## 先决条件

- 安装了 `kaggle` 软件包的 Python 3.11+。
- 用于推/拉/输出/状态/日志/删除的 Kaggle 凭据。
- 对于推流，准备`kernel-metadata.json`及其命名的代码文件。使用
  `kaggle kernels init -p <FOLDER>` 生成启动文件。

## 命令层次结构

```text
kaggle kernels (alias: kaggle k)
├── list
├── files
├── init
├── push | update
├── pull | get
├── output
├── status
├── logs
├── delete
└── topics {list, show}
```

使用 `get` 作为 `pull` 的别名，使用 `update` 作为 `push` 的别名。

对于 `files`、`pull`、`output`、`status` 和 `logs`，请使用 `owner/kernel-slug/3`
选择版本 3 或`owner/kernel-slug` 作为最新版本。使用
`delete` 和 `topics list` 的无版本句柄。

## `kaggle kernels list`

列出可用的内核。

**用途：**

```bash
kaggle kernels list [options]
```

**选项：**- `-m, --mine`：只有你的内核。
- `-p, --page <PAGE>`：页码。
- `--page-token <TOKEN>`：从上一页继续。
- `--page-size <SIZE>`：页面大小，默认20。
- `-s, --search <TERM>`：搜索文本。
- `--parent <KERNEL>`：父内核的子内核。
- `--competition <SLUG>`：比赛用的内核。
- `--dataset <OWNER/SLUG>`：数据集的内核。
- `--user <USER>`：用户的内核。
- `--language <LANG>`：`all`、`python`、`r`、`sqlite`、`julia`。
- `--kernel-type <TYPE>`：`all`、`script`、`notebook`。
- `--output-type <TYPE>`：`all`、`visualization`、`data`。
- `--sort-by <SORT>`：排序顺序。
- `-v, --csv`：打印 CSV。

**示例：**

```bash
kaggle kernels list
kaggle kernels list --user kaggle --language python --sort-by dateRun
kaggle k list -m -v
```

**目的：** 查找 `<owner>/<kernel-slug>` 格式的内核句柄。

## `kaggle kernels files`

列出内核的输出文件。

**用途：**

```bash
kaggle kernels files [KERNEL] [options]
```

**选项：**

- `--page-size <SIZE>`：页面大小。
- `--page-token <TOKEN>`：页面令牌。
- `-v, --csv`：打印 CSV。

**示例：**

```bash
kaggle kernels files kerneler/sqlite-global-default -v --page-size 1
```

**用途：** 下载之前检查生成的输出。

## `kaggle kernels init`

创建一个启动器 `kernel-metadata.json`。

**用途：**

```bash
kaggle kernels init [options]
```

**选项：**

- `-p, --path <FOLDER>`：将写入元数据的文件夹。

**示例：**

```bash
kaggle kernels init -p my-kernel
```

**用途：** 引导`kaggle kernels push`的本地元数据。

## `kaggle kernels push`

将代码推送到内核并运行它，或者在通过 `--no-run` 时保存版本而不运行。

**用途：**

```bash
kaggle kernels push [options]
```

**选项：**- `-p, --path <FOLDER>`：包含文件和`kernel-metadata.json`的文件夹。
- `-t, --timeout <SECONDS>`：限制运行时间，以 Kaggle 的最大值为界。
- `--accelerator <ACCELERATOR>`：内核运行的加速器类型（例如`NvidiaTeslaT4`适用于GPU T4 ×2，`TpuV5E8`适用于TPU v5e-8）。
- `--no-run`：保存新版本而不执行笔记本，相当于Web UI中的快速保存。

**示例：**

```bash
kaggle kernels push -p my-kernel --timeout 3600 --accelerator NvidiaTeslaT4
kaggle kernels update -p my-kernel
kaggle kernels push -p my-kernel --no-run
```

**目的：**上传本地笔记本/脚本代码并创建新的内核版本。

**注意：** 当您请求停用的加速器时，CLI 会发出警告。继续推
成功——服务器决定会话实际运行的内容。

- `NvidiaTeslaP100` 在默认 GPU (`NvidiaTeslaT4`) 上运行。
- `TpuV38` 和 `Tpu1VmV38` 在默认 TPU (`TpuV5E8`) 上运行。
- `TpuV232`和`TpuV2256`在CPU上运行，根本没有加速器。

## `kaggle kernels pull`

从内核中提取代码。

**用途：**

```bash
kaggle kernels pull [KERNEL] [options]
```

**选项：**

- `-p, --path <PATH>`：下载文件夹。
- `-w, --wp`：下载到当前工作路径。
- `-m, --metadata`：拉取时生成元数据。

**示例：**

```bash
kaggle kernels pull owner/kernel-slug -p pulled
kaggle kernels get owner/kernel-slug -w -m
kaggle k pull owner/kernel-slug/3 -w -m
```

**用途：** 从 Kaggle 检索笔记本/脚本源。

## `kaggle kernels output`

下载内核运行的输出，除非给出版本，否则是最新的输出。

**用途：**

```bash
kaggle kernels output [KERNEL] [options]
```

**选项：**- `-p, --path <PATH>`：下载文件夹。
- `-w, --wp`：下载到当前工作路径。
- `-o, --force`：强制下载。
- `-q, --quiet`：抑制进度输出。
- `--file-pattern <REGEX>`：仅下载匹配的输出文件。
- `--page-size <SIZE>`：每页输出文件。
- `--page-token <TOKEN>`：从一个输出页面下载。

**示例：**

```bash
kaggle kernels output owner/kernel-slug -p output
kaggle kernels output owner/kernel-slug/2 -p output
kaggle k output owner/kernel-slug --file-pattern ".*\\.png$"
```

**用途：** 检索生成的文件，例如提交、图像或已处理的文件
数据。

**注意：** 如果没有`--page-token`，输出下载会扫描可用页面，以便
`--file-pattern` 可以匹配首页以外的文件。

## `kaggle kernels status`

显示请求的内核运行的状态。

**用途：**

```bash
kaggle kernels status [KERNEL]
```

**选项：**

- 没有可见的选项。如果省略`[KERNEL]`，则本地`kernel-metadata.json`
  提供内核参考。

**示例：**

```bash
kaggle kernels status owner/kernel-slug/3
```

**用途：**检查所选运行是否已排队、正在运行、已完成或
出错了。

## `kaggle kernels logs`

打印内核运行保存的日志或流式传输实时日志。

**用途：**

```bash
kaggle kernels logs [KERNEL] [options]
```

**选项：**

- `-f, --follow`：从正在运行的会话流式传输实时日志。

**示例：**

```bash
kaggle kernels logs owner/kernel-slug
kaggle k logs owner/kernel-slug --follow
```

**用途：** 从 CLI 日志调试内核执行。

## `kaggle kernels delete`

删除整个内核。版本号被拒绝。

**用途：**

```bash
kaggle kernels delete <KERNEL> [options]
```

**选项：**

- `-y, --yes`：跳过确认。

**示例：**

```bash
kaggle kernels delete owner/kernel-slug -y
```

**目的：** 从 Kaggle 中删除内核。## `kaggle kernels topics list`

查找笔记本或脚本上的讨论。使用 `-s, --search` 过滤或选择
`--sort-by`（`hot`、`top`、`new`、`recent`、`active`、`relevance`）的排序顺序。

```bash
kaggle kernels topics list owner/kernel-slug --sort-by recent
kaggle k topics list owner/kernel-slug --search "baseline" --format json
```

## `kaggle kernels topics show`

通过数字主题 ID 读取主题及其评论，可以选择使用前缀
内核句柄。此处的尾随数字标识了讨论。

```bash
kaggle kernels topics show owner/kernel-slug/12345
kaggle k topics show 12345 --page-size 50
```

两个主题命令都接受 `--page-size` 和 `--page-token` 进行分页。