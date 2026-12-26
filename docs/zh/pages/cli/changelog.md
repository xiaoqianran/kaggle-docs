<!-- kaggle-docs: machine-translated zh-CN from English source -->

变更日志
====

### 下一步

* 修复`kaggle kernels list`中的`--language`、`--kernel-type`和`--output-type`与`--search`一起使用时的问题。语言或输出类型不匹配，`--kernel-type notebook` 返回脚本。还在 `--output-type` 帮助和文档中列出 `visualization` 而不是 `visualizations`，后者从未被接受

### 2.2.6

* Use `--page-name` instead of `--name` in the competition creation walkthrough (`docs/competition_creation.md`)
* Make the "Permission 'kernels.get' was denied" error of `kaggle kernels status`, `output` and `logs` fit every notebook. It said the most likely cause was the benchmark leaderboard's `benchmark_task_slug`, which only applies to benchmark tasks.现在，它表示该 slug 要么不匹配笔记本，要么命名帐户可能看不到的笔记本，将内核显示为已解析（裸 slug 解析为配置的用户），并将发出请求的帐户命名为
* 当提交较多时，打印`kaggle competitions submissions`中的下一页标记。该命令使用了`--page-token`，但从未打印令牌，因此只能列出第一页，最多 200 个提交。使用 `-v` 或 `--format csv`/`json` 标记将转到 stderr，以便输出保持可解析
* 当 `kaggle kernels logs` 发现没有保存的日志时（例如，当会话排队或运行时），打印指向 `-f` 的 stderr 提示* 在`kaggle datasets download`期间显示`License(s):`下方的任何服务器提供的`download_notice`，将`dataset_version_number`转发到`ApiGetDatasetMetadataRequest`进行版本固定下载，并将`kagglesdk`提升到`>= 0.1.40`
* 修复`kaggle competitions pages`位置竞争参数解析（`pages <comp>`、`pages list <comp>`、`pages create/update/delete <comp> ...`）并修复 CLI 帮助文本中的杂散引号/双空格
* 强化数据集涵盖图像头解析和`kaggle datasets metadata --update`中的窄裁剪保护
* 当磁盘上已有另一个副本时，下载`kaggle datasets download`和`kaggle models instances versions download`中请求的版本，并在解析下载路径时解码URL编码的文件名
* 当数据集、内核和模型写入命令失败时退出非零
* 当拉入具有现有 `kernel-metadata.json` 的目录时，防止 `kaggle kernels pull` 覆盖另一个内核的本地代码文件
* 使用可操作的错误消息预先验证 `kaggle.json` 和 `access_token` (`KAGGLE_API_TOKEN`) 中的凭证格式，并重新提示无效的确认答案而不是取消
* 将 `kaggle kernels push` 限制为 Python (`python`) 并从文档中删除已删除的 R/Julia 推送选项； `datasets files` / `datasets download` 帮助中的文档 `owner/dataset-name/version-number`，修复论坛/竞赛主题文档示例，并刷新 Kaggle CLI 技能文档* Download the requested version in `kaggle kernels output <owner>/<kernel>/<version>` when the folder already holds a newer copy of an output file.它打印“跳过，发现最近修改的本地副本”并将文件保留在磁盘上，这可能是另一个版本的输出
* 在 Kaggle 配置目录的 `access_token_cache.json` 中缓存 `KGAT_` 访问令牌（来自 `~/.kaggle/access_token` 或 `KAGGLE_API_TOKEN`）的用户名，因此命令不再在每次运行时调用 `OAuthService/IntrospectToken`。 The cache is keyed by a SHA-256 hash of the token, so it never holds the token itself, and a replaced token is looked up again. 24 小时后、令牌过期或服务器通过 401 拒绝令牌时，条目将被删除
* 在每个平台上以 UTF-8 格式读取元数据文件（`dataset-metadata.json`、`kernel-metadata.json`、`model-metadata.json`...）和 `kaggle benchmarks tasks push` 任务文件，无论是否带有 BOM。 On Windows they were read in the ANSI code page, so non-ASCII text was garbled or the command failed with `UnicodeDecodeError`.另一种编码的文件现在会引发“<file>不是 UTF-8 编码，请将其重新保存为 UTF-8”* 将数据集封面图像和缩略图裁剪适合`kaggle datasets metadata --update`中的图像。它们始终是左上角的 560x280 像素和 x=140 处的 280x280 正方形，因此较大的图像仅显示其左上角。现在，每个裁剪都是其比例的最大居中矩形，对于 560x280 图像而言，该比例保持不变
* 将 `--trajectories` 添加到 `kaggle benchmarks tasks download` (`kaggle b t download <task> --trajectories`)，它将任务版本最新运行的代理轨迹及其 `runs.json` 清单下载到 `<output>/<task>/<version>/trajectories/` 中，并打印每个模型的试验次数。使用 `-v/--version` 选择版本并使用 `--no-extract` 保留拉链。 Requires `kagglesdk >= 0.1.39`
* 修复与 `python-dateutil` 4.0.0 或更高版本一起安装时，每个 `kaggle` 命令因 `ModuleNotFoundError: No module named 'six'` 失败的问题。 `kaggle.models.upload_file`在没有声明的情况下导入了`six`，仅通过`python-dateutil`获得，在4.0.0中删除了`six`
* 显示游戏竞技场排行榜`kaggle benchmarks leaderboard`中的每一列（`kaggle/game-arena`，`kaggle/chess-text`，`kaggle/poker-heads-up`，...）。他们的专栏共享一个空任务块，因此除了最后一个之外的所有专栏都塌陷为一个，并且标题分数从`--show`和`--download`删除
* 在确认或 API 访问之前验证`kaggle kernels delete`中的裸块，并在未配置用户名时要求明确的所有者* Reject kernel version numbers in `kaggle kernels delete`, including whitespace-only ones, to prevent unintentionally deleting an entire kernel when targeting a single version, and stop advertising a version in the `kernels delete` and `kernels topics list` help
* Clear stale CPU/GPU image pins when pushing a TPU notebook pulled from a CPU/GPU session
* Add `--public` to `kaggle competitions leaderboard`, which returns the public leaderboard from `--show`.一旦比赛结束，`--show`返回最终排行榜，`--download`返回公共排行榜，两者都没有说明是哪一个
* Fix `kaggle datasets create/version` (and other uploads) failing on Windows with `[Errno 2] No such file or directory` when the path uses forward slashes, such as `C:/data` from Git Bash: the resumable-upload state file name kept the `/` separators and pointed into sub-directories that do not exist

### 2.2.5

* Require `certifi >= 2026.10.19`, which drops the compromised emSign/eMudhra root CAs ([GHSA-6q48-6c7w-9gw2](https://github.com/certifi/python-certifi/security/advisories/GHSA-6q48-6c7w-9gw2)). `kaggle` only pulled in certifi through `requests`, which sets no minimum, so an existing install could keep a certifi that would accept a forged kaggle.com certificate and leak the user's API token to a man-in-the-middle
* 当 `<owner>/<kernel>/<version>` 中包含版本时，拒绝 `kaggle kernels delete` 中的内核版本号，而不是失败并显示 `ValueError`* 报告来自 `kaggle competitions submit` 的 404，并在 stderr 上提供特定于竞赛的提示，为代码提交命名笔记本和版本。该检查从未匹配 404，因此用户得到了通用的 `<owner>/<slug>` 提示
* 提交文件上传失败时，从`kaggle competitions submit`非零退出。它打印“无法提交比赛”并退出 0，因此脚本将失败的提交视为成功
* 在`kaggle quota`显示的`refreshAt`时间戳中包含UTC偏移量(`+00:00`)
* 建议使用`pipx`或`uv`安装，并在安装文档中添加针对`externally-managed-environment`错误的故障排除指南
* 通过与数据集和竞赛相同的下载路径将 `kaggle kernels output` 文件流式传输到磁盘，具有读取超时、大小检查以及在连接断开后恢复的功能。每个文件过去都会被整个读入内存，因此 512 MiB 的输出需要大约 1.2 GB 的 RAM，并且断开的连接会使命令失败并留下一个空文件
* 尊重`kaggle kernels pull`、`output`、`status`、`files`和`logs`的`<owner>/<kernel>/<version>`版本，之前为`pull`返回403，并为其他版本执行最新版本
* 在`--accelerator`帮助和内核文档中澄清`NvidiaTeslaT4`映射到GPU T4 x2和`TpuV5E8`映射到TPU v5e-8* Reject dataset version numbers in `kaggle datasets delete` to prevent unintentionally deleting an entire dataset when targeting a single version
* Show why a submission failed in `kaggle competitions submission <ref>`, which already comes back in the API response but was not displayed
* Honor `-k/--kernel` in `kaggle kernels pull`, which was ignored when the positional kernel argument was omitted, causing the CLI to fall back to the local `kernel-metadata.json` and pull a different kernel
* Refuse to write a `kaggle kernels output` file whose server-supplied name resolves outside the requested `--path` directory
* Add `--no-run` to `kaggle kernels push` to save a new version without executing the notebook, the equivalent of Quick Save in the web UI
* Honor `--unzip` when downloading a single file with `kaggle datasets download -f`, which extracts the file from the zip archive the server wraps large files in, and add `--unzip` to `kaggle competitions download`
* 修复代码竞赛提交中缺少 `--kernel`、`--version` 或 `--file` 时，`kaggle competitions submit` 中的误导性验证错误消息
* 使用`kaggle datasets download -f`或`kaggle competitions download -f`下载单个文件时保留请求的文件夹，而不是将其写入下载根目录
* 当请求的 slug 已在使用时，在 `kaggle datasets create` 错误消息中报告 `slug` 而不是 `title`* Prevent HTTP errors during resumed `Range` downloads from overwriting existing partial download files
* Check the HTTP status when downloading `kaggle kernels output` files so error responses are not saved as output files
* Add `kaggle competitions host-add <comp> -u <user>` to grant host access on a competition to a Kaggle user
* 建议针对 403/404/429/5xx API 错误采取下一步措施，将意外错误报告为错误而不是回溯（使用新的 `--debug` 标志），并在 `kaggle --help` 中列出常见示例
* Guard tar extraction in `kaggle models instances versions download --untar` against path traversal
* Store resumable upload state in a private per-user directory (`0700`) and verify directory ownership and permissions before use
* Add `kaggle benchmarks quota` to show Model Proxy (AI inference) spend quota, and bump `kagglesdk` to `>= 0.1.38`
* Honor `--untar` in `kaggle models instances versions download` when the archive is already cached locally
* Write kernel log files using UTF-8 in `kaggle kernels output` to avoid `UnicodeEncodeError` on Windows
* Exclude omitted `overview` and `usage` fields from the update mask when updating a model instance
* Add `kaggle competitions submission-download <id>` to download the submitted file for a single submission (requires `kagglesdk >= 0.1.36`)
* Add `deadline` (Competition Deadline) to the competition settings command and bump `kagglesdk` to `>= 0.1.36`* 当 `kaggle kernels push` 请求已停用的加速器（`NvidiaTeslaP100`、`TpuV38`、`Tpu1VmV38`、`TpuV232` 或 `TpuV2256`）时发出警告，因为服务器会在替代加速器上运行会话。从文档中删除已停用的形状
* 当文件上传失败时，中止数据集、模型版本和竞赛数据上传，而不是跳过失败的文件并创建部分上传
* Use GitHub alerts and fix the `LLMS_AVAILABLE` token reference in the benchmarks documentation
* Add unified `kaggle search` command across competitions, datasets, notebooks, models, users, and discussions
* Parse duration suffixes (`s`, `m`, `h`, `d`, `w`) in `kaggle auth print-access-token --expiration` instead of raising a `TypeError`
* Add `--wait`/`--poll-interval` to `kaggle competitions submit` to wait for scoring, and add `kaggle competitions submission <ref>` to look up a single submission's status and score
* 对于服务器返回的没有通过/失败或数字分数的任务结果，在 `kaggle benchmarks leaderboard` 中显示 `N/A` 而不是 `Fail`，该结果被报告为失败任务

### 2.2.4

* fix(benchmarks): support owner/task separator in benchmark commands (#1146)
* 壮举/竞赛提交限制 (#1144)
* add competitions solution create/status commands (#1141)
* fix(cli): prevent stale file corruption when resuming downloads (#1142)* 修复（cli）：修复数据集元数据更新中的协作者角色处理（#1138）
* 重构分页以使用协议 (#1137)
* 修复(cli): 重试 with_retry 中的瞬时连接错误 (#1132)
* 添加 Kaggle Secrets 文档 (#1131)
* 修复模型和所有者 slug 验证 (#1134)
* 在上传中实现ignore_patterns（组合）（#1130）
* 重构解析器装置（#1118）
* 修复（auth）：避免跳过程序导入的验证（#1117）
* 修复(cli): 零字节上传时可断点续传的起始偏移量 (#1113)
* 重构(cli)：在 dataset_status 中重用 _resolve_projection (#1116)
* 更新支持的型号列表 (#1115)
* 修复(cli): 处理主题显示中删除的评论 (#1114)
* 将排行榜子命令添加到 Kaggle 基准测试中 (#1112)
* feat(cli): 添加竞赛设置更新命令 (#1104)
* feat(cli): 添加比赛主机列表命令 (#1107)
* feat(cli): 添加竞赛设置获取命令 (#1103)
* feat(cli): 支持 --page-token 和 --page-size，保留 --page (#1098)
* feat(cli)：在比赛列表输出中公开 userRank (#1094)
* 修复(cli): 在 kernels_push 中使用 UTF-8 读取内核元数据和源文件 (#1093)* 修复使用无效凭据运行 kaggle 命令时崩溃的问题 (#1092)
* feat(cli): 添加比赛数据推送命令 (#1085)
* 修复（cli）：恢复 kernels_pull 中未知内核语言/类型的回退（#1091）
* 修复（auth）：优先考虑 OAuth 凭据而不是匿名后备（#1089）
* feat(cli): 添加竞赛页面更新命令 (#1083)
* 修复(cli): 停止将子命令 -v 视为版本标志 (#1082)
* 修复（cli）：honor --unzip 用于缓存数据集下载（#1086）
* feat(cli): 添加竞赛页面删除命令 (#1084)
* feat(cli)：添加竞赛初始化和创建命令(#1080)
* 文档(competitions)：为新主机命令添加competition_creation.md (#1081)
* feat(cli): 添加竞赛启动命令 (#1079)
* feat(cli): 添加竞赛页面创建命令 (#1078)
* 修复(cli): 取消模型删除后避免出现成功消息 (#1077)
* 修复(cli): 取消数据集删除后避免出现成功消息 (#1073)

### 2.2.3

*更新--format帮助文本以引用output_format.md (#1074)
* 使用版本示例更新内核拉取文档 (#1072)
* 重新组织测试并将 unit_tests.py 重命名为 backend_tests.py (#1071)* 添加对格式化投影的支持 (#1068)
* 重写 `kaggle kernels logs --follow` 以使用 SSE 日志流 (#999)
* 将 --format 选项添加到支持 --csv 的 CLI 命令中 (#1062)

### 2.2.2

* 澄清 LLMS_AVAILABLE 与基准文档中的完整模型集 (#1061)
* 添加内核主题命令 (#1056)
* 改进 kaggle CLI 中的基准测试任务错误消息 (#1057)
* 修复数据集元数据列/文件描述更新和文档 (#1055)
* 扩展 Kaggle CLI 技能参考 (#1054)
* 使用 CLI 源标记基准令牌请求以进行分析 (#1050)
* 将 machine_shape 添加到 kernels_initialize 元数据模板和文档 (#1048)
* 修复数据集、模型和基准主题列表的 403 (#1051)
* 修复 test_benchmarks_cli.py 断言 (#1049)
* 为内核输出文件添加分页下载 (#1046)
* 修复（测试）：解决 test_kernels_d_status 中的无限循环问题（#1043）

### 2.2.1

* 添加`kaggle competitions team-submissions`命令(#1036)
* 添加 `kaggle quota` 命令用于 GPU/TPU 加速器配额 (#1029)
* 支持说明符中可选的内核版本 (#1035)
* feat(benchmarks)：添加日志并下载源文件(#1019)
* 修复基准 CLI 错误处理和 UX 改进（#1024、#1026、#1028、#1030、#1032、#1037、#1039）* 修复 JSON 序列化和下载标签显示（#1038、#1040、#1042）
* 对 auth 文件设置适当的权限 (#1033)

### 2.2.0

* 添加测试运行工作流程
* 补丁讨论代码 (#1018)
* 修复（基准）：标准化提供者前缀和包含 @ 的模型… (#1016)
* 修复（基准测试）：选择不带 -m 的模型时处理 EOF (#1013)
* 修复（基准）：双层速率限制（#1014）
* 改进调试的小改动 (#1008)
* 壮举：添加用于浏览 Kaggle 讨论的论坛命令 (#993)
* 添加竞赛主题 CLI 命令 (#982)

### 2.1.2

* 更新kagglesdk版本

### 2.1.1

* 添加有关 kagglesdk 的说明 (#1000)
* 修复（benchmarks cli）：错误和附加功能（#997）
* 将提交参考添加到竞赛提交输出中（#989）
* 为 Benchmarks CLI 添加 Gemini Agent 技能 (#994)
*（Off Platform SDK）添加新模型（#991）
* 修复 (cli)：kaggle 基准测试任务 (#988)
* 更新 `kaggle b init` 以包含示例和参考 (#990)
* 更新 API 令牌页面 URL (#987)
*更新`b auth`和`b init`确认（#986）
* 启用并记录 OAuth 身份验证流程。 (#983)
* 为 JSON 输出添加 `--format` 标志到 `datasets status` (#972)

### 2.1.0* 添加`kaggle benchmarks init`命令(#981)
* 修复 mypy 类型检查 (#979)
* 壮举：实施 Kaggle 基准测试客户端 (#955)
* 更新 CICD CB 配置中的默认 Python 版本
* 列一个清单（#978）

### 2.0.2

* 添加`kaggle benchmarks auth`命令(#976)
* 创建 Cloud Build 脚本来运行 linter (#974)
* 添加 `kaggle kernels logs` CLI 命令 (#966)
* 修复（基准任务推送）：处理 403 (#971)
* 修复：尊重 HTTP 429 响应上的 Retry-After 标头 (#938) (#940)
* 将 kagglesdk 依赖版本更新为 0.1.19 (#970)
* 支持`dataset-cover-image.png`上传`datasets metadata --update` (#969)
* 添加用于模拟剧集和比赛页面的 CLI 命令 (#968)
* 功能（基准）：实现 Kaggle 客户端（推送/运行功能）(#960)

### 2.0.1

* 将 `--sandbox` 标志添加到 `kaggle competitions submit` 以用于沙箱提交（仅限竞赛主办方/管理员） (#932)
* 优化大数据集下载功能（#936，s/o katoue）
* 修复列出内核会话输出时的 403 和空文件处理（#951，s/o 4kaws）
* 支持通过`datasets metadata --update`更新更多类型的数据集元数据：
  * 预期更新频率，用户指定来源 (#958)
  * 数据集图像 (#959)

### 2.0.0

* 正式发布
* 将更多的“实例”改为“变体”* 更新集成测试授权说明的链接 (#926)
* 修复升级提示消息中的字符串格式 (#928) 感谢 PythonicVarun！

### 1.8.4

* 将`kaggle-api`重命名为`kaggle-cli`
* 允许多次验证 (#922)
* 添加 --acc 来设置加速器：kaggle kernels push ... (#907)
* 添加自动重试和恢复到 download_file (#905) 谢谢katoue！
* 恢复模型验证检查（#902）
* 在输出下载中添加文件模式匹配 (#901) 感谢 piotr-ginal！

### 1.8.3

* 添加包装部门 (#883)
* 添加针对服务器已知版本的版本检查 (#880)
* 修复编辑错误(#876)
* 使用 pypi 中的 kagglesdk (#875)
* 修复未设置 KAGGLE_API_TOKEN 时 Kaggle 访问令牌身份验证 KeyError (#874)

### 1.8.2

* 构建脚本的更改

### 1.8.1

* 修复下载大文件时内存耗尽的问题 (#869)
* 将 python-dateutil 添加到 pyproject.toml 依赖项 (#866)

### 1.8.0

* 修复断点续传错误 (#865)
* 修复数据集版本规范 (#862)
* 将 machine_shape 添加到 kaggle kernels pull 的元数据中 (#856)
* 为模型添加分页选项
* 添加提交的分页选项 (#832)
* 为列表命令添加分页选项 (#815)* 添加推/拉的规范别名 (#787)
* 添加镶木地板作为过滤器选项 (#786)
* 添加变体作为实例的 alt (#784)
* 启用（并重命名）同义词 i 和 v (#782)

### 1.7.5.0（未发布）

* 需要 Python 3.11。
* 添加内核执行类型 (#775)
* 输出 docker_image 作为拉取元数据的一部分 (#773)
* 允许用户在内核推送期间指定 docker_image (#774)
* 添加内核版本类型以保存请求 (#771)
* 添加删除和去片状测试 (#769)
* 重命名“yes”参数并使确认一致（#765）
* 修复导致双重序列化的错误 (#764)
* 添加 Kaggle 内核删除 (#762)
* 添加对 dataset_delete() 的测试并使脚本更加健壮 (#760)
* 上传前检查数据集状态 (#759)
* 添加kaggle数据集删除（#755）
* 修复对 download_file() 的调用 (#752)
* 为 mypy 添加类型注释 (#746)
* 在原始文件中使用Optional[...] (#744)
* 改进一些类型提示并修复一个错误 (#741)
* 用黑色重新格式化所有内容 (#737)
* 添加更多类型提示 (#736)
* 在主文件中添加类型注释（#735）
* 批量重新格式化文档字符串 (#732)
* 在发送请求之前合并 envars (#729)* 如果没有指定环境，则使用 PROD。 (#726)
* 添加无响应操作以自动关闭问题 (#723)

### 1.7.4.2

* 修复下载内核输出文件的问题。

### 1.7.4.1

* 修复数据集下载问题。具有许可证的数据集无法下载。
* 更新文档以包含代码竞赛提交。

### 1.7.4

1.7.3 版本从未发布。版本控制中出现错误
test.pypi.org。为了保持一致性，我们决定跳过几个版本号。
这是自 1.6.17 以来的第一个版本。

实际的变化在 1.7.3 中描述。

### 1.7.3

版本控制中出现错误。我们从 1.6.17 转到 1.7.3。

* 添加了提交代码竞赛的功能。一些必需的参数已变为可选的。
* 在`kaggle kernels push`中添加了`--timeout`选项，以将运行时间限制为指定秒数。
* 删除了招摇。使用`kaggle/api/kaggle_api.py`的项目可能会受到影响。该文件已被弃用，并将被
  已删除。它的大部分功能仍然有效，但那些涉及上传文件的功能不再工作。
  命令行工具使用更高级别的抽象来进行上传，客户端代码需要
  转换为使用它。### 1.7.3b2

* 添加了提交代码竞赛的功能。一些必需的参数已变为可选的。
* 在`kaggle kernels push`中添加了`--timeout`选项，以将运行时间限制为指定的秒数。

### 1.7.3b1

* 修复 HTTP 请求中的转义引号问题。

### 1.7.3b0

* 删除招摇。对命令行工具没有用户可见的更改。然而，项目
使用`kaggle/api/kaggle_api.py`可能会受到影响。该文件已被弃用并将被删除。
它的大部分功能仍然有效，但那些涉及上传文件的功能不再工作。
命令行工具使用更高级别的抽象来满足上传和客户端代码需求 
转换为使用它。

### 17.6.1

* 没有变化； 1.6.16 版尚未完成。

### 16.6.1

* 没有变化；版本 1.6.15 不可用。我们正在努力更新流程，以防止这种情况再次发生。

### 15.6.1
* 支持Linux上的XDG基目录规范
* 使用 -W 禁用过时的 API 版本警告
* 上传 .ipynb 文件时允许“source”中包含字符串数组（感谢 GitHub 用户 mgallifrey 的贡献！）
* 为模型添加triton框架
* 更新型号许可证

### 14.6.1* 没有变化；版本 1.6.13 不可用。

### 13.6.1

* 将 --page-size 和 --page-token CLI 选项添加到显示文件列表的所有命令。

### 12.6.1

* 重新发布1.6.11，软件包中不再包含`src`目录。

### 11.6.1

* 允许未经身份验证使用“数据集下载”、“数据集文件”。
  * 此功能仅在 2024 年 4 月 8 日之后有效。更多详细信息，请参阅：
    <https://www.kaggle.com/discussions/product-feedback/485439>
* 允许“help”和“version”用于所有命令，未经身份验证。
* 修复：“dataset download -f”可接受特定数据集版本。

### 1.6.10

将 1.6.8 重新打包为新版本，以修复有问题的 1.6.9 版本。

### 1.6.9

*请勿使用。有问题的发布会导致错误：
  `ModuleNotFoundError: No module named 'kaggle.api'`

### 1.6.8

* 添加“gguf”

### 1.6.7

* 添加“TensorRtLlm”模型框架。

### 1.6.6

* 添加“GemmaCpp”和“GGML”模型框架。

### 1.6.5

* 添加“MaxText”模型框架。

### 1.6.4

* 添加“变形金刚”模型框架。

### 1.6.3

发布日期：24 年 1 月 11 日
* 添加“Flax”和“Pax”模型框架。

### 1.6.2

发布日期：24年1月9日
* 添加“其他”模型框架。

### 1.6.1
发布日期：24 年 1 月 8 日* 修复数据集/模型上传。

### 1.6.0
发布日期：24 年 1 月 4 日
* 发布带有模型端点的预发布分支。

#### 1.6.0a7
发布日期：23年11月22日
* 将model_instance_type和base_model_instance_id添加到ModelInstance中

#### 1.6.0a6
发布日期：2023 年 9 月 19 日
* 在 model-instance-metadata.json 文件中包含 version_number 和 version_id

#### 1.6.0a5
发布日期：2023 年 8 月 2 日
* 添加Keras模型框架。

####16.5.1
发布日期：2023 年 7 月 17 日
* 修复数据集下载与区域设置的错误
* 可断点续传
* 重试一些失败的请求

#### 1.6.0a4
发布日期：2023 年 7 月 7 日
* 可断点续传
* 重试一些失败的请求
*标记`-y`删除模型/实例/版本而不确认

#### 1.6.0a3
发布日期：23 年 7 月 6 日
* 删除模型、实例或版本的确认
* 合并 1.5.14 和 1.5.15 的更改

####15.5.1
发布日期：2023 年 6 月 30 日
* 添加缺少的数据集许可证
* 重新添加选项以通过`-d`传递数据集
* 下载/列出特定版本数据集的文件
* 文档改进

####14.5.1
发布日期：2023 年 6 月 29 日
* 显示来自 API 的完整错误消息
* 改进和修复文档* 修复内核数据源bug，添加模型数据源push/pull
* 实现断点续传下载
* 修复无法访问代码的bug
* 提出一些必需的参数
* 将enable_tpu添加到内核的push/pull中

#### 1.6.0a2
发布日期：2023 年 6 月 12 日
* 添加端点以获取modelInstance
* 简化modelInstanceVersion创建
* 修复模型文件压缩问题

#### 1.6.0a0
发布日期：2023 年 6 月 7 日
* 添加模型端点

#### 1.5.13
发布日期：2023 年 2 月 27 日
* 添加将模型添加到内核的功能

### 12.5.1
发布日期：21年3月12日
* 没有变化

### 11.5.1
发布日期：21年3月12日
* 为内核添加对非 ASCII 字符的支持。

### 10.5.1
发布日期：2020 年 11 月 30 日
* 删除对 slugify 的依赖。

### 1.5.9
发布日期：2020年10月21日
* 删除 setup.py 中对 urllib3 的版本限制。

### 1.5.8
发布日期：2020年9月3日
* 没有面向用户的更改

#### 1.5.7
发布日期：2020 年 8 月 31 日
* 添加指定内核 docker 镜像固定类型的功能
* 内核默认启用互联网
* 各种比赛修复

#### 1.5.6
发布日期：2019 年 9 月 19 日
* 下载比赛的所有文件会下载 zip 文件，而不是单个文件

#### 1.5.5发布日期：2019 年 8 月 30 日
* 在数据集列表中添加投票计数和可用性评级
* 将最小和最大数据集大小过滤器添加到数据集列表中
* 向数据集元数据API添加附加信息
* 允许更新数据集元数据

#### 1.5.4
发布日期：2019 年 5 月 28 日
* 使内核初始化更加友好
* 如果需要内核输出，则创建目录

#### 1.5.3
发布日期：2019 年 2 月 20 日
* 凹凸urllib3版本

#### 1.5.2
发布日期：2019 年 1 月 28 日
* 打印表格时不要出现编码错误
* 捕获异常时退出并返回错误代码

#### 1.5.1.1
发布日期：2018 年 12 月 5 日
* 为数据集子文件夹添加缺少的 cli 选项

#### 1.5.1
发布日期：2018 年 12 月 5 日
* 允许自定义 ca_cert 文件
* 支持上传带子文件夹的数据集
* 修复kaggle.json权限警告

#### 1.5.0
发布日期：2018 年 10 月 19 日
* 更新 API 以与新的竞赛提交后端配合使用。  此更改将强制旧的 API 客户端进行更新。
* 更新找不到配置文件时的错误消息。

#### 1.4.7.1
发布日期：2018 年 8 月 28 日
* 修复主机

#### 1.4.7
发布日期：2018 年 8 月 28 日
* 使数据集版本`-p`参数实际上是可选的* 更新数据集时不需要`resources`字段
* 不要自动解压数据集
* 为数据集下载添加解压选项
* 添加对内核标题和 slug 长度的验证
* 如果内核标题未解析为指定的 slug，则发出警告
* 推送后显示内核版本号
* 拉取内核时尊重内核元数据中的`code_file`值

#### 1.4.6
发布日期：2018 年 8 月 7 日
* 允许通过环境变量设置配置值

#### 1.4.5
发布日期：2018 年 8 月 1 日
* 如果数据集元数据重复文件，则添加错误

#### 1.4.4
发布日期：2018 年 7 月 30 日
* 修复读取内核元数据的问题

#### 1.4.3
发布日期：2018 年 7 月 30 日
* 添加更多比赛列表选项
* 添加更多数据集列表选项
* 在内核列表显示中添加更多字段
* 添加对内核和数据集 ID 的支持
* 允许为现有数据集生成元数据
* 修复从标题与 slugs 不匹配的数据集下载的问题
* 使用kernel slug作为内核输出的文件名
* 上传下载目录默认为当前工作目录
* 如果未指定，则在下载内核或数据集数据时使用默认用户名* 支持数据集的扩展数据类型
* 不再需要 `-c`、`-d` 和 `-k` 参数
* 数据集元数据中不需要`resources`字段

#### 1.4.2
发布日期：2018 年 7 月 20 日
* 上传前验证数据集slug和标题长度
* 修复数据集元数据文件检测问题
* 清理键盘中断错误
* 上传之前验证数据集中所有指定的文件是否存在
* 使 ApiExceptions（稍微）不那么难看

#### 1.4.1
发布日期：2018 年 7 月 20 日
* 添加Python 3.7兼容性

#### 1.4.0
发布日期：2018 年 7 月 19 日
* 添加内核支持
** 列出和搜索内核
** 推送内核代码
** 拉取内核代码
** 下载内核输出
** 获取最新的内核运行状态

#### 1.3.12
发布日期：2018 年 6 月 25 日
* 允许设置`'KAGGLE_CONFIG_DIR'`环境令牌
* 创建后返回元数据文件
* 提醒用户数据集创建需要时间

#### 1.3.11.1
* 修复其他无效标签检查

#### 1.3.11
发布日期：2018 年 6 月 12 日
* 改进版本检查
* 修复无效标签检查

#### 1.3.10
发布日期：2018 年 6 月 10 日
* 由于requests依赖问题限制urllib3的版本

#### 1.3.9.1
发布日期：2018 年 6 月 9 日
* 修复竞赛提交的错误。#### 1.3.9
发布日期：2018 年 6 月 8 日
* 改进封闭式比赛的错误消息
* 删除错误的堆栈跟踪
* 打印任何无效标签
* 如果没有比赛文件可供下载则发出警告
* 实现断点续传
* 添加字幕元数据到数据集上传
* 添加上传和下载进度条
* 添加下载比赛排行榜命令
* 添加查看排行榜顶部的命令

#### 1.3.8
发布日期：2018 年 5 月 18 日
* 添加删除所有以前的数据集版本的选项

#### 1.3.7
发布日期：2018 年 5 月 18 日
* 为子命令添加别名（例如 `kaggle c` 与 `kaggle competitions` 相同）
* 添加版本命令
* 显示文件的完整下载路径
* 取消上传文件大小限制

#### 1.3.6
发布日期：2018 年 5 月 7 日
* 提供向数据集添加标签的选项。
  * 已知限制 - 您无法通过 API 删除标签。  这些更改必须通过网站完成。

#### 1.3.5
发布日期：2018 年 5 月 4 日
* 修复数据集资源中的模式声明

#### 1.3.4
发布日期：2018 年 4 月 30 日
* 将`columns`重命名为`fields`

#### 1.3.3
发布日期：2018 年 4 月 26 日
* 修复某些数据集的 UnicodeEncodeError
* 包括 Swagger yaml 和配置文件#### 1.3.2.1
发布日期：2018 年 4 月 24 日
* 修复列元数据的错误

#### 1.3.2
发布日期：2018 年 4 月 24 日
* 提供为上传的数据集指定模式的选项
* 提供在更新期间设置数据集描述的选项

#### 1.3.1
发布日期：2018 年 4 月 19 日
* 提供设置数据集文件描述的选项
* 提供不将表格数据集转换为 csv 的选项

#### 1.3.0
发布日期：2018 年 4 月 18 日

* 提供在创建过程中设置数据集描述的选项

#### 1.2.1
发布日期：2018 年 4 月 17 日

* [Issue #5](https://github.com/Kaggle/kaggle-api/issues/5) - 重新格式化代码以保持一致性并与 [Google's python coding style](https://google.github.io/styleguide/pyguide.html) 保持一致。  大多数更改都是装饰性的，但除类名之外的大多数 `camelCasing` 情况已更改为 `snake_case`。  对于任何直接使用 python 代码而不是简单地使用命令行的人来说，这是一个重大变化。