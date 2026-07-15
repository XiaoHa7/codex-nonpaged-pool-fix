# Codex / ChatGPT Windows App 触发非分页缓冲池持续上涨：一次 NtFC 排查与解决记录

> 本文记录一次真实排查过程。  
> 现象是：在 Windows 上打开并使用 Codex 后，“非分页缓冲池”持续快速上涨，严重时达到数 GB，关闭 Codex 后也不会立即释放。  
>
> 最终在这台电脑上定位到的**主要触发因素**是 Codex 的 `GrShaderCache` 和 `Cache` 缓存目录异常膨胀。将旧缓存隔离后，问题明显消失。
>
> **注意：非分页池上涨可能有很多原因。本文方法适用于 PoolMon 同样指向 `NtFC / ntfs.sys - Create.c`，且 ProcMon 发现 ChatGPT.exe/Codex 对缓存目录产生大量 CreateFile 请求的情况。不要看到“非分页池高”就直接照搬删除目录。**

---

## 1. 问题现象

电脑配置为 16 GB 内存。

平时正常使用 Windows 时没有特别明显的问题，但打开 Codex 后，任务管理器中的：

```text
非分页缓冲池
```

会快速上涨。

表现大致为：

```text
500 MB
↓
1 GB
↓
2 GB
↓
3 GB
```

而且关闭 Codex 后，已经上涨的非分页池通常不会立即下降，只能通过重启恢复。

最初我怀疑过显卡驱动、网络驱动、Defender、WSL 等，但后续证据并不支持这些方向。下面只保留最终有价值的排查过程。

---

## 2. 用 PoolMon 锁定 `NtFC`

PoolMon 是 WDK 中用于查看 Windows 内核池分配的工具。

重启电脑后，先不打开 Codex，使用 PoolMon 只观察 `NtFC`。

示例命令：

```cmd
"C:\Program Files (x86)\Windows Kits\10\Tools\10.0.28000.0\x64\poolmon.exe" /iNtFC /p /g "C:\Program Files (x86)\Windows Kits\10\Debuggers\x64\triage\pooltag.txt"
```

> WDK 版本目录可能不同，请按自己的实际路径修改。

### 重启后的基线

![重启后 NtFC 为 0](images/01_ntfc_reboot_baseline.png)

此时：

```text
Allocs: 733
Frees:  733
Diff:   0
Bytes:  0
```

**当时的判断：**

> 重启后的基线非常干净，`NtFC` 当前没有未释放的池内存。接下来只打开 Codex 做 A/B 对照。

---

## 3. 只打开 Codex，NtFC 立即快速上涨

没有发送消息、没有运行 Python、没有主动执行任务，只启动 Codex。

约一分钟后：

![只打开 Codex 后 NtFC 快速上涨](images/02_ntfc_after_opening_codex.png)

数据变成：

```text
Allocs: 2,053,608
Frees:     34,724
Diff:   2,018,884
Bytes: 355,323,584
```

也就是 `NtFC` 在很短时间内从：

```text
0 B
```

增长到约：

```text
339 MiB
```

**当时的判断：**

> “只打开 Codex”已经可以稳定触发 `NtFC` 快速增长。问题不再像普通应用进程内存占用，而是进入了 Windows 内核非分页池。

继续观察后，`NtFC` 曾达到约 2.48 GB：

![NtFC 达到约 2.48 GB](images/03_ntfc_2_48gb_ntfs_create.png)

PoolMon 映射结果为：

```text
NtFC
ntfs.sys - Create.c
```

这说明异常增长集中在 NTFS 文件创建/打开相关路径。

这里需要强调：

> 这并不能直接证明 `ntfs.sys` 自己有 Bug，只能说明大量异常分配发生在 NTFS Create 路径。

下一步必须继续找：**到底是哪个进程在制造大量文件打开请求。**

---

## 4. 用 ProcMon 抓文件访问

使用 Process Monitor（ProcMon）捕获文件系统事件。

过滤条件：

```text
Operation is CreateFile
```

统计进程后，结果非常明显：

![ProcMon Process Name 统计](images/04_procmon_process_count.png)

关键数据：

```text
ChatGPT.exe    494270
MsMpEng.exe     12294
codex.exe       11251
Foxit...         1760
```

`ChatGPT.exe` 的 CreateFile 次数远高于其他进程。

随后重新做了一次更干净的捕获，并将过滤后的 CSV 导出分析。

最终 CSV 中：

```text
总事件数：407,854
持续时间：约 32.28 秒
平均：约 12,635 次 CreateFile / 秒
Process Name：全部为 ChatGPT.exe
Operation：全部为 CreateFile
```

其中只有：

```text
360 条
约 0.088%
```

访问了我的项目目录：

```text
D:\E\workspace\monthly_precipitation
```

所以基本可以排除：

> “因为项目里有 1700 多个文件，Codex 疯狂扫描项目导致非分页池上涨。”

---

## 5. 真正集中的路径：Codex 缓存

对 ProcMon CSV 的 `Path` 进行统计后发现：

```text
GrShaderCache                  198,304 条
Default\Cache\Cache_Data       194,906 条
```

合计：

```text
393,210 条
```

占全部事件约：

```text
96.4%
```

主要目录为：

```text
%APPDATA%\Codex\web\Codex\GrShaderCache
```

以及：

```text
%APPDATA%\Codex\web\Codex\Default\Cache\Cache_Data
```

两个目录中涉及的不同缓存文件名约为：

```text
GrShaderCache：99,143 个
Cache_Data：   97,453 个
```

合计约：

```text
196,596 个缓存项
```

ProcMon 中可以看到 ChatGPT.exe 在连续检查类似文件：

```text
f_065254
f_065255
f_065256
f_065257
...
```

另一个缓存目录同样存在连续编号访问。

因此形成了比较完整的证据链：

```text
Codex 启动
↓
ChatGPT.exe 连续检查大量 Codex Web/GPU 缓存文件
↓
每秒产生上万次 CreateFile
↓
高频进入 NTFS Create 路径
↓
NtFC 非分页池快速上涨
↓
关闭 Codex 后增长停止，但已有池内存没有及时释放
```

我的判断是：

> **这台电脑上，异常膨胀的 Codex `GrShaderCache` 和 `Cache` 是触发 NtFC 非分页池快速上涨的主要因素。**

至于更底层到底属于 Codex 缓存异常、Windows NTFS 在特定访问模式下的异常，还是二者之间的交互，仅凭这次用户态排查无法完全定性。

---

## 6. 实际解决办法

### 第一步：完全退出 Codex / ChatGPT Windows App

不要只关闭窗口。

建议在任务管理器确认没有相关进程继续运行。

### 第二步：不要直接删除缓存，先重命名隔离

在 CMD 中执行：

```cmd
ren "%APPDATA%\Codex\web\Codex\GrShaderCache" GrShaderCache.bak_20260714
```

然后：

```cmd
ren "%APPDATA%\Codex\web\Codex\Default\Cache" Cache.bak_20260714
```

执行结果：

![重命名旧缓存目录](images/05_rename_cache_commands.png)

**当时的处理原则：**

> 先重命名，不直接删除。这样出现问题时可以恢复，同时也方便做真正的 A/B 对照实验。

日期后缀可以自行修改，例如：

```text
GrShaderCache.bak_20260715
Cache.bak_20260715
```

### 第三步：重启电脑

重启后再次使用 PoolMon 查看 `NtFC` 基线。

---

## 7. 修复后的 A/B 验证

### 修复后重启基线

![修复后重启基线](images/06_after_fix_baseline.png)

```text
Diff:  0
Bytes: 0
```

### 再次打开 Codex

![修复后打开 Codex](images/07_after_fix_open_codex.png)

此时：

```text
Bytes: 12,554,080
```

约 12 MB。

继续观察：

![继续观察](images/08_after_fix_later.png)

```text
Bytes: 16,996,320
```

约 16.2 MB。

相比处理前：

```text
打开 Codex 约一分钟
NtFC ≈ 339 MiB
并继续高速上涨
```

处理后：

```text
NtFC 只增长到十几 MB
随后增长明显放缓
```

---

## 8. 正常使用 Codex 17 分钟后的结果

正常打开项目、对话、读取文件并使用 Codex 约 17 分钟：

![正常使用 Codex 17 分钟](images/09_after_17_minutes.png)

数据为：

```text
NtFC Bytes = 17,420,832
```

约 16.6 MiB。

与之前的 16,996,320 B 相比，约 17 分钟只增加了 424 KB 左右。

当前刷新周期甚至只有：

```text
Allocs +100
Frees  +85
Bytes  +2640
```

已经完全不是之前每个刷新周期增加几十 MB 的状态。

**当时的判断：**

> 问题基本已经压住。旧缓存目录是这次异常行为的关键触发因素。

---

## 9. 使用一下午后的结果

继续正常使用 Codex 一下午：

![使用一下午后非分页池约 695 MB](images/10_after_afternoon_695mb.png)

Windows 整体非分页缓冲池约：

```text
695 MB
```

需要注意：

> 这 695 MB 是整个 Windows 所有内核和驱动共同使用的非分页池，并不全属于 NtFC 或 Codex。

与处理前动辄增长到 2～3 GB 相比，问题已经明显消失。

---

## 10. 最终总结

这次排查得到的结果可以简化为：

```text
症状：
打开 Codex 后 Windows 非分页缓冲池持续快速上涨

↓ PoolMon

主要增长 Tag：
NtFC

↓ pooltag.txt 映射

ntfs.sys - Create.c

↓ ProcMon

ChatGPT.exe 产生大量 CreateFile 请求

↓ 导出 CSV 统计 Path

96.4% 的事件集中在：
Codex\GrShaderCache
Codex\Default\Cache\Cache_Data

↓ 隔离旧缓存

重命名 GrShaderCache 和 Cache

↓ 重启并重新验证

NtFC 从“一分钟数百 MB并持续暴涨”
变成“正常使用 17 分钟仅约 16.6 MiB”

↓ 一下午继续使用

系统总非分页缓冲池约 695 MB
问题未再次复现
```

### 最终解决方案

完全退出 Codex / ChatGPT Windows App 后：

```cmd
ren "%APPDATA%\Codex\web\Codex\GrShaderCache" GrShaderCache.bak_20260714
ren "%APPDATA%\Codex\web\Codex\Default\Cache" Cache.bak_20260714
```

然后：

```text
重启 Windows
→ 重新打开 Codex
→ 观察非分页缓冲池
```

如果运行一两天仍然稳定，可以删除旧的：

```text
GrShaderCache.bak_20260714
Cache.bak_20260714
```

以释放磁盘空间。

---

## 11. 给遇到类似问题的人一个建议

不要一上来就：

- 重装 Windows
- 卸载显卡驱动
- 关闭 Defender
- 修改注册表
- 随便卸载文件系统驱动

先确定到底是哪个 Pool Tag 在上涨。

推荐排查顺序：

```text
任务管理器
↓
PoolMon 找持续增长的 Pool Tag
↓
pooltag.txt 查看映射
↓
ProcMon 找高频文件操作进程
↓
按 Process Name / Operation / Path 缩小范围
↓
做重启前后和应用开关 A/B 对照
↓
最后再处理具体目录或组件
```

**本文方案不是“所有非分页池上涨问题的通用修复”。**

只有当你的现象与下面高度一致时，才值得重点检查 Codex 缓存：

```text
NtFC 持续上涨
ntfs.sys - Create.c
打开 Codex 后稳定复现
ChatGPT.exe 有异常高频 CreateFile
大量 Path 指向：
%APPDATA%\Codex\web\Codex\GrShaderCache
%APPDATA%\Codex\web\Codex\Default\Cache
```

---

## 环境与时间

本次排查时间：

```text
2026 年 7 月
```

环境：

```text
Windows 64-bit
16 GB RAM
Codex / ChatGPT Windows App
```

这是一篇真实故障排查记录。后续版本变化可能导致目录结构或程序行为不同，建议以 PoolMon 和 ProcMon 的实际证据为准。
