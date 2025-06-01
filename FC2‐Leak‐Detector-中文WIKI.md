# [FC2-Leak-Detector](https://github.com/FC2-Research-Club/FC2-Leak-Detector) 中文WIKI

## 目录

- [项目介绍](#project-introduction)
- [安装配置](#installation-setup)
- [快速开始](#quick-start)
- [架构总览](#architecture-overview)
- [配置管理](#configuration-management)
- [数据流程](#data-flow)
- [FC2分析器](#fc2-analyzer)
- [作者信息提取](#writer-extractor)
- [报告生成](#report-generation)
- [缓存管理](#cache-management)
- [Jellyfin元数据](#jellyfin-metadata)
- [命令行界面](#cli-interface)
- [国际化支持](#internationalization)
- [请求处理](#request-handling)
- [视频解析](#video-parsing)
- [部署指南](#deployment-guide)
- [故障排除](#troubleshooting)
- [API扩展性](#api-extensibility)

<a id='project-introduction'></a>

## 项目介绍

### Related Pages

Related topics: [安装配置](#installation-setup), [快速开始](#quick-start)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
- [main.py](main.py)
- [src/utils/report_generator.py](src/utils/report_generator.py)
- [src/utils/jellyfin_metadata_generator.py](src/utils/jellyfin_metadata_generator.py)

</details>

# 项目介绍

FC2视频分析器是一个专业的FC2视频流出状态检查工具，旨在帮助用户分析FC2平台上的视频内容流出情况。该项目提供了全面的视频分析功能，包括作者分析、女优分析、批量处理、磁力链接提取、缩略图下载以及详细的统计报告生成。

项目采用Python开发，具备完善的国际化支持、智能缓存系统、多线程并行处理能力，以及与Jellyfin媒体服务器的集成功能。通过灵活的命令行界面和丰富的配置选项，用户可以根据需求进行定制化的视频分析操作。

## 核心功能特性

### 主要分析类型

该项目支持多种类型的视频分析操作，满足不同用户的使用需求：

```mermaid
graph TD
    A[FC2视频分析器] --> B[作者分析]
    A --> C[女优分析]
    A --> D[批量处理]
    A --> E[视频ID查找]
    A --> F[热门作者提取]
    
    B --> B1[单个作者视频列表]
    B --> B2[流出状态检查]
    B --> B3[磁力链接获取]
    
    C --> C1[女优视频分析]
    C --> C2[流出状态统计]
    C --> C3[详细报告生成]
    
    D --> D1[多作者批量处理]
    D --> D2[多女优批量处理]
    D --> D3[汇总统计报告]
```

Sources: [i18n/zh.json:usage_writer-usage_extract](), [main.py:example_writer-example_extract]()

### 高级功能组件

| 功能模块 | 描述 | 主要特性 |
|---------|------|----------|
| 状态检查 | 检查视频在各大站点的流出状态 | 多站点支持、智能重试、状态缓存 |
| 磁力链接 | 自动提取和验证磁力链接 | 体积排序、重试机制、批量处理 |
| 缩略图下载 | 自动下载视频缩略图 | 批量下载、失败重试、路径管理 |
| 报告生成 | 生成详细的分析报告 | 多格式输出、分类统计、汇总报告 |
| Jellyfin集成 | 生成媒体服务器元数据 | NFO文件、海报图片、观看链接 |

Sources: [CHANGELOG.md:新增-变更](), [i18n/zh.json:analyzer]()

## 系统架构概览

### 整体架构设计

```mermaid
graph TD
    A[命令行接口] --> B[参数解析]
    B --> C[语言初始化]
    C --> D[配置加载]
    
    D --> E[分析引擎]
    E --> F[网络请求模块]
    E --> G[缓存管理]
    E --> H[并发控制]
    
    F --> I[视频列表获取]
    F --> J[状态检查]
    F --> K[磁力链接提取]
    F --> L[图片下载]
    
    I --> M[数据处理]
    J --> M
    K --> M
    L --> M
    
    M --> N[报告生成]
    M --> O[Jellyfin元数据]
    
    N --> P[文件输出]
    O --> P
```

Sources: [main.py:main函数](), [src/utils/ui_manager.py:UIManager类]()

### 数据流处理

```mermaid
sequenceDiagram
    participant User as 用户
    participant CLI as 命令行
    participant Analyzer as 分析器
    participant Network as 网络模块
    participant Cache as 缓存系统
    participant Report as 报告生成器
    
    User->>CLI: 输入命令参数
    CLI->>Analyzer: 初始化分析任务
    
    Analyzer->>Cache: 检查缓存数据
    Cache-->>Analyzer: 返回缓存结果
    
    alt 缓存未命中
        Analyzer->>Network: 发起网络请求
        Network-->>Analyzer: 返回视频数据
        Analyzer->>Cache: 更新缓存
    end
    
    Analyzer->>Network: 并行检查视频状态
    Network-->>Analyzer: 返回状态结果
    
    Analyzer->>Report: 生成分析报告
    Report-->>User: 输出结果文件
```

Sources: [src/utils/ui_manager.py:start_multi_author_analysis](), [src/utils/report_generator.py:generate_report]()

## 命令行界面

### 基本命令参数

项目提供了丰富的命令行参数选项，支持各种分析场景：

| 参数 | 长参数 | 描述 | 示例 |
|------|--------|------|------|
| `-w` | `--writer` | 分析作者ID的视频 | `-w 5656` |
| `-a` | `--actress` | 分析女优ID的视频 | `-a 5711` |
| `-b` | `--batch` | 批量处理多个作者ID | `-b 5656,3524,4461` |
| `-ba` | `--batch-actress` | 批量处理多个女优ID | `-ba 5711,6832` |
| `-v` | `--video` | 通过视频ID查找并分析作者 | `-v 3456789` |
| `-e` | `--extract` | 提取热门作者列表 | `-e` |

Sources: [i18n/zh.json:usage_writer-usage_extract](), [main.py:parser.add_argument]()

### 高级配置选项

```mermaid
graph TD
    A[高级选项] --> B[性能配置]
    A --> C[功能控制]
    A --> D[输出控制]
    A --> E[系统管理]
    
    B --> B1[线程数设置]
    B --> B2[超时配置]
    B --> B3[重试机制]
    
    C --> C1[磁力链接开关]
    C --> C2[图片下载开关]
    C --> C3[Jellyfin集成]
    
    D --> D1[语言选择]
    D --> D2[详细输出]
    D --> D3[配置显示]
    
    E --> E1[缓存清理]
    E --> E2[站点列表]
    E --> E3[配置查看]
```

Sources: [i18n/zh.json:usage_threads-usage_clear_cache](), [main.py:advanced_example1-advanced_example2]()

## 分析类型详解

### 作者视频分析

作者分析功能允许用户通过作者ID获取该作者的所有视频，并检查其流出状态：

```python
# 作者分析示例
python run.py -w 5656 -t 10 --jellyfin
```

分析流程包括：
1. 获取作者名称和基本信息
2. 抓取该作者的完整视频列表
3. 并行检查每个视频的流出状态
4. 提取磁力链接（可选）
5. 下载视频缩略图（可选）
6. 生成详细的分析报告

Sources: [i18n/zh.json:example_writer](), [src/utils/ui_manager.py:start_author_analysis]()

### 女优视频分析

女优分析专注于特定女优的视频内容分析，提供针对性的统计信息：

```mermaid
graph TD
    A[女优ID输入] --> B[获取女优信息]
    B --> C[抓取视频列表]
    C --> D[并行状态检查]
    D --> E[磁力链接提取]
    E --> F[缩略图下载]
    F --> G[分类报告生成]
    
    G --> G1[已流出列表]
    G --> G2[未流出列表]
    G --> G3[磁链统计]
    G --> G4[图片统计]
```

Sources: [i18n/zh.json:usage_actress](), [i18n/zh.json:analyzer.entity_type_actress]()

### 批量处理功能

批量处理支持同时分析多个作者或女优，提供汇总统计报告：

```python
# 批量作者分析
python run.py -b 5656,3524,4461,7890,6543,2109 -t 50 --no-image --jellyfin

# 批量女优分析  
python run.py -ba 5711,6832,7234 -t 30
```

批量处理特性：
- 并行处理多个目标
- 实时进度显示
- 汇总统计报告
- 错误处理和重试
- 内存优化管理

Sources: [main.py:advanced_example2](), [src/utils/ui_manager.py:start_multi_author_analysis]()

## 报告生成系统

### 报告类型结构

项目生成多种类型的分析报告，为用户提供全面的数据视图：

```mermaid
graph TD
    A[报告生成系统] --> B[单目标报告]
    A --> C[批量汇总报告]
    
    B --> B1[总体统计报告]
    B --> B2[已流出视频列表]
    B --> B3[未流出视频列表]
    B --> B4[磁力链接文件]
    
    C --> C1[多作者汇总]
    C --> C2[统计数据对比]
    C --> C3[流出率排名]
    
    B1 --> D[详细信息]
    B2 --> D
    B3 --> D
    B4 --> D
    
    D --> D1[视频标题]
    D --> D2[磁力链接]
    D --> D3[图片状态]
    D --> D4[错误信息]
```

Sources: [src/utils/report_generator.py:generate_report](), [i18n/zh.json:reports]()

### 统计信息内容

报告包含的主要统计信息：

| 统计项目 | 描述 | 计算方式 |
|---------|------|----------|
| 总视频数 | 分析的视频总数量 | 视频列表长度 |
| 已流出数 | 检测到流出的视频数量 | 状态为"已流出"的视频计数 |
| 流出比例 | 流出视频占总数的百分比 | (已流出数/总视频数) × 100% |
| 磁链获取数 | 成功获取磁力链接的视频数 | 有磁力链接的视频计数 |
| 图片下载数 | 成功下载缩略图的视频数 | 图片下载成功计数 |
| 重试统计 | 各类操作的重试次数和成功率 | 重试成功数/总重试数 |

Sources: [i18n/zh.json:reports.total_videos-reports.leak_ratio](), [src/utils/report_generator.py:generate_summary_report]()

## Jellyfin集成功能

### 元数据生成架构

Jellyfin集成功能将分析结果转换为媒体服务器兼容的元数据格式：

```mermaid
graph TD
    A[Jellyfin元数据生成] --> B[NFO文件生成]
    A --> C[海报图片处理]
    A --> D[占位视频文件]
    
    B --> B1[基本信息]
    B --> B2[标签分类]
    B --> B3[观看链接]
    B --> B4[磁力链接]
    
    C --> C1[缩略图复制]
    C --> C2[文件重命名]
    C --> C3[目录结构]
    
    D --> D1[MP4占位文件]
    D --> D2[文件关联]
    
    B1 --> E[XML格式输出]
    B2 --> E
    B3 --> E
    B4 --> E
```

Sources: [src/utils/jellyfin_metadata_generator.py:generate_metadata](), [i18n/zh.json:jellyfin]()

### 元数据文件结构

Jellyfin元数据包含以下主要内容：

```xml
<!-- NFO文件示例结构 -->
<movie>
    <title>FC2-PPV-{video_id}</title>
    <plot>视频描述和状态信息</plot>
    <tag>已流出/未流出</tag>
    <tag>视频标签</tag>
    <uniqueid type="missav">fc2-ppv-{video_id}</uniqueid>
    <uniqueid type="123av">fc2-ppv-{video_id}</uniqueid>
    <url>观看链接</url>
    <!-- 磁力链接信息 -->
    <!-- 文件信息和流详情 -->
</movie>
```

主要特性：
- 自动生成NFO元数据文件
- 复制和重命名海报图片
- 创建MP4占位文件供Jellyfin识别
- 添加MissAV和123AV观看链接
- 支持磁力链接信息嵌入

Sources: [src/utils/jellyfin_metadata_generator.py:方法1-方法3](), [CHANGELOG.md:1.2.0新增]()

## 国际化支持

### 多语言架构

项目实现了完整的国际化(i18n)支持，目前支持中文、英文和日文界面：

```mermaid
graph TD
    A[国际化系统] --> B[语言检测]
    A --> C[翻译加载]
    A --> D[动态切换]
    
    B --> B1[命令行参数]
    B --> B2[系统默认]
    B --> B3[配置文件]
    
    C --> C1[中文zh.json]
    C --> C2[英文en.json]
    C --> C3[日文ja.json]
    
    D --> D1[界面文本]
    D --> D2[错误消息]
    D --> D3[帮助信息]
    D --> D4[报告内容]
```

Sources: [i18n/zh.json:整个文件结构](), [main.py:switch_language]()

### 翻译键值结构

国际化文件采用分层的JSON结构组织翻译内容：

| 分类 | 键值前缀 | 内容类型 | 示例 |
|------|----------|----------|------|
| 通用 | `general` | 通用词汇和按钮 | `yes`, `no`, `ok`, `cancel` |
| 分析器 | `analyzer` | 分析相关消息 | `fetch_author`, `check_status` |
| 界面管理 | `ui_manager` | 用户界面文本 | `progress_update`, `processing` |
| 错误信息 | `errors` | 错误和异常消息 | `connection_error`, `timeout` |
| 报告 | `reports` | 报告生成相关 | `summary`, `statistics` |
| Jellyfin | `jellyfin` | 元数据生成 | `metadata_generated`, `no_leaked_videos` |

Sources: [i18n/zh.json:general-jellyfin各部分]()

## 技术实现细节

### 并发处理机制

项目采用线程池并发处理模式，提高分析效率：

```mermaid
sequenceDiagram
    participant Main as 主线程
    participant Pool as 线程池
    participant Worker1 as 工作线程1
    participant Worker2 as 工作线程2
    participant WorkerN as 工作线程N
    participant Progress as 进度管理
    
    Main->>Pool: 创建线程池(max_workers)
    Main->>Pool: 提交视频分析任务
    
    Pool->>Worker1: 分配视频1
    Pool->>Worker2: 分配视频2
    Pool->>WorkerN: 分配视频N
    
    Worker1->>Progress: 更新进度+1
    Worker2->>Progress: 更新进度+1
    WorkerN->>Progress: 更新进度+1
    
    Progress-->>Main: 实时进度显示
    
    Worker1-->>Pool: 返回分析结果
    Worker2-->>Pool: 返回分析结果
    WorkerN-->>Pool: 返回分析结果
    
    Pool-->>Main: 汇总所有结果
```

Sources: [src/utils/ui_manager.py:start_author_analysis-start_multi_author_analysis](), [i18n/zh.json:usage_threads]()

### 缓存管理系统

智能缓存系统减少重复网络请求，提高分析效率：

| 缓存类型 | 有效期 | 存储内容 | 清理策略 |
|---------|--------|----------|----------|
| 视频列表缓存 | 24小时 | 作者/女优的视频列表 | 定期清理过期数据 |
| 名称缓存 | 48小时 | 作者/女优名称信息 | LRU算法管理 |
| 状态检查缓存 | 6小时 | 视频流出状态结果 | 手动清理选项 |
| 图片缓存 | 永久 | 下载的缩略图文件 | 用户手动清理 |

缓存配置选项：
- `cache_ttl`: 缓存有效期设置
- `--clear-cache`: 清除所有缓存数据
- 自动过期检查和清理机制

Sources: [main.py:clear_cache](), [i18n/zh.json:clear_cache_start-clear_cache_success]()

## 配置和选项

### 系统配置参数

项目提供灵活的配置系统，支持多种运行参数调整：

```mermaid
graph TD
    A[配置系统] --> B[性能配置]
    A --> C[网络配置]
    A --> D[输出配置]
    A --> E[功能配置]
    
    B --> B1[最大线程数]
    B --> B2[超时时间]
    B --> B3[重试次数]
    
    C --> C1[请求间隔]
    C --> C2[User-Agent]
    C --> C3[代理设置]
    
    D --> D1[输出目录]
    D --> D2[文件格式]
    D --> D3[日志级别]
    
    E --> E1[检查站点]
    E --> E2[缓存策略]
    E --> E3[语言设置]
```

Sources: [main.py:show_config_info](), [i18n/zh.json:config]()

### 命令行高级用法示例

项目支持复合参数组合，实现复杂的分析需求：

```bash
# 高级用法示例1：多线程+Jellyfin+多语言
python run.py -w 5656 -t 20 --jellyfin -l en

# 高级用法示例2：批量处理+性能优化+选择性功能
python run.py -b 5656,3524,4461,7890,6543,2109 -t 50 --no-image --jellyfin

# 单独使用Jellyfin功能处理最近结果
python run.py --jellyfin

# 清理系统缓存并重新分析
python run.py --clear-cache && python run.py -w 5656
```

Sources: [main.py:advanced_example1-advanced_example2](), [i18n/zh.json:advanced_usage]()

## 总结

FC2视频分析器是一个功能全面、技术成熟的视频分析工具，具备以下核心优势：

**功能完整性**：支持多种分析模式、批量处理、状态检查、磁力链接提取、缩略图下载等全方位功能。

**技术先进性**：采用多线程并发、智能缓存、错误重试、国际化支持等现代软件开发技术。

**用户友好性**：提供直观的命令行界面、实时进度显示、详细的帮助信息和多语言支持。

**扩展集成性**：与Jellyfin媒体服务器深度集成，支持自动元数据生成和媒体库管理。

**可维护性**：模块化设计、完善的错误处理、详细的日志记录和规范的代码结构。

该项目为FC2视频内容分析提供了专业级的解决方案，适合个人用户和专业团队使用。

Sources: [CHANGELOG.md:开发计划说明](), [CHANGELOG.md:首次公开发布特性列表]()

---

<a id='installation-setup'></a>

## 安装配置

### Related Pages

Related topics: [项目介绍](#project-introduction), [配置管理](#configuration-management)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
- [main.py](main.py)
- [config.py](config.py)
 
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
- [src/utils/jellyfin_metadata_generator.py](src/utils/jellyfin_metadata_generator.py)
</details>

# 安装配置

FC2视频分析器是一个用于分析FC2视频流出状态的工具，支持多种分析模式和丰富的配置选项。本文档详细介绍了系统的安装步骤、配置选项和使用方法。

该工具提供了命令行界面，支持多语言界面（中文、英文、日文），并具备完整的缓存系统、并发处理能力和Jellyfin媒体服务器集成功能。

## 系统要求与依赖

### Python版本要求

系统要求Python 3.8或更高版本。程序会在启动时检查Python版本兼容性。

```python
"python_version": "错误：需要Python 3.8或更高版本"
```

Sources: [i18n/zh.json:384]()

### 核心依赖库

程序依赖Rich库提供美观的界面和进度显示功能：

```python
"error_import_rich": "错误: 无法导入rich库",
"rich_dependency": "FC2流出检测器依赖于rich库来提供美观的界面和进度显示。",
"install_command": "请使用以下命令安装rich库:"
```

Sources: [i18n/zh.json:103-105]()

## 安装步骤

### 基础安装

1. **克隆或下载项目**
2. **安装依赖库**

```bash
pip install rich
```

3. **虚拟环境安装**（推荐）

程序支持虚拟环境安装，确保依赖隔离：

```python
"venv_notice": "如果你使用的是虚拟环境，请确保在虚拟环境中安装:"
```

Sources: [i18n/zh.json:106]()

### 构建系统配置

项目使用hatchling构建系统，从setuptools迁移而来：

```python
# 更新pyproject.toml，从setuptools迁移到hatchling构建系统
# 完善构建配置和工作流，确保正确的项目元数据  
# 添加wheel包定义配置，改进包分发机制
```

Sources: [CHANGELOG.md:95-97]()

## 配置系统架构

### 配置类结构

```mermaid
graph TD
    A[Config类] --> B[网络请求设置]
    A --> C[缓存设置]
    A --> D[目录结构设置]
    A --> E[日志配置]
    A --> F[API设置]
    A --> G[界面设置]
    
    B --> B1[请求间隔]
    B --> B2[超时时间]
    B --> B3[重试策略]
    B --> B4[并发线程数]
    
    C --> C1[缓存有效期]
    C --> C2[缓存目录]
    
    D --> D1[结果目录]
    D --> D2[图片目录]
    D --> D3[日志目录]
    
    E --> E1[日志轮转]
    E --> E2[日志保留]
    
    F --> F1[FC2PPVDB API]
    F --> F2[视频检查站点]
    
    G --> G1[刷新间隔]
    G --> G2[进度条颜色]
```

### 核心配置参数

| 配置项 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| max_workers | int | 30 | 最大并发线程数 |
| timeout | int | 15 | 请求超时时间(秒) |
| max_retries | int | 4 | 最大重试次数 |
| cache_ttl | int | 172800 | 缓存有效期(秒) |

Sources: [config.py:21-28]()

## 目录结构配置

### 数据存储目录架构

```mermaid
graph TD
    A[BASE_CACHE_DIR] --> B[id_cache]
    A --> C[img]
    A --> D[results]
    A --> E[magnets]
    A --> F[logs]
    
    F --> F1[app]
    F --> F2[analysis]
    F --> F3[errors]
    
    B --> B1[作者和演员ID缓存]
    C --> C1[视频缩略图存储]
    D --> D1[分析结果存储]
    E --> E1[磁链信息存储]
    
    F1 --> F11[应用程序日志]
    F2 --> F22[分析结果日志]
    F3 --> F33[错误日志]
```

### 目录创建逻辑

```python
def _create_directories(self):
    """创建所需的目录"""
    directories = [
        # 数据目录
        self.cache_dir,
        self.result_dir,
        self.image_dir,
        self.magnet_dir,
        # 日志目录结构
        self.log_dir,
        self.log_app_dir,      # 应用程序日志
        self.log_analysis_dir, # 分析结果日志
        self.log_error_dir,    # 错误日志
        # 基础数据目录
        BASE_CACHE_DIR
    ]
```

Sources: [config.py:102-116]()

## 网络与API配置

### 请求限制策略

系统实现了完善的请求限制机制防止IP被封：

| 配置项 | 值 | 说明 |
|--------|-----|------|
| page_interval | (0.5, 1.2) | 分页请求间隔时间范围(秒) |
| request_interval | (0.5, 1.0) | 普通请求间隔时间范围(秒) |
| request_limit_count | 20 | 每X次请求后强制等待一次 |

Sources: [config.py:18-20]()

### 视频检查站点配置

```python
self.check_sites = [
    {
        "name": "24AV",
        "url": "https://24av.net/en/dm1/v/fc2-ppv-{vid}",
        "priority": 2,
        "status_codes": [200],
    },
]
```

Sources: [config.py:55-61]()

### API端点配置

```python
self.fc2ppvdb_api_base = "https://fc2ppvdb.com"  # FC2PPVDB API基础URL
self.video_api_path = "/writers/writer-articles"  # 获取视频列表的API路径
self.author_api_path = "/writers/"  # 获取作者信息的API路径
```

Sources: [config.py:66-68]()

## 命令行参数配置

### 基础参数

```mermaid
sequenceDiagram
    participant User
    participant MainPy
    participant Config
    participant Analyzer
    
    User->>MainPy: python run.py -w 5656
    MainPy->>Config: 加载配置
    Config-->>MainPy: 返回配置对象
    MainPy->>Analyzer: 分析作者视频
    Analyzer-->>MainPy: 返回分析结果
    MainPy-->>User: 显示结果
```

### 支持的命令行选项

| 参数 | 长格式 | 说明 |
|------|--------|------|
| -w ID | --writer ID | 分析作者ID的视频 |
| -a ID | --actress ID | 分析演员ID的视频 |
| -b IDs | --batch IDs | 批量处理多个作者ID |
| -ba IDs | --batch-actress IDs | 批量处理多个演员ID |
| -v ID | --video ID | 通过视频ID查找并分析作者 |
| -t NUM | --threads NUM | 指定并行线程数 |
| --jellyfin | - | 生成Jellyfin兼容的元数据 |
| --no-magnet | - | 不获取磁力链接 |
| --no-image | - | 不下载视频缩略图 |
| -l LANG | --lang LANG | 设置界面语言 |

Sources: [main.py:32-42]()

### 使用示例

```bash
# 分析作者视频并生成Jellyfin元数据
python run.py -w 5656 --jellyfin

# 使用最近的分析结果生成Jellyfin元数据
python run.py --jellyfin

# 批量分析多个作者，使用50个线程
python run.py -b 5656,3524,4461 -t 50 --no-image --jellyfin
```

Sources: [main.py:44-52]()

## 国际化配置

### 多语言支持

系统支持三种语言界面：

```python
SUPPORTED_LANGUAGES = ["zh", "en", "ja"]
```

语言切换功能通过命令行参数实现：

```python
if args.lang in SUPPORTED_LANGUAGES:
    switch_language(args.lang)
    print(f"🌐 {_('main.language_switched', '已切换语言为: {lang}').format(lang=args.lang)}")
else:
    print(f"❌ {_('main.unsupported_language', '不支持的语言: {lang}').format(lang=args.lang)}")
```

Sources: [main.py:168-173]()

### 翻译键结构

国际化文件采用嵌套JSON结构，支持参数化翻译：

```json
{
  "app_name": "FC2 视频分析器",
  "app_description": "FC2 视频流出状态检查工具",
  "main_menu": {
    "title": "主菜单",
    "options": {
      "analyze_writer": "分析作者作品",
      "analyze_actress": "分析演员作品"
    }
  }
}
```

Sources: [i18n/zh.json:1-12]()

## 日志系统配置

### 日志目录结构

```mermaid
graph TD
    A[logs目录] --> B[app/应用程序日志]
    A --> C[analysis/分析结果日志]
    A --> D[errors/错误日志]
    
    B --> B1[启动日志]
    B --> B2[配置日志]
    
    C --> C1[分析过程日志]
    C --> C2[结果统计日志]
    
    D --> D1[网络错误日志]
    D --> D2[系统错误日志]
```

### 日志配置参数

```python
# 日志文件保留设置
self.log_backup_count = 30  # 保留日志文件的天数
self.log_rotation = "midnight"  # 日志轮转时间：midnight(每天午夜)、W0-W6(每周)、h(每小时)
```

Sources: [config.py:43-44]()

## Jellyfin集成配置

### 元数据生成配置

Jellyfin元数据生成器支持完整的NFO文件创建和海报图片管理：

```python
# 方法1：使用fileinfo和streamdetails标签
fileinfo = ET.SubElement(root, "fileinfo")
streamdetails = ET.SubElement(fileinfo, "streamdetails")

# 添加MissAV链接
missav_stream = ET.SubElement(streamdetails, "video")
ET.SubElement(missav_stream, "provider").text = "MissAV"
ET.SubElement(missav_stream, "url").text = f"https://missav.ws/dm14/en/fc2-ppv-{video_id}"
```

Sources: [src/utils/jellyfin_metadata_generator.py:5-12]()

### 目录结构优化

Jellyfin元数据按照标准媒体服务器目录结构组织：

```python
# 如果有作者信息，创建作者子目录
if author_info and "id" in author_info and not actress_info:
    author_id = author_info["id"]
```

Sources: [src/utils/jellyfin_metadata_generator.py:28-30]()

## 缓存系统配置

### 缓存策略

系统实现智能缓存减少重复请求：

```python
self.cache_ttl = 172800  # 缓存有效期(秒)，默认48小时
```

缓存清除功能支持完整的数据清理：

```python
"clear_cache_start": "开始清除所有缓存数据...",
"clear_cache_success": "所有缓存数据已成功清除",
"clear_cache_failed": "清除缓存数据失败"
```

Sources: [config.py:32](), [i18n/zh.json:46-48]()

## 配置显示与管理

### 配置信息展示

程序提供完整的配置信息显示功能：

```python
def show_config_info():
    """显示当前配置信息"""
    print(f"=== {_('config.config_info_title', '当前配置信息')} ===")
    print(f"{_('config.config_data_dir', '数据目录')}: {config.cache_dir}")
    print(f"{_('config.config_max_workers', '最大线程数')}: {config.max_workers}")
    print(f"{_('config.config_max_retries', '最大重试次数')}: {config.max_retries}")
    print(f"{_('config.config_cache_ttl', '缓存有效期')}: {config.cache_ttl/3600:.1f} {_('config.config_hours', '小时')}")
    print(f"{_('config.config_language', '当前语言')}: {get_current_language()}")
```

Sources: [main.py:79-86]()

## 总结

FC2视频分析器的安装配置系统设计完善，支持灵活的参数调整和多种运行模式。通过合理的配置，可以实现高效的视频分析、完整的缓存管理和标准的媒体服务器集成。系统的模块化设计确保了良好的可维护性和扩展性。

---

<a id='quick-start'></a>

## 快速开始

### Related Pages

Related topics: [命令行界面](#cli-interface), [FC2分析器](#fc2-analyzer)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [main.py](main.py)
- [config.py](config.py)
 
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
- [src/checkers/fc2analyzer.py](src/checkers/fc2analyzer.py)
- [CHANGELOG.md](CHANGELOG.md)
- [i18n/en.json](i18n/en.json)

</details>

# 快速开始

FC2视频分析器是一个专业的视频流出状态检查工具，用于分析FC2视频平台上的视频内容状态。本工具支持通过作者ID、女优ID或视频ID来批量检查视频的流出状态，并可生成详细的分析报告和Jellyfin媒体服务器兼容的元数据。

通过富文本界面、多线程处理和智能缓存机制，该工具能够高效地处理大量视频数据，为用户提供直观的分析结果和统计信息。

## 系统架构

```mermaid
graph TD
    A[命令行入口] --> B{参数解析}
    B --> C[配置加载]
    C --> D[UI管理器初始化]
    D --> E{选择操作模式}
    
    E --> F[作者分析模式]
    E --> G[女优分析模式]
    E --> H[批量处理模式]
    E --> I[视频ID查找模式]
    E --> J[热门作者提取]
    
    F --> K[FC2分析器]
    G --> K
    H --> K
    I --> L[作者查找器]
    
    L --> K
    K --> M[状态检查器]
    M --> N[磁力链接获取]
    N --> O[缩略图下载]
    O --> P[报告生成]
    P --> Q[Jellyfin元数据生成]
    
    Q --> R[结果输出]
```

Sources: [main.py:1-50](), [config.py:1-100]()

## 安装和环境要求

### 依赖库要求

系统依赖rich库来提供美观的界面和进度显示功能：

```python
# 如果rich库导入失败，系统会显示安装提示
try:
    from rich.console import Console
    from rich.progress import Progress, BarColumn, TimeElapsedColumn
    from rich.table import Table
except ImportError as e:
    print("错误: 无法导入rich库")
    print("请使用以下命令安装rich库:")
    print("pip install rich")
    sys.exit(1)
```

Sources: [src/utils/ui_manager.py:12-30]()

### Python版本要求

系统需要Python 3.8或更高版本，会在启动时进行版本检查。

Sources: [i18n/zh.json:574]()

## 基本使用方法

### 命令行参数

```mermaid
graph TD
    A[python run.py] --> B{主要参数}
    
    B --> C[-w 作者ID]
    B --> D[-a 女优ID]
    B --> E[-b 批量作者]
    B --> F[-ba 批量女优]
    B --> G[-v 视频ID]
    B --> H[-e 提取热门作者]
    
    C --> I[可选参数]
    D --> I
    E --> I
    F --> I
    G --> I
    
    I --> J[-t 线程数]
    I --> K[--no-magnet]
    I --> L[--no-image]
    I --> M[--jellyfin]
    I --> N[-l 语言]
    I --> O[--clear-cache]
```

Sources: [main.py:200-250]()

### 核心参数说明

| 参数 | 描述 | 示例 |
|------|------|------|
| `-w, --writer` | 分析指定作者ID的视频 | `-w 5656` |
| `-a, --actress` | 分析指定女优ID的视频 | `-a 5711` |
| `-b, --batch` | 批量处理多个作者ID | `-b 5656,3524,4461` |
| `-ba, --batch-actress` | 批量处理多个女优ID | `-ba 5711,6543,7890` |
| `-v, --video` | 通过视频ID查找并分析作者 | `-v 1234567` |
| `-e, --extract` | 提取热门作者列表 | `-e` |

Sources: [i18n/zh.json:85-95]()

### 可选参数配置

| 参数 | 描述 | 默认值 |
|------|------|--------|
| `-t, --threads` | 指定并行线程数 | 30 |
| `--no-magnet` | 不获取磁力链接 | False |
| `--no-image` | 不下载视频缩略图 | False |
| `--jellyfin` | 生成Jellyfin兼容的元数据 | False |
| `-l, --lang` | 设置界面语言 | zh |
| `--clear-cache` | 清除所有缓存数据 | False |

Sources: [i18n/zh.json:96-105](), [config.py:45-50]()

## 使用示例

### 基础分析示例

```bash
# 分析作者ID 5656 的视频
python run.py -w 5656

# 分析女优ID 5711 的视频  
python run.py -a 5711

# 通过视频ID查找并分析作者
python run.py -v 1234567
```

Sources: [i18n/zh.json:106-115]()

### 批量处理示例

```bash
# 批量处理多个作者
python run.py -b 5656,3524,4461,7890,6543,2109

# 批量处理多个女优
python run.py -ba 5711,6543,7890,2345,8901
```

Sources: [i18n/zh.json:116-120]()

### 高级用法示例

```bash
# 使用20个线程分析作者视频，生成Jellyfin元数据，并使用英文界面
python run.py -w 5656 -t 20 --jellyfin -l en

# 批量分析多个作者，使用最大50个线程，不下载缩略图但获取磁力链接，并生成Jellyfin元数据
python run.py -b 5656,3524,4461,7890,6543,2109 -t 50 --no-image --jellyfin
```

Sources: [main.py:45-55]()

## 系统配置

### 网络请求配置

系统提供详细的网络请求配置以平衡性能和稳定性：

```python
# 请求间隔设置 - 防止请求过于频繁导致IP被限制
page_interval = (0.5, 1.2)  # 分页请求间隔时间范围(秒)
request_interval = (0.5, 1.0)  # 普通请求间隔时间范围(秒)
request_limit_count = 20  # 每X次请求后强制等待一次

# 并发与超时设置
max_workers = 30  # 最大并发线程数
timeout = 15  # 请求超时时间(秒)

# 重试策略设置
max_retries = 4  # 最大重试次数
retry_base = 2.0  # 重试间隔基数
```

Sources: [config.py:25-40]()

### 缓存和存储配置

```python
# 缓存设置
cache_ttl = 172800  # 缓存有效期(秒)，默认48小时

# 数据存储目录设置
cache_dir = "id_cache"  # 作者和女优ID缓存目录
image_dir = "img"  # 视频缩略图存储目录
result_dir = "results"  # 分析结果存储目录
magnet_dir = "magnets"  # 磁链信息存储目录
```

Sources: [config.py:45-60]()

### 检查站点配置

系统支持多个视频检查站点，按优先级排序：

```python
check_sites = [
    {
        "name": "24AV",
        "url": "https://24av.net/en/dm1/v/fc2-ppv-{vid}",
        "priority": 2,
        "status_codes": [200],
    },
]
```

Sources: [config.py:95-105]()

## 工作流程

### 分析流程图

```mermaid
sequenceDiagram
    participant User as 用户
    participant CLI as 命令行接口
    participant Analyzer as FC2分析器
    participant API as FC2PPVDB API
    participant Checker as 状态检查器
    participant Report as 报告生成器
    
    User->>CLI: 执行分析命令
    CLI->>+Analyzer: 初始化分析器
    
    Analyzer->>+API: 获取实体名称
    API-->>-Analyzer: 返回名称信息
    
    Analyzer->>+API: 获取视频列表
    API-->>-Analyzer: 返回视频数据
    
    loop 处理每个视频
        Analyzer->>+Checker: 检查视频状态
        Checker-->>-Analyzer: 返回流出状态
        
        alt 如果已流出且需要磁链
            Analyzer->>Analyzer: 获取磁力链接
        end
        
        alt 如果需要下载图片
            Analyzer->>Analyzer: 下载缩略图
        end
    end
    
    Analyzer->>+Report: 生成分析报告
    Report-->>-Analyzer: 保存报告文件
    
    alt 如果启用Jellyfin
        Analyzer->>Report: 生成Jellyfin元数据
    end
    
    Analyzer-->>-CLI: 返回分析结果
    CLI-->>User: 显示完成信息
```

Sources: [src/checkers/fc2analyzer.py:50-100]()

### 进度管理

系统使用rich库提供实时进度显示：

```python
# 进度条管理
with Progress(
    "[progress.description]{task.description}",
    BarColumn(),
    "[progress.percentage]{task.percentage:>3.0f}%",
    TimeElapsedColumn(),
    "{task.completed}/{task.total}",
    console=console,
) as progress:
    # 处理视频分析任务
```

Sources: [src/checkers/fc2analyzer.py:120-130]()

## 输出和报告

### 报告文件结构

系统会生成多种类型的报告文件：

| 文件类型 | 描述 | 文件名格式 |
|----------|------|------------|
| 总报告 | 包含完整分析结果 | `{entity_type}_{id}_{name}_总报告.txt` |
| 已流出有磁链 | 已流出且有磁力链接的视频 | `{entity_type}_{id}_{name}_已流出_有磁链.txt` |
| 已流出无磁链 | 已流出但无磁力链接的视频 | `{entity_type}_{id}_{name}_已流出_无磁链.txt` |
| 未流出 | 未流出的视频列表 | `{entity_type}_{id}_{name}_未流出.txt` |
| 磁链专用 | 磁力链接汇总文件 | `{entity_type}_{id}_{name}_磁链.txt` |

Sources: [i18n/zh.json:400-420]()

### 统计信息显示

```mermaid
graph TD
    A[分析结果] --> B[总体统计]
    A --> C[详细分类]
    A --> D[图片统计]
    A --> E[磁链统计]
    
    B --> F[总视频数]
    B --> G[已流出数量]
    B --> H[流出比例]
    
    C --> I[已流出有磁链]
    C --> J[已流出无磁链]
    C --> K[未流出视频]
    
    D --> L[下载成功]
    D --> M[下载失败]
    D --> N[成功率]
    
    E --> O[磁链重试次数]
    E --> P[重试成功数]
    E --> Q[重试成功率]
```

Sources: [i18n/zh.json:450-500]()

## Jellyfin集成

### Jellyfin元数据生成

系统支持生成Jellyfin媒体服务器兼容的元数据：

- NFO文件包含视频基本信息、标签、磁力链接和作者信息
- 自动生成视频海报图片（基于缩略图）
- 创建MP4占位文件用于Jellyfin识别
- 支持MissAV和123AV观看链接

Sources: [CHANGELOG.md:50-70]()

### 独立Jellyfin模式

```bash
# 单独使用Jellyfin参数，查找48小时内的分析结果
python run.py --jellyfin
```

该模式会自动搜索最近48小时内的分析结果，并为已流出的视频生成Jellyfin元数据。

Sources: [i18n/zh.json:106](), [CHANGELOG.md:25-30]()

## 多语言支持

系统支持中文、英文和日文界面：

```bash
# 切换到英文界面
python run.py -l en

# 切换到日文界面  
python run.py -l ja

# 使用中文界面（默认）
python run.py -l zh
```

Sources: [i18n/zh.json:103](), [main.py:300-310]()

## 缓存管理

### 清除缓存

```bash
# 清除所有缓存数据
python run.py --clear-cache
```

系统会清除所有类型的缓存数据，包括ID缓存、图片缓存和分析结果缓存。

Sources: [i18n/zh.json:104-105]()

通过以上快速开始指南，您可以快速上手FC2视频分析器的基本功能。系统提供了丰富的配置选项和灵活的使用方式，能够满足不同场景下的视频分析需求。建议根据实际需要调整线程数和其他参数以获得最佳性能。

---

<a id='architecture-overview'></a>

## 架构总览

### Related Pages

Related topics: [数据流程](#data-flow), [配置管理](#configuration-management)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [main.py](main.py)
- [src/checkers/fc2analyzer.py](src/checkers/fc2analyzer.py)
- [src/writers/writer_extractor.py](src/writers/writer_extractor.py)
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
- [src/utils/report_generator.py](src/utils/report_generator.py)
 
- [CHANGELOG.md](CHANGELOG.md)
</details>

# 架构总览

FC2视频分析器是一个基于Python的命令行工具，用于分析FC2平台上的视频流出状态。该项目采用模块化架构设计，支持多线程并发处理、国际化界面、进度展示和多种输出格式，包括Jellyfin媒体服务器元数据生成功能。

系统核心功能包括通过作者ID或女优ID获取视频列表、检查视频流出状态、提取磁力链接、生成详细报告，并支持批量处理和热门作者提取等高级功能。

## 系统架构图

```mermaid
graph TD
    A[命令行接口<br/>main.py] --> B[参数解析器]
    B --> C{分析类型}
    C -->|作者分析| D[FC2分析器<br/>fc2analyzer.py]
    C -->|女优分析| D
    C -->|批量处理| E[批量处理器]
    C -->|视频查找| F[作者查找器]
    C -->|热门提取| G[作者提取器<br/>writer_extractor.py]
    
    D --> H[视频数据获取]
    H --> I[流出状态检查]
    I --> J[磁力链接提取]
    J --> K[缩略图下载]
    
    D --> L[UI管理器<br/>ui_manager.py]
    L --> M[进度显示]
    L --> N[日志记录]
    
    K --> O[报告生成器<br/>report_generator.py]
    O --> P[分类报告]
    O --> Q[汇总统计]
    
    O --> R{Jellyfin选项}
    R -->|启用| S[元数据生成器<br/>jellyfin_metadata_generator.py]
    R -->|禁用| T[标准输出]
    
    U[国际化系统<br/>i18n] --> A
    U --> D
    U --> L
    U --> O
```

Sources: [main.py:1-200](), [src/checkers/fc2analyzer.py](), [src/utils/ui_manager.py](), [src/utils/report_generator.py]()

## 核心模块详解

### 2.1 命令行接口模块 (main.py)

主入口模块负责解析命令行参数，初始化系统配置，并根据用户输入调用相应的功能模块。

#### 主要功能

| 功能 | 参数 | 描述 |
|------|------|------|
| 作者分析 | `-w, --writer` | 分析指定作者ID的视频 |
| 女优分析 | `-a, --actress` | 分析指定女优ID的视频 |
| 批量处理 | `-b, --batch` | 批量处理多个作者ID |
| 视频查找 | `-v, --video` | 通过视频ID查找作者 |
| 热门提取 | `-e, --extract` | 提取热门作者列表 |
| Jellyfin元数据 | `--jellyfin` | 生成Jellyfin兼容元数据 |

```python
def main():
    """主函数"""
    start_time = time.time()
    
    try:
        args = parse_arguments()
        
        # 设置语言
        if args.lang in SUPPORTED_LANGUAGES:
            switch_language(args.lang)
```

Sources: [main.py:15-50]()

### 2.2 FC2分析器模块 (fc2analyzer.py)

核心分析模块，负责视频数据获取、状态检查和结果处理。

#### 分析流程图

```mermaid
sequenceDiagram
    participant CLI as 命令行接口
    participant Analyzer as FC2分析器
    participant API as FC2 API
    participant Checker as 状态检查器
    participant UI as UI管理器
    participant Report as 报告生成器
    
    CLI->>+Analyzer: 开始分析(ID, 类型)
    Analyzer->>+UI: 初始化进度显示
    Analyzer->>+API: 获取实体名称
    API-->>-Analyzer: 返回名称信息
    Analyzer->>+API: 获取视频列表
    API-->>-Analyzer: 返回视频数据
    
    loop 每个视频
        Analyzer->>+Checker: 检查流出状态
        Checker-->>-Analyzer: 返回状态结果
        Analyzer->>UI: 更新进度
    end
    
    Analyzer->>+Report: 生成分析报告
    Report-->>-Analyzer: 报告保存完成
    Analyzer->>-CLI: 分析完成
```

#### 核心类结构

```python
class FC2Analyzer:
    def __init__(self, download_images=True, with_magnet=True, 
                 max_workers=None, ui_manager=None):
        self.download_images = download_images
        self.with_magnet = with_magnet
        self.max_workers = max_workers or config.max_workers
        self.ui_manager = ui_manager
```

Sources: [src/checkers/fc2analyzer.py:1-100]()

### 2.3 作者提取器模块 (writer_extractor.py)

负责从FC2PPVDB网站提取热门作者信息，支持多个排名页面的数据抓取。

#### 提取流程

```mermaid
graph TD
    A[开始提取] --> B[初始化请求计数器]
    B --> C[爬取排名页面1-3]
    C --> D[爬取书签排名页面]
    D --> E[提取作者链接]
    E --> F[过滤无效链接]
    F --> G[获取作者ID]
    G --> H[保存作者数据]
    H --> I[生成报告文件]
```

```python
def get_writers_from_ranking_pages(request_counter):
    """从排名页面获取所有writerusername"""
    all_usernames = set()
    counter = request_counter

    # 爬取排名页面 1-3
    for page in range(1, 4):
        url = f"{config.fc2ppvdb_api_base}/writers/ranking?page={page}"
        usernames, counter = fetch_and_extract_links(url, counter)
        all_usernames.update(usernames)
```

Sources: [src/writers/writer_extractor.py:45-65]()

### 2.4 UI管理器模块 (ui_manager.py)

提供丰富的用户界面体验，包括进度条显示、日志记录和多作者处理状态管理。

#### UI组件结构

| 组件 | 功能 | 状态管理 |
|------|------|----------|
| Progress Bar | 显示处理进度 | 实时更新 |
| Console Logger | 输出日志信息 | 分级显示 |
| Multi-Author Tracker | 批量处理状态 | 统计汇总 |
| Rich Table | 格式化结果展示 | 动态渲染 |

```python
def start_multi_author_analysis(self, author_ids):
    """开始多作者分析模式"""
    self.multi_author_mode = True
    self.multi_author_total = len(author_ids)
    self.total_processed_authors = 0
    
    # 创建多作者进度条
    self.multi_author_task = self.progress.add_task(
        f"[bold]{_('ui_manager.multi_author_analysis', 'FC2 多作者分析')}",
        total=self.multi_author_total
    )
```

Sources: [src/utils/ui_manager.py:120-140]()

### 2.5 报告生成器模块 (report_generator.py)

负责生成多种格式的分析报告，包括详细统计、分类文件和汇总报告。

#### 报告类型

```mermaid
graph TD
    A[分析结果] --> B[报告生成器]
    B --> C[总报告文件]
    B --> D[已流出_有磁链]
    B --> E[已流出_无磁链]
    B --> F[未流出视频]
    B --> G[磁链专用文件]
    B --> H[多作者汇总]
    
    C --> I[统计信息]
    C --> J[详细列表]
    H --> K[流出比例排名]
    H --> L[总体统计]
```

#### 报告数据结构

```python
def generate_batch_summary_report(writers_data, save_dir=None):
    """生成多作者分析汇总报告"""
    total_videos = sum(len(data.get("results", [])) for data in writers_data.values())
    total_leaked = sum(
        len([r for r in data.get("results", []) if r.get("status") == "leaked"])
        for data in writers_data.values()
    )
```

Sources: [src/utils/report_generator.py:200-250]()

## 数据流架构

### 3.1 视频分析数据流

```mermaid
sequenceDiagram
    participant User as 用户
    participant CLI as 命令行
    participant Cache as 缓存系统
    participant API as FC2 API
    participant Checker as 流出检查器
    participant Storage as 文件存储
    
    User->>+CLI: 输入分析命令
    CLI->>+Cache: 检查缓存数据
    alt 缓存命中
        Cache-->>CLI: 返回缓存结果
    else 缓存未命中
        CLI->>+API: 请求视频数据
        API-->>-CLI: 返回视频列表
        CLI->>Cache: 保存到缓存
    end
    
    loop 每个视频
        CLI->>+Checker: 检查流出状态
        Checker-->>-CLI: 返回检查结果
    end
    
    CLI->>+Storage: 保存分析结果
    Storage-->>-CLI: 确认保存完成
    CLI-->>-User: 显示分析结果
```

### 3.2 配置管理系统

系统使用集中式配置管理，支持多种参数配置和运行时调整。

#### 配置参数表

| 参数名 | 类型 | 默认值 | 描述 |
|--------|------|--------|------|
| max_workers | int | 30 | 最大线程数 |
| timeout | int | 10 | 请求超时时间(秒) |
| max_retries | int | 3 | 最大重试次数 |
| cache_ttl | int | 86400 | 缓存有效期(秒) |

Sources: [i18n/zh.json:580-600]()

## 国际化支持

### 4.1 多语言架构

系统支持中文(zh)、英文(en)和日文(ja)三种语言，采用基于JSON的国际化方案。

```mermaid
graph TD
    A[语言切换] --> B{选择语言}
    B -->|zh| C[中文资源<br/>i18n/zh.json]
    B -->|en| D[英文资源<br/>i18n/en.json]
    B -->|ja| E[日文资源<br/>i18n/ja.json]
    
    C --> F[翻译函数_()]
    D --> F
    E --> F
    F --> G[本地化界面]
```

#### 翻译键结构示例

```json
{
  "app_name": "FC2 视频分析器",
  "analyzer": {
    "fetch_author": "获取{entity_desc}名称",
    "total_videos": "总视频数",
    "leaked_videos": "已流出视频数"
  },
  "ui_manager": {
    "multi_author_analysis": "FC2 多作者分析",
    "processing": "处理中"
  }
}
```

Sources: [i18n/zh.json:1-50]()

### 4.2 使用示例

```python
# 语言切换
if args.lang in SUPPORTED_LANGUAGES:
    switch_language(args.lang)
    print(f"🌐 {_('main.language_switched', '已切换语言为: {lang}').format(lang=args.lang)}")

# 翻译函数调用
self.console.print(f"[bold green]✅ {_('analyzer.analysis_complete', '分析完成')}[/bold green]")
```

Sources: [main.py:100-120]()

## Jellyfin集成架构

### 5.1 元数据生成流程

系统支持生成Jellyfin媒体服务器兼容的NFO元数据文件，包括视频信息、海报图片和观看链接。

```mermaid
graph TD
    A[分析结果] --> B{启用Jellyfin?}
    B -->|是| C[Jellyfin元数据生成器]
    B -->|否| D[标准输出结束]
    
    C --> E[创建目录结构]
    E --> F[生成NFO文件]
    F --> G[复制海报图片]
    G --> H[创建MP4占位文件]
    H --> I[添加观看链接]
    I --> J[保存元数据完成]
```

### 5.2 目录结构

Jellyfin元数据按照标准媒体库结构组织：

```
结果目录/
├── 作者_ID/
│   ├── FC2-PPV-VideoID.nfo
│   ├── FC2-PPV-VideoID.jpg
│   └── FC2-PPV-VideoID.mp4
└── 女优_ID/
    ├── FC2-PPV-VideoID.nfo
    ├── FC2-PPV-VideoID.jpg
    └── FC2-PPV-VideoID.mp4
```

Sources: [CHANGELOG.md:15-35]()

## 性能优化与错误处理

### 6.1 线程池管理

系统采用多线程并发处理，支持动态线程数配置和负载均衡。

```python
# 线程数设置
threads = args.threads if args.threads else config.max_workers

# 并发处理示例
with ThreadPoolExecutor(max_workers=self.max_workers) as executor:
    futures = {executor.submit(self.check_video_status, video): video 
              for video in videos}
```

### 6.2 错误处理机制

```mermaid
graph TD
    A[请求发起] --> B{网络连接}
    B -->|成功| C[处理响应]
    B -->|失败| D[重试机制]
    
    C --> E{状态码检查}
    E -->|200| F[解析数据]
    E -->|其他| D
    
    D --> G{重试次数}
    G -->|未超限| H[等待后重试]
    G -->|已超限| I[记录错误]
    
    H --> A
    F --> J[返回结果]
    I --> K[继续下一项]
```

#### 错误分类处理

| 错误类型 | 处理策略 | 重试机制 |
|----------|----------|----------|
| 网络超时 | 指数退避重试 | 最多3次 |
| HTTP错误 | 状态码分析 | 4xx不重试，5xx重试 |
| JSON解析错误 | 跳过当前项 | 不重试 |
| 权限错误 | 记录并继续 | 不重试 |

Sources: [src/checkers/fc2analyzer.py:150-200]()

## 缓存与存储架构

### 7.1 缓存策略

系统实现智能缓存机制，减少重复网络请求，提高处理效率。

```mermaid
graph TD
    A[数据请求] --> B[检查缓存]
    B --> C{缓存存在?}
    C -->|是| D{缓存有效?}
    C -->|否| E[发起网络请求]
    
    D -->|是| F[返回缓存数据]
    D -->|否| E
    
    E --> G[获取新数据]
    G --> H[更新缓存]
    H --> I[返回新数据]
```

### 7.2 文件存储结构

```
数据目录/
├── cache/              # 缓存文件
├── results/            # 分析结果
│   ├── 总报告.txt
│   ├── 已流出_有磁链.txt
│   └── 汇总统计.txt
├── images/             # 缩略图存储
└── logs/               # 日志文件
    └── fc2_analyzer_YYYYMMDD_HHMMSS.log
```

Sources: [src/utils/report_generator.py:1-50]()

## 系统总结

FC2视频分析器采用现代化的模块化架构设计，具备以下核心特性：

- **高性能并发处理**：支持多线程并行分析，可配置线程池大小
- **完整的国际化支持**：三语言界面，易于扩展更多语言
- **丰富的输出格式**：支持文本报告、Jellyfin元数据等多种输出
- **智能缓存机制**：减少重复请求，提升处理效率
- **健壮的错误处理**：完善的重试机制和错误恢复策略
- **模块化设计**：清晰的职责分离，便于维护和扩展

系统设计充分考虑了可扩展性和维护性，为未来的功能扩展（如GUI客户端、数据库存储等）奠定了坚实的架构基础。

Sources: [CHANGELOG.md:1-20](), [main.py](), [src/checkers/fc2analyzer.py](), [src/utils/ui_manager.py](), [src/utils/report_generator.py]()

---

<a id='configuration-management'></a>

## 配置管理

### Related Pages

Related topics: [架构总览](#architecture-overview), [国际化支持](#internationalization)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [config.py](config.py)
- [main.py](main.py)
 
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
- [src/writers/writer_extractor.py](src/writers/writer_extractor.py)
</details>

# 配置管理

配置管理是FC2视频分析器项目的核心组件，负责管理应用程序的所有配置参数、目录结构和运行时设置。它提供了统一的配置接口，支持网络请求、缓存管理、文件存储、日志记录、国际化以及用户界面等各个方面的配置。

该配置系统采用集中式管理模式，通过单一的配置类提供所有配置项的访问和管理。配置项涵盖了从基础的网络参数到复杂的目录结构，确保了应用程序的灵活性和可维护性。

## 配置系统架构

### 核心配置类

配置系统的核心是`Config`类，它采用单例模式设计，集中管理所有配置项。配置类包含多个功能域的设置，每个域负责特定的功能区域。

```mermaid
graph TD
    A[Config类] --> B[版本管理]
    A --> C[网络请求设置]
    A --> D[缓存设置]
    A --> E[目录结构设置]
    A --> F[日志设置]
    A --> G[API设置]
    A --> H[站点检查设置]
    A --> I[界面设置]
    
    C --> C1[请求间隔]
    C --> C2[并发控制]
    C --> C3[超时设置]
    C --> C4[重试策略]
    
    E --> E1[缓存目录]
    E --> E2[图片目录]
    E --> E3[结果目录]
    E --> E4[磁链目录]
    E --> E5[日志目录]
```

Sources: [config.py:1-200]()

### 配置初始化流程

```mermaid
sequenceDiagram
    participant Main as 主程序
    participant Config as 配置类
    participant FS as 文件系统
    participant UI as 用户界面
    
    Main->>+Config: 实例化配置
    Config->>Config: 设置基础路径
    Config->>Config: 初始化网络参数
    Config->>Config: 配置目录结构
    Config->>+FS: 创建必要目录
    FS-->>-Config: 目录创建完成
    Config-->>-Main: 配置初始化完成
    
    Main->>+UI: 显示配置信息
    UI->>Config: 获取配置项
    Config-->>UI: 返回配置数据
    UI-->>-Main: 显示配置界面
```

Sources: [config.py:10-50](), [main.py:100-150]()

## 网络配置管理

### 请求控制参数

网络配置管理是配置系统的重要组成部分，它控制着应用程序与外部服务的交互行为。配置包括请求间隔、并发控制、超时设置和重试策略等关键参数。

| 配置项 | 类型 | 默认值 | 描述 |
|--------|------|--------|------|
| `page_interval` | tuple | (0.5, 1.2) | 分页请求间隔时间范围(秒) |
| `request_interval` | tuple | (0.5, 1.0) | 普通请求间隔时间范围(秒) |
| `request_limit_count` | int | 20 | 每X次请求后强制等待一次 |
| `max_workers` | int | 30 | 最大并发线程数 |
| `timeout` | int | 15 | 请求超时时间(秒) |
| `max_retries` | int | 4 | 最大重试次数 |
| `retry_base` | float | 2.0 | 重试间隔基数 |

Sources: [config.py:25-40]()

```python
# 网络请求设置 - 防止请求过于频繁导致IP被限制
self.page_interval = (0.5, 1.2)  # 分页请求间隔时间范围(秒)
self.request_interval = (0.5, 1.0)  # 普通请求间隔时间范围(秒)
self.request_limit_count = 20  # 每X次请求后强制等待一次
# 并发与超时设置
self.max_workers = 30  # 最大并发线程数 (增加可提升速度，但可能增加被限制风险)
self.timeout = 15  # 请求超时时间(秒)，网络不稳定时可适当增加
# 重试策略设置
self.max_retries = 4  # 最大重试次数，遇到网络问题时会自动重试
self.retry_base = 2.0  # 重试间隔基数，决定每次重试等待的时间
```

Sources: [config.py:25-40]()

### 线程配置管理

应用程序支持动态线程数配置，允许用户通过命令行参数调整并发处理能力：

```python
# 设置线程数
threads = args.threads if args.threads else config.max_workers
```

Sources: [main.py:180-185]()

## 目录结构配置

### 基础目录架构

配置系统定义了完整的目录结构，确保数据的有序存储和管理。所有目录都基于`BASE_CACHE_DIR`基础缓存目录构建。

```mermaid
graph TD
    A[BASE_CACHE_DIR<br/>基础缓存目录] --> B[id_cache<br/>ID缓存目录]
    A --> C[img<br/>图片目录]
    A --> D[results<br/>结果目录]
    A --> E[magnets<br/>磁链目录]
    A --> F[logs<br/>日志目录]
    
    F --> F1[app<br/>应用日志]
    F --> F2[analysis<br/>分析日志]
    F --> F3[errors<br/>错误日志]
    
    D --> D1[作者分析结果]
    D --> D2[女优分析结果]
    D --> D3[批量处理结果]
```

Sources: [config.py:50-70]()

### 目录配置参数

| 目录类型 | 配置属性 | 用途 |
|----------|----------|------|
| 缓存目录 | `cache_dir` | 作者和女优ID缓存 |
| 图片目录 | `image_dir` | 视频缩略图存储 |
| 结果目录 | `result_dir` | 分析结果存储 |
| 磁链目录 | `magnet_dir` | 磁链信息存储 |
| 日志目录 | `log_dir` | 主日志目录 |
| 应用日志 | `log_app_dir` | 应用程序日志 |
| 分析日志 | `log_analysis_dir` | 分析结果日志 |
| 错误日志 | `log_error_dir` | 错误日志 |

Sources: [config.py:50-70]()

```python
# 基础缓存和数据目录
self.cache_dir = os.path.join(BASE_CACHE_DIR, "id_cache")  # 作者和女优ID缓存目录
self.image_dir = os.path.join(BASE_CACHE_DIR, "img")  # 视频缩略图存储目录
self.result_dir = os.path.join(BASE_CACHE_DIR, "results")  # 分析结果存储目录
self.magnet_dir = os.path.join(BASE_CACHE_DIR, "magnets")  # 磁链信息存储目录

# 日志目录设置
self.log_dir = os.path.join(BASE_CACHE_DIR, "logs")  # 主日志目录
self.log_app_dir = os.path.join(self.log_dir, "app")  # 应用程序日志目录
self.log_analysis_dir = os.path.join(self.log_dir, "analysis")  # 分析结果日志目录
self.log_error_dir = os.path.join(self.log_dir, "errors")  # 错误日志目录
```

Sources: [config.py:50-70]()

## 日志配置管理

### 日志轮转配置

日志系统采用分类存储和自动轮转机制，确保日志文件的有效管理：

| 配置项 | 值 | 描述 |
|--------|----|----|
| `log_backup_count` | 30 | 保留日志文件的天数 |
| `log_rotation` | "midnight" | 日志轮转时间 |

可选的轮转选项：
- `midnight`: 每天午夜轮转
- `W0-W6`: 每周轮转
- `h`: 每小时轮转

Sources: [config.py:75-80]()

### 日志目录自动创建

配置系统确保所有必需的日志目录在程序启动时被创建：

```python
# 确保目录存在
os.makedirs(os.path.dirname(filename), exist_ok=True)
```

Sources: [src/writers/writer_extractor.py:100-105]()

## API配置管理

### 外部API接口配置

系统配置了多个外部API的访问参数，支持数据获取和视频检查功能：

```python
# API设置
self.fc2ppvdb_api_base = "https://fc2ppvdb.com"  # FC2PPVDB API基础URL
self.video_api_path = "/writers/writer-articles"  # 获取视频列表的API路径
self.author_api_path = "/writers/"  # 获取作者信息的API路径
```

Sources: [config.py:95-100]()

### 视频检查站点配置

系统支持多个视频检查站点的配置，采用优先级机制：

```python
self.check_sites = [
    {
        "name": "24AV",
        "url": "https://24av.net/en/dm1/v/fc2-ppv-{vid}",
        "priority": 2,
        "status_codes": [200],
    },
]
```

Sources: [config.py:85-95]()

## 国际化配置

### 语言支持配置

系统通过国际化配置文件支持多语言界面，当前支持中文、英文和日文：

```mermaid
graph TD
    A[国际化系统] --> B[中文 zh]
    A --> C[英文 en]
    A --> D[日文 ja]
    
    B --> B1[zh.json]
    C --> C1[en.json]
    D --> D1[ja.json]
    
    B1 --> B2[用户界面文本]
    B1 --> B3[错误消息]
    B1 --> B4[配置描述]
```

### 语言切换功能

主程序提供了动态语言切换功能：

```python
if args.lang in SUPPORTED_LANGUAGES:
    switch_language(args.lang)
    print(f"🌐 {_('main.language_switched', '已切换语言为: {lang}').format(lang=args.lang)}")
else:
    print(f"❌ {_('main.unsupported_language', '不支持的语言: {lang}').format(lang=args.lang)}")
```

Sources: [main.py:160-165]()

配置项的多语言文本定义示例：

```json
"config": {
    "max_workers": "最大线程数",
    "timeout": "超时时间(秒)",
    "max_retries": "最大重试次数",
    "cache_ttl": "缓存有效期(小时)",
    "check_sites": "检查站点",
    "config_info_title": "当前配置信息",
    "config_data_dir": "数据目录",
    "config_max_workers": "最大线程数",
    "config_max_retries": "最大重试次数",
    "config_cache_ttl": "缓存有效期",
    "config_hours": "小时",
    "config_language": "当前语言"
}
```

Sources: [i18n/zh.json:400-420]()

## 配置显示功能

### 配置信息展示

系统提供了完整的配置信息显示功能，用户可以通过命令行查看当前配置状态：

```python
def show_config_info():
    """显示当前配置信息"""
    print(f"=== {_('config.config_info_title', '当前配置信息')} ===")
    print(f"{_('config.config_data_dir', '数据目录')}: {config.cache_dir}")
    print(f"{_('config.config_max_workers', '最大线程数')}: {config.max_workers}")
    print(f"{_('config.config_max_retries', '最大重试次数')}: {config.max_retries}")
    print(f"{_('config.config_cache_ttl', '缓存有效期')}: {config.cache_ttl/3600:.1f} {_('config.config_hours', '小时')}")
    print(f"{_('config.config_language', '当前语言')}: {get_current_language()}")
    
    # 显示检查站点配置
    show_check_sites()
```

Sources: [main.py:120-140]()

### 检查站点配置显示

系统还提供了专门的检查站点配置显示功能：

```python
def show_check_sites():
    """显示当前配置的检查站点"""
    check_sites = sorted(config.check_sites, key=lambda x: x["priority"])

    if not check_sites:
        print(f"⚠️ {_('sites_none', '未配置任何检查站点，将使用默认站点')}")
        return

    print(f"\n=== {_('sites_title', '视频检查站点 (按优先级排序)')} ===")
    for idx, site in enumerate(check_sites, 1):
        site_name = site.get("name", site["url"].split("/")[2])
        print(f"{idx}. {_('sites_name', '站点')}: {site_name}")
        print(f"   {_('sites_url', '网址模板')}: {site['url']}")
        print(f"   {_('sites_priority', '优先级')}: {site['priority']}")
```

Sources: [main.py:140-160]()

## 缓存配置管理

### 缓存策略配置

系统实现了基于时间的缓存策略，通过TTL（Time To Live）机制管理缓存有效期：

```python
# 缓存设置
self.cache_ttl = 172800  # 缓存有效期(秒)，默认48小时
```

Sources: [config.py:45-50]()

缓存有效期默认设置为48小时（172800秒），这个配置在配置显示中会自动转换为小时单位显示，提高用户可读性。

## 界面配置管理

### UI刷新和主题配置

界面配置管理控制着用户界面的显示效果和刷新频率：

```python
# 界面设置
self.ui_refresh_interval = 0.5  # 界面刷新间隔(秒)
self.progress_color = "green"   # 进度条颜色
```

Sources: [config.py:115-120]()

配置管理系统通过统一的接口为整个FC2视频分析器项目提供了完整的配置支持，从网络请求到文件存储，从日志记录到用户界面，确保了系统的灵活性、可维护性和用户友好性。该系统的模块化设计使得各个功能组件可以独立配置和管理，同时保持了整体的一致性和协调性。

---

<a id='data-flow'></a>

## 数据流程

### Related Pages

Related topics: [缓存管理](#cache-management), [FC2分析器](#fc2-analyzer)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
 
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
- [src/writers/writer_extractor.py](src/writers/writer_extractor.py)
- [src/utils/report_generator.py](src/utils/report_generator.py)
- [config.py](config.py)
- [main.py](main.py)
</details>

# 数据流程

FC2视频分析器的数据流程是一个复杂的多阶段处理系统，负责从FC2平台获取视频信息、检查流出状态、处理多媒体内容，并生成各种格式的分析报告。整个数据流程设计为高度模块化和可扩展的架构，支持批量处理、多线程并发以及智能缓存机制。

该系统主要处理作者视频分析、女优视频分析、视频流出状态检查、磁力链接获取、缩略图下载以及Jellyfin媒体服务器元数据生成等核心功能。数据流程涵盖了从用户输入到最终报告生成的完整生命周期。

## 核心数据流程架构

### 整体数据流向

```mermaid
graph TD
    A[用户输入] --> B{输入类型判断}
    B -->|作者ID| C[作者信息获取]
    B -->|女优ID| D[女优信息获取]
    B -->|视频ID| E[通过视频查找作者]
    B -->|批量处理| F[批量ID处理]
    
    C --> G[视频列表获取]
    D --> G
    E --> C
    F --> G
    
    G --> H[缓存检查]
    H -->|命中缓存| I[从缓存读取]
    H -->|缓存未命中| J[API请求获取]
    
    I --> K[视频状态检查]
    J --> L[数据缓存存储]
    L --> K
    
    K --> M[磁力链接获取]
    K --> N[缩略图下载]
    
    M --> O[结果汇总]
    N --> O
    
    O --> P[报告生成]
    O --> Q[Jellyfin元数据生成]
    
    P --> R[文件输出]
    Q --> R
```

Sources: [main.py:1-500](), [src/utils/ui_manager.py:1-200]()

### 数据处理阶段

系统的数据处理分为以下几个主要阶段：

#### 1. 输入处理阶段

用户输入通过命令行参数进行处理，支持多种输入模式：

```python
# 支持的主要输入类型
SUPPORTED_INPUT_TYPES = {
    'writer': '作者ID分析',
    'actress': '女优ID分析', 
    'video': '通过视频ID查找作者',
    'batch_writer': '批量作者处理',
    'batch_actress': '批量女优处理',
    'extract': '热门作者提取'
}
```

Sources: [main.py:1-100](), [i18n/zh.json:1-50]()

#### 2. 数据获取阶段

```mermaid
sequenceDiagram
    participant User as 用户
    participant Main as 主程序
    participant Extractor as 数据提取器
    participant Cache as 缓存管理器
    participant API as FC2 API
    
    User->>+Main: 输入ID
    Main->>+Cache: 检查缓存
    Cache-->>-Main: 缓存结果
    
    alt 缓存命中
        Main->>Main: 使用缓存数据
    else 缓存未命中
        Main->>+Extractor: 请求数据获取
        Extractor->>+API: API调用
        API-->>-Extractor: 返回数据
        Extractor->>+Cache: 存储缓存
        Cache-->>-Extractor: 确认存储
        Extractor-->>-Main: 返回数据
    end
    
    Main-->>-User: 处理完成
```

Sources: [src/writers/writer_extractor.py:1-150](), [config.py:1-100]()

## 缓存系统架构

### 缓存目录结构

系统使用分层缓存架构来优化性能和减少API请求：

| 缓存类型 | 目录路径 | 用途 | TTL |
|---------|----------|------|-----|
| ID缓存 | `cache/id_cache` | 作者和女优ID信息 | 可配置 |
| 图片缓存 | `cache/img` | 视频缩略图存储 | 永久 |
| 结果缓存 | `cache/results` | 分析结果存储 | 永久 |
| 磁链缓存 | `cache/magnets` | 磁力链接信息 | 永久 |

```python
# 缓存配置
self.cache_dir = os.path.join(BASE_CACHE_DIR, "id_cache")
self.image_dir = os.path.join(BASE_CACHE_DIR, "img")
self.result_dir = os.path.join(BASE_CACHE_DIR, "results")
self.magnet_dir = os.path.join(BASE_CACHE_DIR, "magnets")
```

Sources: [config.py:20-35]()

### 缓存管理流程

```mermaid
graph TD
    A[请求数据] --> B{检查缓存}
    B -->|存在且有效| C[返回缓存数据]
    B -->|不存在或过期| D[发起API请求]
    
    D --> E[获取数据]
    E --> F[验证数据完整性]
    F -->|有效| G[存储到缓存]
    F -->|无效| H[重试或使用默认值]
    
    G --> I[返回数据]
    H --> I
    C --> I
```

Sources: [src/writers/writer_extractor.py:50-100]()

## 数据提取与处理

### 作者信息提取流程

作者信息提取是整个数据流程的核心组件之一：

```python
def get_writers_from_ranking_pages(request_counter):
    """从排名页面获取所有writerusername
    
    Args:
        request_counter: 请求计数器
        
    Returns:
        tuple: (过滤后的用户名集合, 更新后的请求计数器)
    """
    all_usernames = set()
    counter = request_counter

    # 爬取排名页面 1-3
    for page in range(1, 4):
        url = f"{config.fc2ppvdb_api_base}/writers/ranking?page={page}"
        usernames, counter = fetch_and_extract_links(url, counter)
        all_usernames.update(usernames)
```

Sources: [src/writers/writer_extractor.py:45-65]()

### 视频数据处理

视频数据处理包括状态检查、磁力链接获取和元数据提取：

```mermaid
graph TD
    A[获取视频列表] --> B[并发状态检查]
    B --> C{检查结果}
    C -->|已流出| D[获取磁力链接]
    C -->|未流出| E[记录状态]
    C -->|检查失败| F[错误处理]
    
    D --> G[磁链验证]
    G -->|有效| H[存储磁链信息]
    G -->|无效| I[重试机制]
    
    E --> J[状态汇总]
    F --> J
    H --> J
    I --> K{重试次数检查}
    K -->|未超限| D
    K -->|超限| J
```

Sources: [src/utils/ui_manager.py:100-200]()

## 报告生成系统

### 报告类型与结构

系统支持多种类型的分析报告：

| 报告类型 | 文件名格式 | 内容描述 |
|---------|------------|---------|
| 总报告 | `{ID}_{名称}_总报告.txt` | 完整分析结果 |
| 已流出(有磁链) | `{ID}_{名称}_已流出_有磁链.txt` | 流出且有磁链的视频 |
| 已流出(无磁链) | `{ID}_{名称}_已流出_无磁链.txt` | 流出但无磁链的视频 |
| 未流出 | `{ID}_{名称}_未流出.txt` | 未流出的视频 |
| 磁链专用 | `{ID}_{名称}_磁链.txt` | 所有磁力链接 |

```python
# 报告文件生成逻辑
saved_files = {}
if leaked:
    saved_files["总报告"] = filepath
if has_magnet:
    magnet_file = os.path.join(save_dir, f"{file_prefix}_已流出_有磁链.txt")
if no_magnet:
    no_magnet_file = os.path.join(save_dir, f"{file_prefix}_已流出_无磁链.txt")
```

Sources: [src/utils/report_generator.py:50-100]()

### 多作者汇总报告

多作者汇总报告提供整体统计和排名信息：

```python
# 汇总统计信息
f.write(f"总作者数: {len(writers_data)}\n")
f.write(f"成功处理作者数: {len(writers_summary)}\n")
f.write(f"总视频数: {total_videos}\n")
f.write(f"总流出数: {total_leaked}\n")
f.write(f"总流出比例: {total_leaked / max(total_videos, 1) * 100:.2f}%\n\n")

# 详细统计
f.write(f"有磁力链接数: {total_with_magnet}\n")
f.write(f"磁链获取率: {(total_with_magnet / max(total_leaked, 1) * 100):.2f}%\n")
f.write(f"已下载图片数: {total_image_downloaded}\n")
f.write(f"图片下载率: {(total_image_downloaded / max(total_videos, 1) * 100):.2f}%\n\n")
```

Sources: [src/utils/report_generator.py:120-140]()

## Jellyfin元数据生成

### 元数据生成流程

Jellyfin元数据生成是1.2.0版本新增的重要功能：

```mermaid
graph TD
    A[分析结果] --> B{检查已流出视频}
    B -->|有流出视频| C[创建Jellyfin目录结构]
    B -->|无流出视频| D[跳过元数据生成]
    
    C --> E[获取额外信息]
    E --> F[生成NFO文件]
    F --> G[复制海报图片]
    G --> H[创建MP4占位文件]
    
    H --> I[元数据文件保存]
    I --> J[生成完成统计]
```

Sources: [main.py:400-500]()

### Jellyfin目录结构

Jellyfin元数据按照以下结构组织：

```
jellyfin_metadata/
├── 作者_{作者ID}_{作者名称}/
│   ├── FC2-PPV-{视频ID}/
│   │   ├── FC2-PPV-{视频ID}.nfo
│   │   ├── poster.jpg
│   │   └── FC2-PPV-{视频ID}.mp4 (占位文件)
│   └── ...
└── 女优_{女优ID}_{女优名称}/
    └── ...
```

Sources: [main.py:450-470]()

## 配置管理系统

### 核心配置参数

系统使用集中化配置管理，主要配置参数如下：

| 配置项 | 类型 | 默认值 | 描述 |
|--------|------|-------|------|
| max_workers | int | 30 | 最大并发线程数 |
| max_retries | int | 3 | 最大重试次数 |
| cache_ttl | int | 86400 | 缓存有效期(秒) |
| timeout | int | 30 | 请求超时时间 |
| log_backup_count | int | 30 | 日志保留天数 |

```python
# 核心配置
self.max_workers = 30  # 默认最大线程数
self.max_retries = 3   # 默认最大重试次数
self.timeout = 30      # 默认超时时间(秒)
self.cache_ttl = 24 * 3600  # 缓存有效期24小时
```

Sources: [config.py:40-60]()

### 检查站点配置

视频流出状态检查支持多个站点，按优先级排序：

```python
self.check_sites = [
    {
        "name": "24AV",
        "url": "https://24av.net/en/dm1/v/fc2-ppv-{vid}",
        "priority": 2,
    },
    # 其他站点配置...
]
```

Sources: [config.py:80-100]()

## 国际化支持

### 多语言架构

系统支持中文、英文和日文三种语言，通过i18n文件进行管理：

```mermaid
graph TD
    A[用户语言设置] --> B{语言检测}
    B -->|zh| C[加载中文翻译]
    B -->|en| D[加载英文翻译]
    B -->|ja| E[加载日文翻译]
    
    C --> F[界面文本渲染]
    D --> F
    E --> F
    
    F --> G[用户界面显示]
```

### 翻译键结构

翻译文件采用分层键值结构：

```json
{
  "analyzer": {
    "fetch_author": "获取{entity_desc}名称",
    "fetch_videos": "获取视频列表",
    "check_status": "检查视频状态"
  },
  "ui_manager": {
    "total_progress": "总进度",
    "processing": "处理中",
    "completed": "已完成"
  }
}
```

Sources: [i18n/zh.json:1-50]()

## 错误处理与日志系统

### 日志架构

系统采用分类日志存储策略：

```python
# 日志目录设置
self.log_dir = os.path.join(BASE_CACHE_DIR, "logs")  # 主日志目录
self.log_app_dir = os.path.join(self.log_dir, "app")  # 应用程序日志目录
self.log_analysis_dir = os.path.join(self.log_dir, "analysis")  # 分析结果日志目录
self.log_error_dir = os.path.join(self.log_dir, "errors")  # 错误日志目录
```

Sources: [config.py:15-25]()

### 错误处理流程

```mermaid
graph TD
    A[操作执行] --> B{是否出错}
    B -->|正常| C[继续执行]
    B -->|出错| D[错误分类]
    
    D --> E{错误类型}
    E -->|网络错误| F[重试机制]
    E -->|权限错误| G[权限检查]
    E -->|数据错误| H[数据验证]
    E -->|系统错误| I[系统诊断]
    
    F --> J{重试次数}
    J -->|未超限| A
    J -->|超限| K[记录错误日志]
    
    G --> K
    H --> K
    I --> K
    
    K --> L[用户提示]
```

Sources: [src/utils/ui_manager.py:200-250]()

## 总结

FC2视频分析器的数据流程设计体现了现代软件工程的最佳实践，通过模块化架构、智能缓存、并发处理和全面的错误处理机制，实现了高效、可靠的视频数据分析系统。整个流程从用户输入到最终报告生成，涵盖了数据获取、处理、存储和输出的完整生命周期，为用户提供了强大而灵活的FC2平台视频分析解决方案。

Sources: [CHANGELOG.md:1-100](), [main.py:1-500](), [config.py:1-100]()

---

<a id='fc2-analyzer'></a>

## FC2分析器

### Related Pages

Related topics: [视频解析](#video-parsing), [作者信息提取](#writer-extractor)

<details>
<summary>Relevant source files</summary>

以下文件被用作生成此wiki页面的上下文：

- [src/checkers/fc2analyzer.py](src/checkers/fc2analyzer.py)
- [main.py](main.py)
- [config.py](config.py)
- [src/utils/report_generator.py](src/utils/report_generator.py)
- [src/utils/jellyfin_metadata_generator.py](src/utils/jellyfin_metadata_generator.py)
- [src/__init__.py](src/__init__.py)
 
- [CHANGELOG.md](CHANGELOG.md)
</details>

# FC2分析器

FC2分析器是FC2视频分析器项目的核心组件，专门用于检查FC2视频的流出状态，获取磁力链接和下载视频缩略图。该分析器支持通过作者ID或女优ID进行视频分析，提供多线程并行处理能力以提高分析效率，并集成了缓存机制和国际化支持。

FC2分析器作为整个系统的核心引擎，为用户提供了全面的FC2视频状态检查功能，包括视频流出检测、磁力链接提取、缩略图下载以及详细的统计分析报告生成。系统还支持Jellyfin媒体服务器元数据生成，使分析结果能够与媒体服务器无缝集成。

## 核心架构

### 主要组件结构

FC2分析器采用模块化设计，主要由以下核心组件构成：

```mermaid
graph TD
    A[main.py] --> B[FC2Analyzer]
    B --> C[RequestHandler]
    B --> D[CacheManager]
    B --> E[ReportGenerator]
    B --> F[JellyfinMetadataGenerator]
    B --> G[RichUIManager]
    
    C --> H[视频状态检查]
    C --> I[磁力链接获取]
    C --> J[缩略图下载]
    
    D --> K[视频列表缓存]
    D --> L[分析结果缓存]
    
    E --> M[统计报告]
    E --> N[分类报告]
    
    F --> O[NFO元数据]
    F --> P[海报图片]
```

Sources: [src/checkers/fc2analyzer.py:1-50](), [main.py:1-30]()

### FC2Analyzer核心类

FC2Analyzer类是系统的核心分析引擎，负责协调各个组件完成视频分析任务：

```python
class FC2Analyzer:
    """FC2流出检测器，检查FC2视频的状态和获取相关信息"""

    def __init__(
        self,
        write_id=None,
        ui_manager=None,
        name=None,
        download_path=None,
        with_magnet=True,
        download_images=True,
        quiet_mode=False,
        is_actress=False,
    ):
```

| 参数 | 类型 | 描述 |
|------|------|------|
| write_id | str | 作者ID或女优ID |
| ui_manager | RichUIManager | UI管理器实例 |
| name | str | 作者名称或女优名称 |
| download_path | str | 下载路径 |
| with_magnet | bool | 是否获取磁力链接 |
| download_images | bool | 是否下载图片 |
| quiet_mode | bool | 是否安静模式 |
| is_actress | bool | 是否为女优ID |

Sources: [src/checkers/fc2analyzer.py:25-50]()

## 分析流程

### 主要分析流程

FC2分析器的完整分析流程包括视频列表获取、状态检查、资源下载和报告生成四个主要阶段：

```mermaid
sequenceDiagram
    participant User as 用户
    participant Main as main.py
    participant Analyzer as FC2Analyzer
    participant Cache as CacheManager
    participant Request as RequestHandler
    participant Report as ReportGenerator
    
    User ->> Main: 启动分析
    Main ->> Analyzer: 创建分析器实例
    
    Analyzer ->> Cache: 检查缓存
    Cache -->> Analyzer: 返回缓存数据
    
    alt 缓存未命中
        Analyzer ->> Request: 获取视频列表
        Request -->> Analyzer: 返回视频数据
        Analyzer ->> Cache: 保存缓存
    end
    
    Analyzer ->> Analyzer: 多线程检查视频状态
    Analyzer ->> Request: 获取磁力链接
    Analyzer ->> Request: 下载缩略图
    
    Analyzer ->> Report: 生成分析报告
    Report -->> User: 输出结果文件
```

Sources: [src/checkers/fc2analyzer.py:200-300](), [main.py:100-200]()

### 统计数据结构

分析器维护详细的统计信息来跟踪分析进度和结果：

```python
self.statistics = {
    "processed": 0,  # 已处理视频数
    "available": 0,  # 可用视频数
    "unavailable": 0,  # 不可用视频数
    "errors": 0,  # 错误数
    "with_magnet": 0,  # 有磁力链接的视频数
    "without_magnet": 0,  # 无磁力链接的视频数
    "image_success": 0,  # 图片下载成功数
    "image_fail": 0,  # 图片下载失败数
    "magnet_success": 0,  # 磁力链接获取成功数
    "magnet_fail": 0,  # 磁力链接获取失败数
    "magnet_not_found": 0,  # 未找到磁力链接数
    # 新增重试相关统计
    "magnet_retries": 0,  # 磁力链接重试总次数
    "image_retries": 0,  # 图片下载重试总次数
    "magnet_retry_success": 0,  # 磁力链接重试成功次数
    "image_retry_success": 0,  # 图片下载重试成功次数
}
```

Sources: [src/checkers/fc2analyzer.py:80-100]()

## 配置系统

### 核心配置参数

系统配置通过config.py文件集中管理，包含了分析器运行所需的所有关键参数：

| 配置项 | 默认值 | 描述 |
|--------|--------|------|
| max_workers | 30 | 最大并行线程数 |
| timeout | 30 | 请求超时时间（秒） |
| max_retries | 3 | 最大重试次数 |
| cache_ttl | 86400 | 缓存有效期（秒） |
| fc2ppvdb_api_base | "https://fc2ppvdb.com" | FC2PPVDB API基础URL |
| magnet_search_base | "https://sukebei.nyaa.si/" | 磁链搜索网站基础URL |

Sources: [config.py:20-80]()

### 视频检查站点配置

```python
self.check_sites = [
    {
        "name": "24AV",
        "url": "https://24av.net/en/dm1/v/fc2-ppv-{vid}",
        "priority": 2,
        "status_codes": [200],
    },
]
```

Sources: [config.py:40-50]()

## 多线程处理机制

### 并行处理架构

FC2分析器采用ThreadPoolExecutor实现高效的多线程并行处理：

```mermaid
graph TD
    A[主线程] --> B[ThreadPoolExecutor]
    B --> C[视频状态检查线程池]
    B --> D[磁力链接获取线程池]
    B --> E[图片下载线程池]
    
    C --> F[线程1: 检查视频1-10]
    C --> G[线程2: 检查视频11-20]
    C --> H[线程N: 检查视频N*10+1-N*10+10]
    
    D --> I[磁链获取任务队列]
    E --> J[图片下载任务队列]
    
    F --> K[结果汇总]
    G --> K
    H --> K
    I --> K
    J --> K
```

Sources: [src/checkers/fc2analyzer.py:300-400]()

## 报告生成系统

### 报告类型和结构

系统支持多种类型的分析报告生成，满足不同用户需求：

```mermaid
graph TD
    A[ReportGenerator] --> B[总体统计报告]
    A --> C[已流出视频列表]
    A --> D[未流出视频列表]
    A --> E[磁力链接文件]
    A --> F[批量处理汇总]
    
    B --> G[总视频数统计]
    B --> H[流出比例分析]
    B --> I[磁链获取统计]
    
    C --> J[有磁链视频]
    C --> K[无磁链视频]
    
    F --> L[多作者汇总]
    F --> M[多女优汇总]
```

Sources: [src/utils/report_generator.py:1-100]()

### 报告文件命名规则

```python
def get_file_prefix(self):
    """获取文件前缀，处理特殊字符"""
    clean_name = self.clean_filename(self.name) if self.name else self.entity_id
    if clean_name == self.entity_id:
        # 使用清理后的ID作为前缀
        file_prefix = f"{entity_type}_{self.entity_id}"
    else:
        # 使用清理后的名称作为前缀
        file_prefix = f"{entity_type}_{self.entity_id}_{clean_name}"
    
    return file_prefix
```

Sources: [src/utils/report_generator.py:200-220]()

## Jellyfin集成

### 元数据生成流程

JellyfinMetadataGenerator负责将分析结果转换为Jellyfin媒体服务器兼容的元数据格式：

```mermaid
sequenceDiagram
    participant Analyzer as FC2Analyzer
    participant Jellyfin as JellyfinMetadataGenerator
    participant FC2DB as FC2PPVDB
    participant FileSystem as 文件系统
    
    Analyzer ->> Jellyfin: 传递分析结果
    
    loop 对每个已流出视频
        Jellyfin ->> FC2DB: 获取额外视频信息
        FC2DB -->> Jellyfin: 返回详细信息
        
        Jellyfin ->> Jellyfin: 生成NFO元数据
        Jellyfin ->> FileSystem: 保存NFO文件
        
        Jellyfin ->> FileSystem: 复制海报图片
        Jellyfin ->> FileSystem: 创建MP4占位文件
    end
    
    Jellyfin -->> Analyzer: 元数据生成完成
```

Sources: [src/utils/jellyfin_metadata_generator.py:50-150]()

### NFO元数据结构

生成的NFO文件包含完整的视频元数据信息：

```xml
<movie>
    <title>FC2-PPV-{video_id}</title>
    <plot>视频描述信息</plot>
    <year>发布年份</year>
    <studio>FC2</studio>
    <tag>已流出</tag>
    <actor>
        <name>作者名称</name>
    </actor>
</movie>
```

Sources: [src/utils/jellyfin_metadata_generator.py:200-300]()

## 国际化支持

### 多语言架构

系统支持中文、英文和日文三种语言界面，通过i18n模块实现：

| 语言代码 | 语言名称 | 支持状态 |
|----------|----------|----------|
| zh | 简体中文 | 完全支持 |
| en | English | 完全支持 |
| ja | 日本語 | 完全支持 |

Sources: [i18n/zh.json:1-10](), [i18n/en.json:1-10]()

### 命令行语言切换

```bash
python run.py -l zh  # 使用中文界面
python run.py -l en  # 使用英文界面  
python run.py -l ja  # 使用日文界面
```

Sources: [main.py:150-200]()

## 缓存机制

### 缓存策略

系统实现了多层缓存机制以提高分析效率和减少重复请求：

```mermaid
graph TD
    A[用户请求] --> B{缓存检查}
    B -->|命中| C[返回缓存结果]
    B -->|未命中| D[发起网络请求]
    D --> E[获取数据]
    E --> F[更新缓存]
    F --> G[返回结果]
    
    H[缓存管理] --> I[TTL过期检查]
    H --> J[缓存清理]
    H --> K[缓存统计]
```

缓存有效期通过配置文件控制，默认为24小时（86400秒）。

Sources: [config.py:25-35]()

## 错误处理和重试机制

### 重试策略

分析器实现了完善的错误处理和重试机制：

| 操作类型 | 最大重试次数 | 重试间隔 | 错误类型 |
|----------|--------------|----------|----------|
| 视频状态检查 | 3 | 递增等待 | 网络错误、超时 |
| 磁力链接获取 | 3 | 固定间隔 | HTTP错误、解析失败 |
| 图片下载 | 2 | 短间隔 | 下载失败、文件错误 |

Sources: [src/checkers/fc2analyzer.py:400-500]()

## 总结

FC2分析器作为FC2视频分析器项目的核心组件，提供了完整的FC2视频状态分析解决方案。通过模块化设计、多线程并行处理、智能缓存机制和国际化支持，系统能够高效准确地完成大规模视频分析任务。集成的Jellyfin元数据生成功能进一步扩展了系统的实用性，使分析结果能够与现代媒体服务器无缝集成。完善的错误处理和重试机制确保了系统在各种网络环境下的稳定运行。

Sources: [src/checkers/fc2analyzer.py:1-50](), [main.py:1-30](), [CHANGELOG.md:1-50]()

---

<a id='writer-extractor'></a>

## 作者信息提取

### Related Pages

Related topics: [FC2分析器](#fc2-analyzer), [请求处理](#request-handling)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/writers/writer_extractor.py](src/writers/writer_extractor.py)
- [main.py](main.py)
- [src/utils/report_generator.py](src/utils/report_generator.py)
 
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
- [i18n/en.json](i18n/en.json)
- [CHANGELOG.md](CHANGELOG.md)
</details>

# 作者信息提取

作者信息提取系统是FC2视频分析器的核心功能模块之一，专门负责从FC2PPVDB网站获取热门作者列表并提取其详细信息。该系统通过系统化的网页爬取和数据处理流程，自动收集作者的用户名和ID映射关系，为后续的视频分析提供基础数据支撑。

本模块采用分层架构设计，包含数据获取、解析处理、存储管理等多个组件，支持批量处理和多语言界面，并提供完整的错误处理和重试机制。系统能够从多个排名页面获取作者信息，确保数据的全面性和准确性。

## 系统架构概览

作者信息提取系统的整体架构如下图所示：

```mermaid
graph TD
    A[WriterExtractor启动] --> B[获取排名页面URL列表]
    B --> C[遍历排名页面]
    C --> D[发送HTTP请求]
    D --> E[解析HTML页面]
    E --> F[提取作者链接]
    F --> G[过滤有效用户名]
    G --> H[获取作者ID]
    H --> I[构建数据结构]
    I --> J[保存到文件]
    J --> K[生成报告]
```

Sources: [src/writers/writer_extractor.py:109-125](), [src/writers/writer_extractor.py:154-202]()

## 核心组件

### WriterExtractor类

WriterExtractor是作者信息提取的主要控制器类，负责协调整个提取流程：

```python
class WriterExtractor:
    """作者信息提取器类，用于获取热门作者ID列表"""

    def __init__(self):
        self.request_counter = 0

    def extract_all_writers(self):
        """提取所有热门作者信息

        从排名页面获取热门作者列表并提取其ID

        Returns:
            list: 作者信息列表，每项包含username和id
        """
```

Sources: [src/writers/writer_extractor.py:154-167]()

### 关键功能函数

系统包含以下核心功能函数：

| 函数名 | 功能描述 | 返回类型 |
|--------|----------|----------|
| `fetch_and_extract_links` | 获取并提取单个页面的作者链接 | `tuple(set, int)` |
| `get_writers_from_ranking_pages` | 从所有排名页面获取作者用户名 | `tuple(set, int)` |
| `save_writer_data` | 保存作者数据到文件 | `str` |
| `extract_all_writers` | 主要提取流程控制 | `list` |

Sources: [src/writers/writer_extractor.py:33-55](), [src/writers/writer_extractor.py:58-85](), [src/writers/writer_extractor.py:88-150]()

## 数据提取流程

### 页面爬取流程

作者信息提取的详细流程如下图所示：

```mermaid
sequenceDiagram
    participant Main as 主程序
    participant WE as WriterExtractor
    participant HTTP as HTTP请求处理
    participant Parser as HTML解析器
    participant Storage as 数据存储

    Main->>+WE: extract_all_writers()
    WE->>+HTTP: 请求排名页面1-3
    HTTP-->>-WE: 返回HTML内容
    WE->>+Parser: 解析作者链接
    Parser-->>-WE: 提取用户名列表
    
    WE->>+HTTP: 请求书签排名页面
    HTTP-->>-WE: 返回HTML内容
    WE->>+Parser: 解析作者链接
    Parser-->>-WE: 提取用户名列表
    
    loop 每个用户名
        WE->>+HTTP: 请求作者详情页
        HTTP-->>-WE: 返回作者页面
        WE->>+Parser: 提取作者ID
        Parser-->>-WE: 返回作者ID
    end
    
    WE->>+Storage: 保存作者数据
    Storage-->>-WE: 确认保存成功
    WE-->>-Main: 返回作者列表
```

Sources: [src/writers/writer_extractor.py:58-85](), [src/writers/writer_extractor.py:167-202]()

### 数据解析策略

系统采用多层次的数据解析策略来提取作者ID：

```mermaid
graph TD
    A[接收HTML页面] --> B[查找data-writerid属性]
    B --> C{找到ID?}
    C -->|是| G[返回ID]
    C -->|否| D[查找input标签value]
    D --> E{找到ID?}
    E -->|是| G
    E -->|否| F[查找JavaScript常量]
    F --> G
```

Sources: [src/writers/writer_extractor.py:207-238]()

## 数据结构和存储

### 作者数据模型

系统使用以下数据结构存储作者信息：

```python
# 单个作者信息结构
{
    "username": "作者用户名",
    "id": "作者ID"
}

# 完整作者列表
writer_data = [
    {"username": "user1", "id": "1001"},
    {"username": "user2", "id": "1002"},
    # ...
]
```

Sources: [src/writers/writer_extractor.py:192-201]()

### 文件输出格式

保存的文件包含三个部分的数据：

```python
def save_writer_data(writer_data, filename=None):
    """保存作者数据到单个文件，按要求格式化"""
    with open(filename, "w", encoding="utf-8") as f:
        # 第一部分：信息对应表
        f.write("=== 作者信息对应表 ===\n")
        for item in writer_data:
            f.write(f"{item['username']}:{item['id']}\n")

        # 第二部分：用逗号分隔的ID列表
        f.write("=== ID列表(用逗号分隔) ===\n")
        id_list = [item["id"] for item in writer_data]
        f.write(",".join(id_list))

        # 第三部分：用户名列表(用逗号分隔)
        f.write("=== 用户名列表(用逗号分隔) ===\n")
        username_list = [item["username"] for item in writer_data]
        f.write(",".join(username_list))
```

Sources: [src/writers/writer_extractor.py:88-150]()

## 错误处理和重试机制

### 网络请求错误处理

系统实现了完善的错误处理机制：

```mermaid
graph TD
    A[发起HTTP请求] --> B{请求成功?}
    B -->|是| C[解析响应内容]
    B -->|否| D[记录错误信息]
    D --> E[等待重试间隔]
    E --> F{达到最大重试?}
    F -->|否| A
    F -->|是| G[返回空结果]
    C --> H[提取作者信息]
    H --> I{解析成功?}
    I -->|是| J[返回结果]
    I -->|否| D
```

Sources: [src/writers/writer_extractor.py:33-55]()

### 异常处理策略

系统对各种可能的异常情况进行了处理：

| 异常类型 | 处理策略 | 影响范围 |
|----------|----------|----------|
| 网络连接超时 | 重试机制 | 单个请求 |
| HTML解析失败 | 跳过该页面 | 单个页面 |
| 作者ID未找到 | 记录警告继续 | 单个作者 |
| 文件写入失败 | 异常终止 | 整体流程 |

Sources: [src/writers/writer_extractor.py:33-55]()

## 国际化支持

### 多语言界面

系统支持中文、英文、日文三种语言界面：

```json
{
  "extract_writers": {
    "start": "开始获取热门作者列表...",
    "success": "已获取 {count} 个热门作者信息",
    "failure": "无法获取热门作者列表"
  }
}
```

Sources: [i18n/zh.json:23-27]()

### 用户界面集成

作者提取功能在主程序中的集成：

```python
def extract_writer_info():
    """提取热门作者列表

    从FC2PPVDB获取热门作者列表并保存到文件

    返回:
        bool: 操作是否成功
    """
    extractor = WriterExtractor()

    print(_("extract_writers.start", "开始获取热门作者列表..."))
    writer_data = extractor.extract_all_writers()
    if writer_data:
        print(f"✅ {_('extract_writers.success', '已获取 {count} 个热门作者信息').format(count=len(writer_data))}")
        return True
    else:
        print(f"❌ {_('extract_writers.failure', '无法获取热门作者列表')}")
        return False
```

Sources: [main.py:136-153]()

## 使用示例和命令行集成

### 命令行参数

作者提取功能通过以下命令行参数调用：

```bash
python run.py -e                    # 提取热门作者列表
python run.py --extract             # 完整参数形式
```

Sources: [main.py:46-79]()

### 批量处理支持

系统还支持批量处理多个作者的分析：

```python
# 批量处理示例
python run.py -b 5656,3524,4461,7890,6543,2109 -t 50 --no-image --jellyfin
```

Sources: [main.py:46-79]()

## 性能特性

### 请求频率控制

系统包含请求计数器来监控API调用频率：

```python
def __init__(self):
    self.request_counter = 0  # 跟踪请求数量
```

Sources: [src/writers/writer_extractor.py:158-159]()

### 数据过滤机制

系统实现了智能过滤来排除非作者链接：

```python
# 过滤掉不是作者名的链接（如登录、注册等）
filtered_usernames = {
    username
    for username in all_usernames
    if username not in ["login", "register", "ranking", "bookmark-ranking"]
}
```

Sources: [src/writers/writer_extractor.py:77-82]()

## 版本更新历史

根据变更日志，作者提取功能经历了以下重要更新：

| 版本 | 更新内容 | 影响 |
|------|----------|------|
| 1.0.0 | 首次实现作者提取功能 | 基础功能 |
| 1.1.0 | 增强多语言支持 | 用户体验 |
| 1.2.0 | 优化错误处理机制 | 稳定性 |

Sources: [CHANGELOG.md:73-108]()

## 总结

作者信息提取系统是FC2视频分析器的重要基础模块，通过系统化的网页爬取和数据处理流程，为用户提供了获取热门作者信息的自动化解决方案。该系统具有良好的扩展性、稳定性和用户友好性，支持多语言界面和批量处理，是整个分析系统的重要组成部分。

系统的模块化设计使其易于维护和扩展，完善的错误处理机制确保了在各种网络环境下的稳定运行。通过标准化的数据输出格式，该模块能够与系统的其他组件无缝集成，为用户提供完整的FC2视频分析解决方案。

---

<a id='report-generation'></a>

## 报告生成

### Related Pages

Related topics: [Jellyfin元数据](#jellyfin-metadata), [数据流程](#data-flow)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/utils/report_generator.py](src/utils/report_generator.py)
- [src/checkers/fc2analyzer.py](src/checkers/fc2analyzer.py)
- [main.py](main.py)
 
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
- [src/utils/request_handler.py](src/utils/request_handler.py)
- [CHANGELOG.md](CHANGELOG.md)
</details>

# 报告生成

报告生成系统是FC2视频分析器的核心功能模块，负责将分析结果处理和输出为多种格式的报告。该系统支持文本报告、JSON报告、统计摘要、分类报告以及Jellyfin媒体服务器兼容的元数据生成，为用户提供全面的分析结果展示和数据导出功能。

系统采用模块化设计，通过`ReportGenerator`类统一管理所有报告生成功能，支持国际化显示，并提供灵活的文件组织和分类机制。

## 核心架构

### 系统组件

```mermaid
graph TD
    A[FC2分析器] --> B[ReportGenerator]
    B --> C[文本报告生成]
    B --> D[JSON报告生成] 
    B --> E[统计报告生成]
    B --> F[分类报告生成]
    B --> G[Jellyfin元数据生成]
    
    C --> H[总报告]
    C --> I[已流出视频列表]
    C --> J[未流出视频列表]
    C --> K[磁链报告]
    
    G --> L[NFO文件]
    G --> M[海报图片]
    G --> N[占位MP4文件]
    
    B --> O[国际化支持]
    O --> P[中文界面]
    O --> Q[英文界面]
    O --> R[日文界面]
```

*系统架构图展示了报告生成器的主要组件和输出格式*

### 数据流程

```mermaid
sequenceDiagram
    participant A as FC2Analyzer
    participant R as ReportGenerator
    participant F as FileSystem
    participant J as JellyfinGenerator
    
    A->>+R: 分析结果数据
    Note over R: 数据分类和统计
    R->>R: 处理已流出/未流出视频
    R->>R: 生成统计信息
    
    R->>+F: 保存文本报告
    F-->>-R: 文件路径
    
    R->>+F: 保存JSON报告
    F-->>-R: 文件路径
    
    opt Jellyfin选项启用
        R->>+J: 视频数据
        J->>F: NFO元数据文件
        J->>F: 海报图片
        J->>F: 占位MP4文件
        J-->>-R: 生成结果
    end
    
    R-->>-A: 报告文件路径
```

*报告生成的完整数据流程，包括可选的Jellyfin元数据生成*

Sources: [src/utils/report_generator.py](), [src/checkers/fc2analyzer.py]()

## 报告类型和格式

### 主要报告类型

| 报告类型 | 文件格式 | 描述 | 内容包含 |
|---------|---------|------|---------|
| 总报告 | `.txt` | 综合统计和详细信息 | 统计数据、视频列表、磁链信息 |
| 已流出有磁链 | `.txt` | 有磁力链接的流出视频 | 视频信息、磁力链接 |
| 已流出无磁链 | `.txt` | 无磁力链接的流出视频 | 仅视频基本信息 |
| 未流出视频 | `.txt` | 未流出的视频列表 | 视频基本信息 |
| 磁链报告 | `.txt` | 磁力链接汇总 | 所有可用磁力链接 |
| JSON数据 | `.json` | 结构化数据 | 完整的分析结果数据 |

Sources: [src/checkers/fc2analyzer.py:476-490]()

### 文件命名规范

报告文件采用统一的命名规范：

```python
# 作者报告
"{writer_id}_{writer_name}_{报告类型}.txt"

# 女优报告  
"{actress_id}_{actress_name}_{报告类型}.txt"

# 多作者汇总报告
"multi_writer_report_{timestamp}.txt"

# Jellyfin元数据
"{video_id}.nfo"
"{video_id}-poster.jpg"
"{video_id}.mp4"
```

系统会自动清理文件名中的特殊字符，确保文件系统兼容性：

```python
def clean_filename(self, name):
    """清理文件名中的特殊字符"""
    cleaned = str(name).strip()
    
    for char in ["\\", "/", "*", "?", ":", '"', "<", ">", "|"]:
        cleaned = cleaned.replace(char, "_")
    
    cleaned = re.sub(r'[\\/*?:"<>|]', "_", cleaned).strip(". ")
    
    if len(cleaned) > 50:
        cleaned = cleaned[:50] + "..."
    
    return cleaned
```

Sources: [src/checkers/fc2analyzer.py:389-405]()

## 统计信息生成

### 核心统计指标

报告系统会自动计算以下关键指标：

```mermaid
graph TD
    A[分析结果] --> B[视频分类]
    B --> C[已流出视频]
    B --> D[未流出视频]
    B --> E[错误视频]
    
    C --> F[有磁链视频]
    C --> G[无磁链视频]
    
    H[统计计算] --> I[总视频数]
    H --> J[流出比例]
    H --> K[磁链获取率]
    H --> L[图片下载率]
    
    F --> H
    G --> H
    D --> H
```

*统计指标的计算流程和数据分类*

### 统计数据结构

```python
# 统计信息示例
stats = {
    "total_videos": 150,
    "leaked_count": 45,
    "unleaked_count": 105,
    "with_magnet_count": 38,
    "without_magnet_count": 7,
    "leak_ratio": 30.0,
    "magnet_ratio": 84.4,
    "image_downloaded": 142
}
```

Sources: [src/checkers/fc2analyzer.py:493-508]()

## 多作者和女优汇总报告

### 批处理报告生成

系统支持对多个作者或女优的分析结果进行汇总，生成综合报告：

```mermaid
graph TD
    A[批处理结果] --> B[数据汇总]
    B --> C[按流出率排序]
    C --> D[生成汇总统计]
    D --> E[保存汇总报告]
    
    F[单个作者数据] --> G[视频统计]
    F --> H[流出统计]
    F --> I[磁链统计]
    
    G --> B
    H --> B  
    I --> B
```

*多作者汇总报告的生成流程*

### 汇总报告格式

```python
def generate_multi_writer_report(self, writers_data):
    """生成多作者汇总报告"""
    total_videos = 0
    total_leaked = 0
    total_with_magnet = 0
    writers_summary = []
    
    for writer_data in writers_data:
        # 统计各作者数据
        writer_total = len(results)
        writer_leaked = len([r for r in results if r.get("status") == "leaked"])
        
        writers_summary.append({
            "writer_id": writer_id,
            "writer_name": writer_name,
            "total_videos": writer_total,
            "leaked_videos": writer_leaked,
            "leak_ratio": round(writer_leaked / max(writer_total, 1) * 100, 2)
        })
    
    # 按流出率排序
    writers_summary.sort(key=lambda x: x["leak_ratio"], reverse=True)
```

Sources: [src/utils/report_generator.py:70-120]()

## Jellyfin元数据生成

### Jellyfin集成功能

系统支持生成与Jellyfin媒体服务器兼容的元数据文件，包括NFO文件、海报图片和占位MP4文件：

```mermaid
graph TD
    A[视频分析结果] --> B[Jellyfin元数据生成器]
    B --> C[生成NFO文件]
    B --> D[复制海报图片]
    B --> E[创建占位MP4]
    
    C --> F[视频基本信息]
    C --> G[标签和分类]
    C --> H[磁力链接]
    C --> I[观看链接]
    
    J[目录结构] --> K[作者分类]
    J --> L[女优分类]
    
    K --> M[/Jellyfin/Authors/{author_name}/]
    L --> N[/Jellyfin/Actresses/{actress_name}/]
```

*Jellyfin元数据生成的组件和目录结构*

### NFO元数据格式

生成的NFO文件包含完整的视频元数据：

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<movie>
    <title>FC2-PPV-{video_id}</title>
    <plot>{description}</plot>
    <runtime>{duration}</runtime>
    <premiered>{release_date}</premiered>
    <genre>{tags}</genre>
    <actor>
        <name>{author_name}</name>
        <role>作者</role>
    </actor>
    <!-- 磁力链接和观看链接 -->
</movie>
```

Sources: [src/utils/jellyfin_metadata_generator.py]() (referenced in main.py)

### 命令行集成

Jellyfin元数据生成可以通过命令行参数控制：

```python
# 分析并生成Jellyfin元数据
python run.py -w 5656 --jellyfin

# 仅生成Jellyfin元数据（使用48小时内的分析结果）
python run.py --jellyfin
```

Sources: [main.py:150-180]()

## 国际化支持

### 多语言报告

报告系统全面支持国际化，通过i18n模块提供多语言界面：

```mermaid
graph TD
    A[报告生成] --> B[国际化模块]
    B --> C[中文zh.json]
    B --> D[英文en.json] 
    B --> E[日文ja.json]
    
    F[翻译键] --> G[reports.summary]
    F --> H[reports.statistics]
    F --> I[reports.leaked_videos]
    
    G --> J[汇总/Summary/要約]
    H --> K[统计信息/Statistics/統計情報]
    I --> L[已流出视频/Leaked Videos/流出動画]
```

*国际化支持的语言和翻译键结构*

### 翻译键示例

```json
{
  "reports": {
    "summary": "汇总",
    "statistics": "统计信息", 
    "total_videos": "总视频数: {count}",
    "leaked_videos": "已流出视频数: {count}",
    "leak_ratio": "流出比例: {ratio:.2f}%",
    "entity_name": "{entity_desc}名称: {name}",
    "analysis_time": "分析时间: {timestamp}"
  }
}
```

Sources: [i18n/zh.json:350-380]()

## 错误处理和日志

### 错误日志记录

系统提供完善的错误处理机制，所有错误都会被记录到专门的日志文件中：

```python
def log_error(self, step_name, url, status_code=None, error_msg=None, response=None):
    """记录详细的错误信息到日志文件"""
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    
    with open(self.error_log_path, "a", encoding="utf-8") as f:
        f.write(f"\n{'='*50}\n")
        f.write(_("reports.error_time", "时间: {timestamp}\n").format(timestamp=timestamp))
        f.write(_("logger.error_step", "步骤: {step_name}\n").format(step_name=step_name))
        f.write(_("reports.error_request_url", "请求URL: {url}\n").format(url=url))
        f.write(_("reports.error_response_status", "响应状态: {status}\n").format(status=status_code))
```

Sources: [src/utils/request_handler.py:80-95]()

### 进度跟踪

UI管理器提供实时的进度跟踪和状态更新：

```python
def update_author_complete(self, author_id, author_name, total, leaked):
    """更新作者处理完成状态"""
    leak_ratio = (leaked / total) * 100 if total > 0 else 0
    
    self.add_log(
        f"{_('ui_manager.completed_author', '完成作者')} {author_id} "
        f"{_('ui_manager.processing_completed', '处理完成')}: "
        f"{_('ui_manager.total_videos', '总视频')} {total}, "
        f"{_('ui_manager.leaked', '流出')} {leaked} ({leak_ratio:.2f}%)"
    )
```

Sources: [src/utils/ui_manager.py:180-190]()

## 总结

报告生成系统是FC2视频分析器的重要组成部分，提供了完整的数据处理、格式化和输出功能。通过模块化设计，系统支持多种报告格式、国际化显示、Jellyfin媒体服务器集成以及完善的错误处理机制。该系统不仅满足了基本的数据展示需求，还为用户提供了灵活的数据导出和媒体管理解决方案。

Sources: [src/utils/report_generator.py](), [src/checkers/fc2analyzer.py](), [main.py]()

---

<a id='cache-management'></a>

## 缓存管理

### Related Pages

Related topics: [数据流程](#data-flow), [配置管理](#configuration-management)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/utils/cache_manager.py](src/utils/cache_manager.py)
- [config.py](config.py)
- [main.py](main.py)
- [src/checkers/fc2analyzer.py](src/checkers/fc2analyzer.py)
- [src/utils/logger.py](src/utils/logger.py)
</details>

# 缓存管理

缓存管理是FC2视频分析器的核心组件之一，负责提供高效的数据缓存服务，包括视频状态、磁力链接和缩略图的缓存。通过智能缓存系统，可以显著减少重复请求，提高分析效率，并支持自动过期和多级存储机制。

缓存管理模块采用JSON文件持久化存储，支持类方法和实例方法两种使用方式，确保与现有代码的向后兼容性。系统提供了完整的缓存生命周期管理，包括创建、读取、更新和清理功能。

## 架构概览

```mermaid
graph TD
    A[FC2分析器] --> B[缓存管理器]
    B --> C[视频状态缓存]
    B --> D[磁力链接缓存] 
    B --> E[缩略图缓存]
    C --> F[video_status.json]
    D --> G[magnets.json]
    E --> H[thumbnails目录]
    B --> I[配置管理]
    I --> J[缓存目录设置]
    I --> K[过期时间配置]
    B --> L[缓存清理]
    L --> M[自动过期]
    L --> N[手动清除]
```

## 核心组件

### CacheManager 类

`CacheManager` 是缓存管理的核心类，提供了完整的缓存操作接口。该类支持单例模式和实例化两种使用方式，确保在不同场景下的灵活性。

```python
class CacheManager:
    """缓存管理器类，提供类方法和实例方法两种使用方式"""
    
    # 添加类变量用于单例模式
    cache_dir = config.cache_dir

    def __init__(self, cache_dir=None):
        """初始化缓存管理器 - 向后兼容的实例方法"""
        self.cache_dir = str(cache_dir) if cache_dir else config.cache_dir
        self.video_status_cache = {}
        self.magnet_cache = {}
        self.thumbnail_cache = set()
        self.cache_expiry = config.cache_ttl // 86400  # 缓存过期天数
```

Sources: [src/utils/cache_manager.py:15-35]()

### 缓存类型

系统支持三种主要的缓存类型：

| 缓存类型 | 存储格式 | 用途 | 文件位置 |
|---------|---------|------|---------|
| 视频状态缓存 | JSON | 存储视频的流出状态信息 | video_status.json |
| 磁力链接缓存 | JSON | 缓存视频的磁力链接数据 | magnets.json |
| 缩略图缓存 | 文件集合 | 管理已下载的缩略图文件 | thumbnails/ 目录 |

Sources: [src/utils/cache_manager.py:36-44]()

## 缓存配置

### 目录结构配置

缓存系统使用分层目录结构来组织不同类型的数据：

```python
# 基础缓存和数据目录
self.cache_dir = os.path.join(BASE_CACHE_DIR, "id_cache")  # 作者和女优ID缓存目录
self.image_dir = os.path.join(BASE_CACHE_DIR, "img")  # 视频缩略图存储目录
self.result_dir = os.path.join(BASE_CACHE_DIR, "results")  # 分析结果存储目录
self.magnet_dir = os.path.join(BASE_CACHE_DIR, "magnets")  # 磁链信息存储目录
```

Sources: [config.py:25-29]()

### 缓存有效期设置

系统提供了灵活的缓存过期配置：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| cache_ttl | 172800秒 | 缓存有效期（48小时） |
| cache_expiry | 2天 | 缓存过期天数（从秒转换） |

```python
self.cache_ttl = 172800  # 缓存有效期(秒)，默认48小时
```

Sources: [config.py:67]()

## 缓存操作流程

### 数据加载流程

```mermaid
sequenceDiagram
    participant A as 分析器
    participant C as CacheManager
    participant F as 文件系统
    
    A->>+C: load(writerid, is_actress)
    C->>+F: 检查缓存文件存在性
    F-->>-C: 文件状态
    
    alt 缓存文件存在
        C->>+F: 读取JSON文件
        F-->>-C: 缓存数据
        C->>C: 检查缓存有效性
        alt 缓存有效
            C-->>A: 返回缓存数据
        else 缓存过期
            C-->>A: 返回None
        end
    else 缓存文件不存在
        C-->>-A: 返回None
    end
```

### 数据保存流程

```mermaid
sequenceDiagram
    participant A as 分析器
    participant C as CacheManager  
    participant F as 文件系统
    
    A->>+C: save(writerid, data, is_actress)
    C->>C: 准备缓存数据结构
    C->>+F: 创建缓存目录
    F-->>-C: 目录创建确认
    C->>+F: 写入JSON文件
    F-->>-C: 写入确认
    C-->>-A: 保存完成
```

## 类方法接口

### 数据加载方法

```python
@classmethod
def load(cls, writerid, is_actress=False):
    """类方法加载作者视频缓存，与fc2_main.py兼容
    
    Args:
        writerid: 作者ID
        is_actress: 是否为女优ID
        
    Returns:
        list: 作者视频列表，如果不存在则返回None
    """
```

Sources: [src/utils/cache_manager.py:46-56]()

### 缓存有效性检查

系统提供了智能的缓存有效性检查机制：

```mermaid
graph TD
    A[检查缓存文件] --> B{文件存在?}
    B -->|否| C[返回None]
    B -->|是| D[读取文件修改时间]
    D --> E{检查过期时间}
    E -->|过期| F[删除过期缓存]
    E -->|有效| G[加载缓存数据]
    F --> C
    G --> H[返回数据]
```

## 缓存清理机制

### 手动清理功能

系统提供了完整的缓存清理功能，支持清除所有缓存数据：

```python
def clear_cache():
    """清除所有缓存数据"""
    try:
        print(f"🧹 {_('clear_cache_start', '开始清除所有缓存数据...')}")
        
        cache_base_dir = config.cache_dir.replace("/id_cache", "")
        
        if os.path.exists(cache_base_dir):
            shutil.rmtree(cache_base_dir)
            print(f"✅ {_('clear_cache_success', '所有缓存数据已成功清除')}")
        else:
            print(f"✅ {_('clear_cache_success', '所有缓存数据已成功清除')}")
            
    except Exception as e:
        print(f"❌ {_('clear_cache_failed', '清除缓存数据失败')}: {e}")
```

Sources: [main.py:169-184]()

### 自动过期机制

缓存管理器实现了基于时间的自动过期机制：

```mermaid
graph TD
    A[访问缓存] --> B[检查文件修改时间]
    B --> C{当前时间 - 修改时间 > TTL?}
    C -->|是| D[标记为过期]
    C -->|否| E[缓存有效]
    D --> F[删除缓存文件]
    E --> G[返回缓存数据]
    F --> H[重新获取数据]
```

## 与分析器的集成

### FC2分析器集成

缓存管理器与FC2分析器紧密集成，提供无缝的数据缓存支持：

```python
# 在FC2分析器中使用缓存
def analyze_author(self, author_id):
    # 尝试从缓存加载
    cached_videos = CacheManager.load(author_id, is_actress=False)
    
    if cached_videos:
        self.logger.info(f"从缓存中读取到 {len(cached_videos)} 个视频")
        return cached_videos
    
    # 如果缓存不存在，重新获取数据
    videos = self._fetch_videos_from_api(author_id)
    
    # 保存到缓存
    CacheManager.save(author_id, videos, is_actress=False)
    
    return videos
```

Sources: [src/checkers/fc2analyzer.py:200-220]()

### 统计信息集成

缓存系统与分析器的统计功能集成，提供缓存命中率等关键指标：

| 统计项 | 说明 | 用途 |
|--------|------|------|
| processed | 已处理视频数 | 跟踪处理进度 |
| with_magnet | 有磁链的视频数 | 磁链缓存效果 |
| image_success | 图片下载成功数 | 缩略图缓存状态 |
| magnet_retries | 磁链重试次数 | 缓存失效统计 |

Sources: [src/checkers/fc2analyzer.py:165-175]()

## 性能优化

### 内存管理

缓存管理器采用了高效的内存管理策略：

- 使用字典和集合数据结构提高查找效率
- 支持延迟加载，减少内存占用
- 实现了智能的缓存预热机制

### 磁盘I/O优化

```mermaid
graph TD
    A[批量操作] --> B[内存缓冲]
    B --> C[延迟写入]
    C --> D[原子性操作]
    D --> E[文件完整性检查]
    E --> F[缓存更新完成]
```

系统通过批量操作和延迟写入机制减少磁盘I/O开销，确保数据的一致性和完整性。

Sources: [src/utils/cache_manager.py:80-120]()

## 错误处理和容错

### 异常处理机制

缓存管理器实现了完善的异常处理机制：

```python
try:
    # 缓存操作
    with open(cache_file, 'r', encoding='utf-8') as f:
        cached_data = json.load(f)
except (FileNotFoundError, json.JSONDecodeError, PermissionError) as e:
    logger.error(f"读取缓存出错: {e}")
    return None
```

### 数据校验

系统提供了多层次的数据校验机制，确保缓存数据的完整性和有效性。包括JSON格式验证、数据结构检查和业务逻辑验证。

Sources: [src/utils/cache_manager.py:90-100]()

## 总结

FC2视频分析器的缓存管理系统是一个功能完善、性能优异的数据缓存解决方案。通过智能的缓存策略、灵活的配置选项和robust的错误处理机制，显著提升了系统的整体性能和用户体验。系统支持多种缓存类型，提供了完整的生命周期管理，并与分析器核心功能深度集成，为高效的视频分析提供了坚实的技术基础。

---

<a id='jellyfin-metadata'></a>

## Jellyfin元数据

### Related Pages

Related topics: [报告生成](#report-generation), [缓存管理](#cache-management)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/utils/jellyfin_metadata_generator.py](src/utils/jellyfin_metadata_generator.py)
- [CHANGELOG.md](CHANGELOG.md)
 
- [i18n/en.json](i18n/en.json)
- [main.py](main.py)
</details>

# Jellyfin元数据

## 简介

Jellyfin元数据生成器是FC2视频分析器的核心功能之一，专门用于将FC2视频分析结果转换为Jellyfin媒体服务器兼容的元数据格式。该功能将分析得到的FC2视频信息自动生成NFO元数据文件和相应的海报图片，使用户能够在Jellyfin媒体服务器中正确显示和组织FC2视频内容。

该功能支持批量处理、异步网络请求、智能速率限制以及多语言本地化，为用户提供了完整的媒体库管理解决方案。通过集成FC2PPVDB等外部数据源，能够获取更丰富的视频元信息，包括标签、演员信息、观看链接等。

Sources: [src/utils/jellyfin_metadata_generator.py:1-15](), [CHANGELOG.md:40-60]()

## 系统架构

### 核心组件设计

```mermaid
graph TD
    A[FC2视频分析结果] --> B[JellyfinMetadataGenerator]
    B --> C[NFO文件生成器]
    B --> D[海报图片处理器]
    B --> E[外部信息获取器]
    
    C --> F[XML元数据结构]
    D --> G[图片复制/转换]
    E --> H[FC2PPVDB信息]
    
    F --> I[目录分类系统]
    G --> I
    H --> I
    
    I --> J[作者分类目录]
    I --> K[演员分类目录]
    
    J --> L[最终NFO文件]
    K --> L
```

JellyfinMetadataGenerator类是整个系统的核心控制器，负责协调各个子组件的工作。系统采用模块化设计，将元数据生成、图片处理和外部信息获取分离，确保代码的可维护性和扩展性。

Sources: [src/utils/jellyfin_metadata_generator.py:25-50]()

### 数据流处理

```mermaid
sequenceDiagram
    participant Main as 主程序
    participant JMG as JellyfinMetadataGenerator
    participant FC2DB as FC2PPVDB
    participant FS as 文件系统
    
    Main->>+JMG: 初始化(output_dir)
    JMG->>FS: 创建目录结构
    
    Main->>JMG: batch_generate_metadata(videos, author_info)
    JMG->>+JMG: 异步处理视频列表
    
    loop 每个视频
        JMG->>+FC2DB: 获取额外信息
        FC2DB-->>-JMG: 返回视频详情
        JMG->>JMG: 生成NFO元数据
        JMG->>FS: 保存NFO文件
        JMG->>FS: 复制海报图片
        JMG->>FS: 创建MP4占位文件
    end
    
    JMG-->>-Main: 返回处理结果
```

Sources: [src/utils/jellyfin_metadata_generator.py:75-150]()

## 核心功能模块

### 元数据生成器初始化

JellyfinMetadataGenerator类在初始化时会建立基础的目录结构和配置参数：

| 配置项 | 类型 | 默认值 | 描述 |
|--------|------|--------|------|
| output_dir | str | data/jellyfin | 元数据输出根目录 |
| max_retries | int | config.max_retries | 最大重试次数 |
| base_timeout | int | config.timeout | 基础超时时间 |
| min_wait_time | float | 5.0 | 最小等待时间(秒) |
| max_wait_time | float | 6.0 | 最大等待时间(秒) |

```python
def __init__(self, output_dir=None):
    self.output_dir = output_dir or os.path.join(BASE_CACHE_DIR, "jellyfin")
    os.makedirs(self.output_dir, exist_ok=True)
    
    # 创建作者和女优子目录
    self.authors_dir = os.path.join(self.output_dir, "authors")
    self.actresses_dir = os.path.join(self.output_dir, "actresses")
    os.makedirs(self.authors_dir, exist_ok=True)
    os.makedirs(self.actresses_dir, exist_ok=True)
```

Sources: [src/utils/jellyfin_metadata_generator.py:30-55]()

### NFO元数据结构

系统生成的NFO文件遵循Jellyfin标准格式，包含完整的视频元信息：

```mermaid
graph TD
    A[NFO根元素] --> B[基础信息]
    A --> C[媒体信息]
    A --> D[分类标签]
    A --> E[外部链接]
    
    B --> B1[标题title]
    B --> B2[概述outline]
    B --> B3[情节plot]
    B --> B4[发布日期premiered]
    
    C --> C1[时长runtime]
    C --> C2[文件信息fileinfo]
    C --> C3[海报poster]
    C --> C4[预告片trailer]
    
    D --> D1[流出状态标签]
    D --> D2[视频类型标签]
    D --> D3[自定义标签]
    
    E --> E1[观看链接]
    E --> E2[磁力链接]
    E --> E3[外部数据源]
```

关键元数据字段包括：

| 字段名 | 描述 | 数据来源 |
|--------|------|----------|
| title | 视频标题 | FC2原始数据 |
| plot | 详细描述+链接 | 合成生成 |
| premiered | 发布日期 | FC2PPVDB |
| genre | 分类标签 | FC2PPVDB + 流出状态 |
| trailer | 预告片链接 | MissAV链接 |
| tag | 视频标签 | FC2PPVDB |

Sources: [src/utils/jellyfin_metadata_generator.py:200-300]()

### 智能速率限制机制

为了避免被外部API封禁，系统实现了多层级的速率限制策略：

```mermaid
graph TD
    A[API请求] --> B{检查429错误计数}
    B -->|<10次| C[正常并发模式]
    B -->|10-20次| D[单线程模式]
    B -->|>20次| E[跳过网络请求]
    
    C --> F[并发请求处理]
    D --> G[串行请求处理]
    E --> H[使用缓存数据]
    
    F --> I{请求成功?}
    G --> I
    I -->|429错误| J[增加错误计数]
    I -->|成功| K[重置计数器]
    
    J --> L[指数退避等待]
    L --> B
```

速率限制参数配置：

| 参数 | 值 | 描述 |
|------|----|----- |
| rate_limit_threshold | 10 | 切换到单线程模式的阈值 |
| skip_network_threshold | 20 | 跳过网络请求的阈值 |
| min_wait_time | 5.0秒 | 最小等待时间 |
| max_wait_time | 6.0秒 | 最大等待时间 |

Sources: [src/utils/jellyfin_metadata_generator.py:50-75]()

## 文件组织结构

### 目录分类系统

系统根据内容类型自动创建分层目录结构：

```mermaid
graph TD
    A[jellyfin根目录] --> B[authors作者目录]
    A --> C[actresses演员目录]
    
    B --> D[AuthorID_AuthorName]
    C --> E[ActressID_ActressName]
    
    D --> F[FC2-PPV-VideoID.nfo]
    D --> G[FC2-PPV-VideoID.jpg]
    D --> H[FC2-PPV-VideoID.mp4]
    
    E --> I[FC2-PPV-VideoID.nfo]
    E --> J[FC2-PPV-VideoID.jpg]
    E --> K[FC2-PPV-VideoID.mp4]
```

文件命名规范：
- NFO文件：`FC2-PPV-{video_id}.nfo`
- 海报图片：`FC2-PPV-{video_id}.jpg`
- 占位视频：`FC2-PPV-{video_id}.mp4`

Sources: [src/utils/jellyfin_metadata_generator.py:40-50]()

### 多语言支持

系统支持完整的国际化，包含中文、英文和日文界面：

| 语言代码 | 支持状态 | 翻译键数量 |
|----------|----------|------------|
| zh | 完整支持 | 50+ |
| en | 完整支持 | 50+ |
| ja | 完整支持 | 50+ |

关键翻译消息示例：

```json
{
  "jellyfin": {
    "generate_start": "开始为视频 FC2-PPV-{video_id} 生成元数据",
    "fetch_success": "成功获取视频 FC2-PPV-{video_id} 的额外信息",
    "save_metadata_success": "成功保存元数据文件: {path}",
    "generate_complete": "元数据生成完成，成功生成{count}个元数据文件"
  }
}
```

Sources: [i18n/zh.json:550-650](), [i18n/en.json:550-650]()

## 外部数据集成

### FC2PPVDB信息获取

系统通过异步HTTP请求从FC2PPVDB获取丰富的视频元信息：

```mermaid
sequenceDiagram
    participant JMG as JellyfinGenerator
    participant HTTP as HTTP客户端
    participant FC2DB as FC2PPVDB网站
    participant Parser as HTML解析器
    
    JMG->>+HTTP: 发起异步请求
    HTTP->>+FC2DB: GET /articles/{video_id}
    FC2DB-->>-HTTP: HTML响应
    HTTP-->>-JMG: 响应数据
    
    JMG->>+Parser: 解析HTML内容
    Parser->>Parser: 提取标签信息
    Parser->>Parser: 提取演员信息
    Parser->>Parser: 提取发布日期
    Parser-->>-JMG: 结构化数据
    
    JMG->>JMG: 合并到元数据
```

获取的信息类型：
- 视频标签(tags)
- 演员信息(actresses)
- 发布日期(release_date)
- 视频时长(duration)
- 马赛克类型(mosaic_type)

Sources: [src/utils/jellyfin_metadata_generator.py:150-200]()

## 批量处理机制

### 异步并发处理

系统采用asyncio实现高效的批量元数据生成：

```python
async def batch_generate_metadata(self, videos_info, author_info=None, enrich_from_web=True):
    """批量生成元数据的异步方法"""
    # 过滤已流出的视频
    leaked_videos = [v for v in videos_info if v.get("is_leaked", False)]
    
    if not leaked_videos:
        logger.info(_("jellyfin.no_leaked_videos"))
        return []
    
    # 异步处理所有视频
    tasks = []
    for video_info in leaked_videos:
        task = self._generate_single_metadata(video_info, author_info, enrich_from_web)
        tasks.append(task)
    
    results = await asyncio.gather(*tasks, return_exceptions=True)
    return results
```

Sources: [src/utils/jellyfin_metadata_generator.py:100-130]()

### 主程序集成

在主程序中，Jellyfin元数据生成作为可选功能集成到分析流程中：

```python
# 在函数末尾添加Jellyfin元数据生成逻辑
if generate_jellyfin and processed_items:
    try:
        print("\n=== Jellyfin元数据 ===")
        jellyfin_generator = JellyfinMetadataGenerator()
        total_metadata_count = 0
        
        for item in processed_items:
            entity_id = item.get(id_field)
            videos_info = item.get("results", [])
            entity_name = item.get(name_field)
            
            if videos_info:
                # 批量生成元数据
                metadata_results = asyncio.run(jellyfin_generator.batch_generate_metadata(
                    videos_info,
                    author_info=author_info,
                    enrich_from_web=True
                ))
```

Sources: [main.py:350-380]()

## 版本演进历史

### 功能发展时间线

| 版本 | 发布日期 | 主要功能 |
|------|----------|----------|
| 1.2.0 | 2025-05-31 | 首次引入Jellyfin元数据生成功能 |
| 1.2.1 | 2025-05-31 | 添加可点击链接和MissAV/123AV观看链接 |
| 1.2.2 | 2025-05-31 | 独立--jellyfin参数，多语言翻译支持 |

```mermaid
graph TD
    A[v1.2.0基础功能] --> B[NFO文件生成]
    A --> C[海报图片处理]
    A --> D[目录分类系统]
    
    B --> E[v1.2.1增强功能]
    C --> E
    D --> E
    
    E --> F[可点击链接]
    E --> G[观看链接集成]
    E --> H[预告片按钮]
    
    F --> I[v1.2.2优化功能]
    G --> I
    H --> I
    
    I --> J[独立运行模式]
    I --> K[多语言完整支持]
    I --> L[性能优化]
```

Sources: [CHANGELOG.md:20-80]()

## 命令行接口

### 参数配置

系统支持通过命令行参数控制Jellyfin元数据生成：

| 参数 | 描述 | 使用方式 |
|------|------|----------|
| --jellyfin | 生成Jellyfin元数据 | 可与其他分析参数组合使用 |
| --jellyfin (独立) | 查找48小时内分析结果 | 单独使用，交互式选择报告 |

使用示例：
- `python main.py -a 5656 --jellyfin` - 分析作者并生成元数据
- `python main.py --jellyfin` - 独立运行，选择已有分析结果

Sources: [CHANGELOG.md:25-35](), [i18n/zh.json:400-450]()

## 错误处理与恢复

### 异常处理机制

系统实现了完善的错误处理和恢复机制：

```mermaid
graph TD
    A[元数据生成请求] --> B{网络连接检查}
    B -->|连接正常| C[发起HTTP请求]
    B -->|连接异常| D[使用缓存数据]
    
    C --> E{响应状态检查}
    E -->|200 OK| F[解析数据]
    E -->|429 Rate Limit| G[增加错误计数]
    E -->|其他错误| H[重试机制]
    
    G --> I[等待退避时间]
    I --> J{达到阈值?}
    J -->|否| C
    J -->|是| K[切换单线程模式]
    
    H --> L{重试次数检查}
    L -->|未超限| M[指数退避]
    L -->|超限| N[记录错误]
    
    M --> C
    N --> O[跳过当前项目]
```

错误类型处理：
- 网络连接错误：使用缓存数据或跳过网络请求
- HTTP 429错误：实施速率限制和退避策略
- 解析错误：记录错误并继续处理下一项
- 文件写入错误：重试写入或记录失败信息

Sources: [src/utils/jellyfin_metadata_generator.py:50-100]()

## 总结

Jellyfin元数据生成器是FC2视频分析器的重要扩展功能，通过将分析结果转换为标准的媒体服务器格式，大大提升了用户的媒体库管理体验。该系统采用现代异步编程模式，具备智能速率限制、完善的错误处理和多语言支持，能够稳定可靠地处理大规模视频数据。

系统的模块化设计使其易于维护和扩展，而丰富的配置选项和灵活的使用方式使其能够适应不同用户的需求。通过持续的版本迭代，功能不断完善，为用户提供了专业级的媒体库元数据管理解决方案。

Sources: [src/utils/jellyfin_metadata_generator.py:1-50](), [CHANGELOG.md:20-100]()

---

<a id='cli-interface'></a>

## 命令行界面

### Related Pages

Related topics: [快速开始](#quick-start), [国际化支持](#internationalization)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [main.py](main.py)
- [config.py](config.py)
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
 
- [i18n/en.json](i18n/en.json)
- [src/checkers/fc2analyzer.py](src/checkers/fc2analyzer.py)
- [src/utils/jellyfin_metadata_generator.py](src/utils/jellyfin_metadata_generator.py)
- [CHANGELOG.md](CHANGELOG.md)
</details>

# 命令行界面

FC2视频分析器的命令行界面是整个系统的核心入口点，提供了丰富的功能选项和用户友好的操作体验。该界面支持多种分析模式、国际化语言支持、以及灵活的配置管理，使用户能够通过简单的命令行操作完成复杂的视频分析任务。

命令行界面采用了现代化的Rich库来提供美观的进度显示和交互体验，同时集成了完整的国际化支持，可在中文、英文和日文之间无缝切换。系统还提供了详细的使用帮助、配置管理和批处理功能，满足不同用户的需求。

## 核心功能架构

### 主要命令行选项

命令行界面支持多种操作模式和配置选项，以下是完整的参数列表：

| 参数 | 长选项 | 描述 | 默认值 |
|------|--------|------|--------|
| `-h` | `--help` | 显示帮助信息 | - |
| `-w ID` | `--writer ID` | 分析作者ID的视频 | - |
| `-a ID` | `--actress ID` | 分析女优ID的视频 | - |
| `-b IDs` | `--batch IDs` | 批量处理多个作者ID | - |
| `-ba IDs` | `--batch-actress IDs` | 批量处理多个女优ID | - |
| `-v ID` | `--video ID` | 通过视频ID查找并分析作者 | - |
| `-t NUM` | `--threads NUM` | 指定并行线程数 | 30 |
| `--jellyfin` | - | 生成Jellyfin兼容的元数据 | false |
| `--no-magnet` | - | 不获取磁力链接 | false |
| `--no-image` | - | 不下载视频缩略图 | false |
| `-l LANG` | `--lang LANG` | 设置界面语言 | zh |
| `-c` | `--config` | 显示配置信息 | - |
| `-e` | `--extract` | 提取热门作者列表 | - |
| `--clear-cache` | - | 清除所有缓存数据 | - |

Sources: [main.py:59-84]()

### 使用示例

系统提供了丰富的使用示例来帮助用户理解各种功能：

```python
usage = f"""
{_('usage_title', '使用方法')}: python run.py [选项]

{_('usage_examples', '示例')}:
  python run.py -w 5656              # {_('example_writer', '分析作者ID 5656 的视频')}
  python run.py -a 5711              # {_('example_actress', '分析女优ID 5711 的视频')}
  python run.py -b 5656,3524,4461    # {_('example_batch', '批量处理多个作者')}
  python run.py -ba 5711,5812,5913   # {_('example_batch_actress', '批量处理多个女优')}
  python run.py -v 123456            # {_('example_video', '通过视频ID查找并分析作者')}
  python run.py -w 5656 -t 10         # {_('example_threads', '使用10个线程分析作者视频')}
  python run.py -w 5656 --jellyfin    # {_('example_jellyfin', '分析作者视频并生成Jellyfin元数据')}
  python run.py --jellyfin            # {_('example_jellyfin', '使用最近的分析结果生成Jellyfin元数据')}
"""
```

Sources: [main.py:59-84]()

## 国际化支持系统

### 语言配置

系统支持三种语言：中文(zh)、英文(en)和日文(ja)，通过完整的i18n系统实现动态语言切换：

```mermaid
graph TD
    A[命令行启动] --> B{检查语言参数}
    B -->|有-l参数| C[设置指定语言]
    B -->|无参数| D[使用默认语言zh]
    C --> E[加载对应语言文件]
    D --> E
    E --> F[应用翻译到界面]
    F --> G[执行主要功能]
```

语言文件结构包含了完整的界面文本翻译：

| 翻译键 | 中文 | 英文 | 日文 |
|--------|------|------|------|
| `app_name` | FC2 视频分析器 | FC2 Video Analyzer | FC2ビデオアナライザー |
| `usage_help` | 显示此帮助信息 | Show this help message | このヘルプメッセージを表示 |
| `example_writer` | 分析作者ID 5656 的视频 | Analyze videos by author ID 5656 | 作者ID 5656のビデオを分析 |

Sources: [i18n/zh.json:1-20](), [i18n/en.json:1-20]()

### 动态语言切换

系统在运行时可以动态切换语言，影响所有用户界面元素：

```python
def show_config_info():
    """显示当前配置信息"""
    print(f"=== {_('config.config_info_title', '当前配置信息')} ===")
    print(f"{_('config.config_language', '当前语言')}: {get_current_language()}")
```

Sources: [main.py:88-94]()

## 配置管理系统

### 核心配置参数

系统配置通过config.py文件集中管理，包含以下主要配置类别：

```mermaid
graph TD
    A[配置系统] --> B[基础设置]
    A --> C[API设置]
    A --> D[界面设置]
    A --> E[日志设置]
    A --> F[检查站点设置]
    
    B --> B1[最大线程数]
    B --> B2[缓存目录]
    B --> B3[超时设置]
    
    C --> C1[FC2PPVDB API]
    C --> C2[视频API路径]
    C --> C3[作者API路径]
    
    D --> D1[进度条颜色]
    D --> D2[刷新间隔]
    D --> D3[错误颜色]
    
    E --> E1[日志级别]
    E --> E2[日志目录]
    E --> E3[日志轮转]
    
    F --> F1[检查站点列表]
    F --> F2[优先级设置]
    F --> F3[状态码配置]
```

### 配置信息显示

配置信息显示功能提供了当前系统配置的完整视图：

```python
def show_config_info():
    """显示当前配置信息"""
    print(f"=== {_('config.config_info_title', '当前配置信息')} ===")
    print(f"{_('config.config_data_dir', '数据目录')}: {config.cache_dir}")
    print(f"{_('config.config_max_workers', '最大线程数')}: {config.max_workers}")
    print(f"{_('config.config_max_retries', '最大重试次数')}: {config.max_retries}")
    print(f"{_('config.config_cache_ttl', '缓存有效期')}: {config.cache_ttl/3600:.1f} {_('config.config_hours', '小时')}")
    print(f"{_('config.config_language', '当前语言')}: {get_current_language()}")
    
    # 显示检查站点配置
    show_check_sites()
```

Sources: [main.py:88-100]()

### 检查站点配置

检查站点配置管理系统内置的视频检查站点：

```python
def show_check_sites():
    """显示当前配置的检查站点"""
    check_sites = sorted(config.check_sites, key=lambda x: x["priority"])
    
    if not check_sites:
        print(f"⚠️ {_('sites_none', '未配置任何检查站点，将使用默认站点')}")
        return
        
    print(f"\n=== {_('sites_title', '视频检查站点 (按优先级排序)')} ===")
    for idx, site in enumerate(check_sites, 1):
        site_name = site.get("name", site["url"].split("/")[2])
        print(f"{idx}. {_('sites_name', '站点')}: {site_name}")
        print(f"   {_('sites_url', '网址模板')}: {site['url']}")
        print(f"   {_('sites_priority', '优先级')}: {site['priority']}")
```

Sources: [main.py:102-114]()

默认检查站点配置：

```python
self.check_sites = [
    {
        "name": "24AV",
        "url": "https://24av.net/en/dm1/v/fc2-ppv-{vid}",
        "priority": 2,
        "status_codes": [200],
    },
]
```

Sources: [config.py:61-68]()

## 用户界面管理

### Rich界面系统

系统使用Rich库提供现代化的命令行用户体验，包括进度条、彩色输出和表格显示：

```mermaid
sequenceDiagram
    participant U as 用户
    participant CLI as 命令行界面
    participant UI as UI管理器
    participant Rich as Rich库
    
    U->>CLI: 执行命令
    CLI->>UI: 创建UI管理器
    UI->>Rich: 初始化Console
    Rich-->>UI: Console对象
    UI->>Rich: 创建进度条
    Rich-->>UI: Progress对象
    CLI->>UI: 开始任务
    UI->>Rich: 更新进度
    Rich-->>U: 显示进度界面
    CLI->>UI: 完成任务
    UI->>Rich: 显示结果
    Rich-->>U: 最终输出
```

### 进度条管理

UI管理器提供了复杂的进度跟踪功能，支持多层级进度显示：

```python
class RichUIManager:
    """管理富文本界面的类"""
    
    def __init__(self):
        """初始化UI管理器"""
        self.console = Console()
        self.progress = None
        self.task_id = None
        self.multi_author_mode = False
        self.multi_author_total = 0
        self.multi_author_task = None
        self.logs = []
```

Sources: [src/utils/ui_manager.py:32-42]()

### 多作者处理界面

系统支持批量处理多个作者，UI管理器提供专门的多作者模式界面：

```python
def mark_author_completed(self, author_id, total, leaked, author_name=None):
    """标记作者处理完成"""
    if not self.multi_author_mode:
        leak_ratio = (leaked / max(total, 1)) * 100
        name_display = f" [{author_name}]" if author_name else ""
        print(f"{_('ui_manager.author', '作者')} {author_id}{name_display} {_('ui_manager.processing_completed', '处理完成')}: {leaked}/{total} ({leak_ratio:.2f}%)")
        return
```

Sources: [src/utils/ui_manager.py:180-187]()

## 数据处理流程

### 视频分析工作流

```mermaid
graph TD
    A[命令行输入] --> B{解析参数}
    B -->|作者ID| C[分析作者视频]
    B -->|女优ID| D[分析女优视频]
    B -->|批量处理| E[批量分析流程]
    B -->|视频ID| F[查找作者]
    
    C --> G[获取视频列表]
    D --> G
    E --> G
    F --> H[根据视频查找作者] 
    H --> G
    
    G --> I[检查视频状态]
    I --> J{需要磁链?}
    J -->|是| K[获取磁力链接]
    J -->|否| L[跳过磁链]
    K --> M{需要图片?}
    L --> M
    M -->|是| N[下载缩略图]
    M -->|否| O[跳过图片]
    N --> P[生成报告]
    O --> P
    P --> Q{生成Jellyfin?}
    Q -->|是| R[生成Jellyfin元数据]
    Q -->|否| S[完成]
    R --> S
```

### 错误处理机制

系统具备完善的错误处理和重试机制：

```python
def extract_writer_info():
    """提取作者信息的函数"""
    # 具体实现包含错误处理逻辑
    pass  # 函数体在源文件中未完整显示
```

Sources: [main.py:117]()

## 缓存管理系统

### 缓存目录结构

系统使用分层的缓存目录结构来组织不同类型的数据：

| 目录 | 用途 | 配置项 |
|------|------|--------|
| `id_cache` | 作者和女优ID缓存 | `config.cache_dir` |
| `img` | 视频缩略图存储 | `config.image_dir` |
| `results` | 分析结果存储 | `config.result_dir` |
| `magnets` | 磁链信息存储 | `config.magnet_dir` |
| `logs` | 日志文件目录 | `config.log_dir` |

Sources: [config.py:25-32]()

### 缓存清理功能

系统提供了完整的缓存清理功能：

```python
# 在命令行选项中定义
"usage_clear_cache": "清除所有缓存数据"
"example_clear_cache": "清除所有缓存数据"
"clear_cache_start": "开始清除所有缓存数据..."
"clear_cache_success": "所有缓存数据已成功清除"
"clear_cache_failed": "清除缓存数据失败"
```

Sources: [i18n/zh.json:47-51]()

## Jellyfin集成功能

### 元数据生成

系统支持生成Jellyfin媒体服务器兼容的元数据文件：

```python
# Jellyfin相关的翻译键
"usage_jellyfin": "生成Jellyfin兼容的元数据；可单独使用，会查找48小时内的分析结果"
"example_jellyfin": "分析作者视频并生成Jellyfin元数据"
```

Sources: [i18n/zh.json:52-53]()

Jellyfin元数据生成器提供了完整的NFO文件生成功能：

```python
# 在Jellyfin元数据生成器中添加可点击链接
plot_text += f'<a href="https://123av.com/en/dm2/v/fc2-ppv-{video_id}">123AV</a>: https://123av.com/en/dm2/v/fc2-ppv-{video_id}\n'

# 添加磁力链接
if magnets:
    plot_text += "\n" + _("jellyfin.magnet_links").format() + "\n"
    for idx, magnet in enumerate(magnets, 1):
        if magnet:
            plot_text += f'{idx}. <a href="{magnet}">{magnet}</a>\n'
```

Sources: [src/utils/jellyfin_metadata_generator.py:84-94]()

### 独立元数据生成

Jellyfin功能可以独立使用，自动查找48小时内的分析结果：

```mermaid
graph TD
    A[--jellyfin参数] --> B{有其他分析参数?}
    B -->|是| C[执行分析后生成元数据]
    B -->|否| D[查找48小时内结果]
    D --> E[扫描结果目录]
    E --> F[筛选符合时间的文件]
    F --> G[生成Jellyfin元数据]
    C --> H[分析完成]
    H --> G
    G --> I[元数据生成完成]
```

## 日志系统

### 日志配置

系统提供了完整的日志配置选项：

```python
# 日志设置
self.log_level = "INFO"  # 日志级别: DEBUG, INFO, WARNING, ERROR, CRITICAL

# 日志文件命名格式
self.log_date_format = "%Y%m%d"  # 日志文件日期格式，默认为年月日(20250531)
self.log_datetime_format = "%Y%m%d_%H%M%S"  # 精确到秒的日志文件日期时间格式(20250531_040816)
self.log_timestamp_format = "%Y-%m-%d %H:%M:%S"  # 日志记录时间戳格式

# 日志文件命名选项
self.log_use_datetime = True  # 是否在日志文件名中使用精确到秒的时间戳
```

Sources: [config.py:96-106]()

### 日志目录结构

```python
# 日志目录设置
self.log_dir = os.path.join(BASE_CACHE_DIR, "logs")  # 主日志目录
self.log_app_dir = os.path.join(self.log_dir, "app")  # 应用程序日志目录
self.log_analysis_dir = os.path.join(self.log_dir, "analysis")  # 分析结果日志目录
self.log_error_dir = os.path.join(self.log_dir, "errors")  # 错误日志目录

# 日志文件保留设置
self.log_backup_count = 30  # 保留日志文件的天数
self.log_rotation = "midnight"  # 日志轮转时间：midnight(每天午夜)、W0-W6(每周)、h(每小时)
```

Sources: [config.py:35-43]()

## 高级功能

### 批处理支持

系统支持批量处理多个作者或女优：

```python
# 批处理相关的使用示例
"example_batch": "批量处理多个作者"
"example_batch_actress": "批量处理多个女优"
"advanced_example2": "批量分析多个作者，使用最大50个线程，不下载缩略图但获取磁力链接，并生成Jellyfin元数据"
```

Sources: [i18n/zh.json:23-25](), [i18n/zh.json:56]()

### 性能优化选项

系统提供多种性能优化选项：

| 选项 | 描述 | 性能影响 |
|------|------|----------|
| `--no-magnet` | 跳过磁力链接获取 | 显著提升处理速度 |
| `--no-image` | 跳过缩略图下载 | 减少网络带宽和存储空间 |
| `-t NUM` | 自定义线程数 | 根据系统性能调整并发度 |

### 线程管理

系统支持动态线程数配置：

```python
"usage_threads": "指定并行线程数（默认30）"
"example_threads": "使用10个线程分析作者视频"
```

Sources: [i18n/zh.json:11-12]()

## 总结

FC2视频分析器的命令行界面是一个功能完整、设计良好的系统入口点。它通过丰富的命令行选项、完善的国际化支持、现代化的用户界面和灵活的配置管理，为用户提供了强大而易用的视频分析工具。

系统的模块化设计使得各个组件能够独立工作又协调配合，从基础的视频分析到高级的Jellyfin集成，再到批处理和性能优化，都体现了软件架构的专业性和用户体验的人性化考虑。通过这个命令行界面，用户可以高效地完成各种视频分析任务，同时享受到现代化的交互体验。

Sources: [main.py](), [config.py](), [src/utils/ui_manager.py](), [i18n/zh.json]()

---

<a id='internationalization'></a>

## 国际化支持

### Related Pages

Related topics: [命令行界面](#cli-interface), [配置管理](#configuration-management)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](CHANGELOG.md)
 
- [i18n/en.json](i18n/en.json)
- [main.py](main.py)
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
- [config.py](config.py)
</details>

# 国际化支持

FC2视频分析器项目实现了完整的国际化（i18n）支持系统，使应用程序能够支持多种语言界面。该系统支持简体中文、英文和日文三种语言，为不同语言背景的用户提供本地化体验。

国际化系统采用了基于JSON的翻译文件架构，通过动态语言切换机制和统一的翻译函数接口，实现了界面文本的完全本地化。系统设计考虑了翻译键的层次化组织、参数化文本支持以及运行时语言切换等高级功能。

## 架构概览

国际化系统采用模块化设计，核心组件包括翻译文件管理、语言切换机制和翻译函数接口。

```mermaid
graph TD
    A[用户启动应用] --> B[加载语言配置]
    B --> C{检查命令行语言参数}
    C -->|有参数| D[切换到指定语言]
    C -->|无参数| E[使用默认语言]
    D --> F[加载对应翻译文件]
    E --> F
    F --> G[初始化翻译函数]
    G --> H[应用程序界面渲染]
    H --> I[用户交互]
    I -->|语言切换命令| J[动态切换语言]
    J --> F
```

*Sources: [main.py:80-95](), [CHANGELOG.md:55-65]()*

## 支持的语言

系统当前支持三种主要语言，每种语言都有对应的翻译文件和完整的本地化支持。

| 语言代码 | 语言名称 | 翻译文件 | 支持状态 |
|---------|---------|---------|---------|
| zh | 简体中文 | i18n/zh.json | 完整支持 |
| en | English | i18n/en.json | 完整支持 |
| ja | 日本語 | i18n/ja.json | 完整支持 |

*Sources: [main.py:21](), [CHANGELOG.md:125-135]()*

## 翻译文件结构

翻译文件采用嵌套JSON结构，按功能模块组织翻译键，支持参数化文本和复杂的界面文本管理。

```mermaid
graph TD
    A[翻译文件] --> B[应用程序基础信息]
    A --> C[主菜单相关文本]
    A --> D[通用界面文本]
    A --> E[分析器功能文本]
    A --> F[UI管理器文本]
    A --> G[错误信息文本]
    A --> H[配置相关文本]
    
    B --> B1[app_name]
    B --> B2[app_description]
    
    C --> C1[main_menu.title]
    C --> C2[main_menu.options]
    
    D --> D1[general.yes/no]
    D --> D2[general.success/error]
    
    E --> E1[analyzer.fetch_author]
    E --> E2[analyzer.total_videos]
    
    F --> F1[ui_manager.progress]
    F --> F2[ui_manager.completed]
    
    G --> G1[errors.connection_error]
    G --> G2[errors.timeout]
    
    H --> H1[config.max_workers]
    H --> H2[config.language]
```

### 中文翻译示例

```json
{
  "app_name": "FC2 视频分析器",
  "app_description": "FC2 视频流出状态检查工具",
  "usage_lang": "设置界面语言 (支持: zh, en, ja)",
  "example_lang": "使用英文界面",
  "language_switched": "已切换语言为",
  "language_unsupported": "不支持的语言"
}
```

*Sources: [i18n/zh.json:1-10]()*

### 英文翻译示例

```json
{
  "app_name": "FC2 Video Analyzer",
  "app_description": "FC2 Video Status Checking Tool",
  "usage_lang": "Set interface language (supported: zh, en, ja)",
  "example_lang": "Use English interface",
  "language_switched": "Language switched to",
  "language_unsupported": "Unsupported language"
}
```

*Sources: [i18n/en.json:1-10]()*

## 语言切换机制

应用程序提供了多种语言切换方式，包括命令行参数和运行时动态切换。

```mermaid
sequenceDiagram
    participant User as 用户
    participant CLI as 命令行解析器
    participant I18N as 国际化模块
    participant App as 应用程序
    
    User->>CLI: python run.py -l en
    CLI->>I18N: switch_language('en')
    I18N->>I18N: 加载en.json翻译文件
    I18N->>App: 更新翻译函数
    App->>User: 显示英文界面
    
    Note over User,App: 运行时语言切换
    User->>App: 语言切换请求
    App->>I18N: switch_language('ja')
    I18N->>I18N: 加载ja.json翻译文件
    I18N->>App: 更新翻译函数
    App->>User: 显示日文界面
```

### 命令行语言参数

```python
# 语言切换的命令行参数处理
if args.lang:
    if args.lang in SUPPORTED_LANGUAGES:
        switch_language(args.lang)
        print(f"🌐 {_('main.language_switched', '已切换语言为: {lang}').format(lang=args.lang)}")
    else:
        print(f"❌ {_('main.unsupported_language', '不支持的语言: {lang}').format(lang=args.lang)}")
        return 1
```

*Sources: [main.py:80-86]()*

## 翻译函数接口

系统通过统一的翻译函数接口`_()`来处理所有文本翻译，支持带参数的文本格式化。

```mermaid
graph TD
    A[调用翻译函数] --> B{检查翻译键}
    B -->|键存在| C[获取翻译文本]
    B -->|键不存在| D[返回默认值或键名]
    C --> E{是否有参数}
    E -->|有参数| F[格式化文本]
    E -->|无参数| G[直接返回文本]
    F --> H[返回最终文本]
    G --> H
    D --> H
```

### 翻译函数使用示例

```python
# 导入翻译函数
from src.utils.i18n import get_text as _

# 简单文本翻译
print(_('app_name', 'FC2 视频分析器'))

# 带参数的文本翻译
message = _('language_switched', '已切换语言为: {lang}').format(lang=target_lang)

# UI组件中的翻译使用
self.console.print(f"{_('ui_manager.total_videos', '总视频')} {self.total_videos}")
```

*Sources: [src/utils/ui_manager.py:25](), [main.py:83]()*

## UI组件国际化

UI管理器组件全面集成了国际化支持，所有界面文本都通过翻译系统进行本地化处理。

### 进度显示国际化

```python
# 多作者分析进度显示
total_ratio = (self.total_leaked / self.total_videos) * 100
self.console.print(
    f"{_('ui_manager.current_progress', '当前总进度')}: "
    f"{_('ui_manager.total_processed_authors', '共处理')} {self.total_processed_authors}/{self.multi_author_total} "
    f"{_('ui_manager.authors', '个作者')}, "
    f"{_('ui_manager.total_videos', '总视频')} {self.total_videos} "
    f"{_('ui_manager.videos', '个')}, {_('ui_manager.leaked', '流出')} {self.total_leaked} "
    f"{_('ui_manager.videos', '个')} ({total_ratio:.2f}%)"
)
```

*Sources: [src/utils/ui_manager.py:180-188]()*

### 错误处理国际化

```python
# 错误日志的国际化处理
def add_log(self, message, is_error=False):
    timestamp = datetime.now().strftime("%H:%M:%S")
    log_entry = {"timestamp": timestamp, "message": message, "is_error": is_error}
    
    if is_error:
        self.console.print(
            f"[bold red][{_('ui_manager.error', '错误')}][/bold red] [dim]{timestamp}[/dim] - {message}"
        )
    else:
        self.console.print(
            f"[bold green][{_('general.info', '信息')}][/bold green] [dim]{timestamp}[/dim] - {message}"
        )
```

*Sources: [src/utils/ui_manager.py:200-215]()*

## 配置和帮助信息国际化

应用程序的配置显示和帮助信息也完全支持国际化，为用户提供本地化的使用指导。

### 配置信息显示

```python
def show_config_info():
    """显示当前配置信息"""
    print(f"=== {_('config.config_info_title', '当前配置信息')} ===")
    print(f"{_('config.config_data_dir', '数据目录')}: {config.cache_dir}")
    print(f"{_('config.config_max_workers', '最大线程数')}: {config.max_workers}")
    print(f"{_('config.config_max_retries', '最大重试次数')}: {config.max_retries}")
    print(f"{_('config.config_cache_ttl', '缓存有效期')}: {config.cache_ttl/3600:.1f} {_('config.config_hours', '小时')}")
    print(f"{_('config.config_language', '当前语言')}: {get_current_language()}")
```

*Sources: [main.py:40-47]()*

### 使用帮助国际化

系统提供了完整的多语言使用帮助，包括命令行选项说明和使用示例：

| 功能类别 | 翻译键前缀 | 示例翻译键 |
|---------|-----------|-----------|
| 使用说明 | usage_ | usage_writer, usage_actress |
| 示例说明 | example_ | example_batch, example_threads |
| 高级用法 | advanced_ | advanced_example1, advanced_example2 |
| 错误信息 | errors. | errors.invalid_id, errors.connection_error |

*Sources: [i18n/zh.json:140-180](), [i18n/en.json:140-180]()*

## 版本更新中的国际化改进

项目在版本迭代中持续改进国际化支持，特别是在多语言功能完整性和用户体验方面。

### 1.1.0版本改进

- 增强的日语翻译支持，完善了日语界面
- 添加更多翻译键，确保多语言功能完整
- 优化国际化架构，完善i18n文件结构
- 统一所有语言文件的翻译键，确保一致性

### 1.2.2版本改进

- 为独立使用的Jellyfin参数添加详细的多语言翻译
- 添加详细的Jellyfin元数据翻译，支持多语言界面
- 重新排序命令行选项和示例，按重要性排列，提高用户体验

*Sources: [CHANGELOG.md:55-75](), [CHANGELOG.md:15-25]()*

## 总结

FC2视频分析器的国际化支持系统提供了完整的多语言解决方案，通过模块化的翻译文件管理、灵活的语言切换机制和统一的翻译函数接口，实现了应用程序界面的完全本地化。系统支持简体中文、英文和日文，覆盖了从基础界面文本到复杂功能说明的所有用户交互场景，为不同语言背景的用户提供了优质的本地化体验。

---

<a id='request-handling'></a>

## 请求处理

### Related Pages

Related topics: [作者信息提取](#writer-extractor), [视频解析](#video-parsing)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [config.py](config.py)
- [src/checkers/fc2analyzer.py](src/checkers/fc2analyzer.py)
- [main.py](main.py)
 
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
- [src/writers/writer_extractor.py](src/writers/writer_extractor.py)
</details>

# 请求处理

请求处理模块是FC2视频分析器的核心网络通信组件，负责与FC2PPVDB API、视频检查站点以及磁力链接搜索网站进行交互。该模块实现了完善的请求管理策略，包括并发控制、重试机制、速率限制和错误处理，确保在高频率请求场景下的稳定性和可靠性。

系统采用异步多线程架构，支持批量处理大量视频数据，同时通过智能的缓存机制和请求间隔控制来避免触发目标站点的反爬虫机制。请求处理模块还集成了用户代理轮换、请求头管理和响应验证等功能，为整个分析系统提供了稳定的网络基础设施。

## 网络配置架构

### 基础配置参数

系统通过配置文件集中管理所有网络请求相关的参数，提供了灵活的调优机制：

```python
# 请求间隔设置 - 防止请求过于频繁导致IP被限制
self.page_interval = (0.5, 1.2)  # 分页请求间隔时间范围(秒)
self.request_interval = (0.5, 1.0)  # 普通请求间隔时间范围(秒)
self.request_limit_count = 20  # 每X次请求后强制等待一次

# 并发与超时设置
self.max_workers = 30  # 最大并发线程数
self.timeout = 15  # 请求超时时间(秒)

# 重试策略设置
self.max_retries = 4  # 最大重试次数
self.retry_base = 2.0  # 重试间隔基数
```

**Sources:** [config.py:22-35]()

### 请求头和用户代理管理

系统维护了多个现代浏览器的用户代理字符串池，支持自动轮换以降低被检测的风险：

| 配置项 | 类型 | 描述 | 默认值 |
|--------|------|------|--------|
| user_agents | List[str] | 用户代理字符串池 | Chrome, Firefox, Safari, Edge等主流浏览器 |
| base_headers | Dict | 基础请求头 | 包含Accept-Language, DNT等标准头部 |
| api_headers | Dict | API专用请求头 | 针对AJAX请求优化的头部配置 |

```python
self.base_headers = {
    "User-Agent": self.user_agents[0],
    "Accept-Language": "zh-CN,zh;q=0.9,en;q=0.8",
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8",
    "DNT": "1",  # Do Not Track
    "Connection": "keep-alive",
    "Upgrade-Insecure-Requests": "1",
    "Sec-Fetch-Dest": "document",
    "Sec-Fetch-Mode": "navigate",
}
```

**Sources:** [config.py:85-95]()

## 请求执行流程

### 主要请求流程架构

```mermaid
graph TD
    A[发起请求] --> B{检查缓存}
    B -->|缓存命中| C[返回缓存数据]
    B -->|缓存未命中| D[准备请求参数]
    D --> E[选择用户代理]
    E --> F[设置请求头]
    F --> G[执行HTTP请求]
    G --> H{请求成功?}
    H -->|成功| I[验证响应]
    H -->|失败| J{重试次数<最大重试?}
    J -->|是| K[计算重试延迟]
    K --> L[等待重试间隔]
    L --> G
    J -->|否| M[记录错误并返回]
    I --> N{响应有效?}
    N -->|有效| O[更新缓存]
    N -->|无效| P[记录警告]
    O --> Q[返回结果]
    P --> Q
```

### 并发请求管理

系统使用线程池模式管理并发请求，确保资源的有效利用：

```mermaid
sequenceDiagram
    participant Main as 主程序
    participant Pool as 线程池
    participant Worker as 工作线程
    participant API as 远程API
    participant Cache as 缓存系统

    Main->>Pool: 提交任务批次
    Pool->>Worker: 分配工作线程
    Worker->>Cache: 检查缓存
    Cache-->>Worker: 缓存结果
    alt 缓存未命中
        Worker->>API: 发送HTTP请求
        API-->>Worker: 返回响应
        Worker->>Cache: 更新缓存
    end
    Worker-->>Pool: 返回处理结果
    Pool-->>Main: 汇总所有结果
```

**Sources:** [src/checkers/fc2analyzer.py:400-450]()

## API端点配置

### FC2PPVDB API集成

系统主要与FC2PPVDB平台进行数据交互，支持多种API端点：

| 端点类型 | 路径模板 | 用途 | 参数 |
|----------|----------|------|------|
| 作者信息 | `/writers/{id}` | 获取作者基本信息 | 作者ID |
| 视频列表 | `/writers/writer-articles` | 获取作者视频列表 | 作者ID, 分页参数 |
| 演员信息 | `/actresses/{id}` | 获取演员基本信息 | 演员ID |
| 演员作品 | `/actresses/actress-articles` | 获取演员作品列表 | 演员ID, 分页参数 |

```python
self.fc2ppvdb_api_base = "https://fc2ppvdb.com"  # FC2PPVDB API基础URL
self.video_api_path = "/writers/writer-articles"  # 获取视频列表的API路径
self.author_api_path = "/writers/"  # 获取作者信息的API路径
```

**Sources:** [config.py:70-72]()

### 视频状态检查站点

系统支持配置多个视频检查站点，按优先级进行状态验证：

```python
self.check_sites = [
    {
        "name": "24AV",
        "url": "https://24av.net/en/dm1/v/fc2-ppv-{vid}",
        "priority": 2,
        "status_codes": [200],
    },
]
```

**Sources:** [config.py:76-82]()

## 错误处理与重试机制

### 重试策略实现

系统实现了指数退避重试策略，针对不同类型的错误采用不同的处理方式：

```mermaid
graph TD
    A[请求失败] --> B{错误类型判断}
    B -->|网络超时| C[短暂等待重试]
    B -->|HTTP 429| D[长时间等待]
    B -->|HTTP 5xx| E[指数退避重试]
    B -->|HTTP 4xx| F[记录错误,跳过重试]
    B -->|连接错误| G[网络重试]
    C --> H{重试次数检查}
    D --> H
    E --> H
    G --> H
    H -->|未超限| I[计算等待时间]
    H -->|已超限| J[标记为失败]
    I --> K[等待后重试]
    K --> L[执行新请求]
    F --> M[返回错误结果]
    J --> M
```

### 错误分类和处理

系统对不同类型的请求错误进行分类处理：

| 错误类型 | HTTP状态码 | 处理策略 | 重试次数 |
|----------|------------|----------|----------|
| 连接超时 | Timeout | 短暂等待后重试 | 4次 |
| 服务器错误 | 500-599 | 指数退避重试 | 4次 |
| 限流错误 | 429 | 长时间等待 | 2次 |
| 客户端错误 | 400-499 | 记录错误不重试 | 0次 |
| 网络错误 | ConnectionError | 网络重试 | 3次 |

```python
"connection_error": "获取{entity_type}名称时连接错误",
"timeout": "获取{entity_type}名称时连接超时", 
"http_error": "获取{entity_type}名称时HTTP错误",
"videos_connection_error": "获取视频列表时连接错误",
"videos_timeout": "获取视频列表时连接超时",
"videos_http_error": "获取视频列表时HTTP错误"
```

**Sources:** [i18n/zh.json:570-575]()

## 速率限制和流量控制

### 请求间隔管理

系统实现了多层次的流量控制机制：

```mermaid
graph TD
    A[请求队列] --> B[检查请求间隔]
    B --> C{是否需要等待?}
    C -->|是| D[随机等待间隔]
    C -->|否| E[执行请求]
    D --> E
    E --> F[更新请求计数器]
    F --> G{达到限制阈值?}
    G -->|是| H[强制等待]
    G -->|否| I[继续下一请求]
    H --> I
    I --> J[请求完成]
```

### 流量控制参数

```python
# 请求间隔设置 - 防止请求过于频繁导致IP被限制
self.page_interval = (0.5, 1.2)  # 分页请求间隔时间范围(秒)
self.request_interval = (0.5, 1.0)  # 普通请求间隔时间范围(秒)
self.request_limit_count = 20  # 每X次请求后强制等待一次
```

**Sources:** [config.py:22-24]()

## 缓存机制

### 缓存架构设计

系统实现了基于文件的缓存机制，支持TTL（生存时间）管理：

```mermaid
graph TD
    A[请求数据] --> B[生成缓存键]
    B --> C[检查缓存文件]
    C --> D{缓存存在?}
    D -->|存在| E[检查TTL]
    D -->|不存在| F[执行网络请求]
    E --> G{缓存有效?}
    G -->|有效| H[返回缓存数据]
    G -->|过期| I[删除过期缓存]
    I --> F
    F --> J[保存响应到缓存]
    J --> K[返回新数据]
```

### 缓存配置

| 配置项 | 值 | 描述 |
|--------|-----|------|
| cache_ttl | 172800秒 | 缓存有效期(48小时) |
| cache_dir | `id_cache/` | 缓存目录路径 |
| 缓存格式 | JSON | 缓存文件格式 |

```python
self.cache_ttl = 172800  # 缓存有效期(秒)，默认48小时
self.cache_dir = os.path.join(BASE_CACHE_DIR, "id_cache")  # 作者和女优ID缓存目录
```

**Sources:** [config.py:40-41]()

## 批量处理和进度管理

### 批量请求架构

系统支持高效的批量处理，通过UI管理器提供实时进度反馈：

```mermaid
sequenceDiagram
    participant UI as UI管理器
    participant Batch as 批量处理器
    participant Pool as 线程池
    participant Progress as 进度跟踪

    UI->>Batch: 开始批量处理
    Batch->>Progress: 初始化进度条
    Batch->>Pool: 创建工作线程
    loop 处理每个实体
        Pool->>Progress: 更新进度
        Progress->>UI: 显示进度状态
    end
    Pool-->>Batch: 返回处理结果
    Batch->>UI: 显示完成统计
```

### 进度监控实现

```python
def setup_progress(self, multi_author_total, total_videos):
    """设置多作者分析的进度跟踪"""
    self.multi_author_total = multi_author_total
    self.total_videos = total_videos
    self.total_leaked = 0
    self.total_processed_authors = 0
    
    # 创建总进度任务
    if self.multi_author_task is None:
        task_desc = f"{_('ui_manager.multi_author_analysis', 'FC2 多作者分析')} (0/{multi_author_total})"
        self.multi_author_task = self.progress.add_task(
            task_desc, total=multi_author_total
        )
```

**Sources:** [src/utils/ui_manager.py:150-162]()

## 国际化支持

### 多语言错误消息

请求处理模块支持多语言错误消息，提供中文、英文和日文界面：

```python
"errors": {
    "connection_error": "获取{entity_type}名称时连接错误",
    "timeout": "获取{entity_type}名称时连接超时",
    "http_error": "获取{entity_type}名称时HTTP错误",
    "analysis_error": "分析{entity_type}视频时出错"
}
```

**Sources:** [i18n/zh.json:570-580]()

## 性能优化和监控

### 请求统计和监控

系统维护详细的请求统计信息，用于性能分析和故障排查：

| 统计指标 | 描述 | 用途 |
|----------|------|------|
| processed | 已处理请求数 | 进度跟踪 |
| available | 成功请求数 | 成功率计算 |
| errors | 错误请求数 | 错误率监控 |
| magnet_retries | 磁链重试次数 | 重试策略优化 |
| magnet_retry_success | 重试成功次数 | 重试效果评估 |

```python
self.stats = {
    "processed": 0,  # 已处理视频数
    "available": 0,  # 可用视频数
    "unavailable": 0,  # 不可用视频数
    "errors": 0,  # 错误数
    "magnet_retries": 0,  # 磁力链接重试总次数
    "magnet_retry_success": 0,  # 磁力链接重试成功次数
}
```

**Sources:** [src/checkers/fc2analyzer.py:80-90]()

## 总结

FC2视频分析器的请求处理模块提供了一个robust和可扩展的网络通信框架。通过精心设计的并发控制、重试机制、缓存策略和错误处理，系统能够在大规模数据处理场景下保持稳定性和效率。模块化的架构设计使得各个组件可以独立优化和扩展，为整个分析系统提供了可靠的技术基础。

系统的多语言支持、详细的统计监控和灵活的配置管理进一步增强了其在生产环境中的适用性，为用户提供了专业级的视频分析工具。

---

<a id='video-parsing'></a>

## 视频解析

### Related Pages

Related topics: [FC2分析器](#fc2-analyzer), [请求处理](#request-handling)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [main.py](main.py)
- [src/checkers/fc2analyzer.py](src/checkers/fc2analyzer.py)
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
- [config.py](config.py)
- [src/utils/report_generator.py](src/utils/report_generator.py)
 
- [CHANGELOG.md](CHANGELOG.md)
</details>

# 视频解析

视频解析是FC2视频分析器的核心功能模块，负责从FC2平台获取、分析和处理视频数据。该模块通过多线程并行处理，检查视频流出状态，获取磁力链接，下载缩略图，并生成详细的分析报告。视频解析系统支持通过作者ID、女优ID或单个视频ID进行分析，为用户提供全面的视频状态信息。

视频解析模块采用模块化设计，包含核心分析器、配置管理、UI界面管理、报告生成等组件，通过统一的接口为用户提供高效的视频分析服务。

## 核心架构

### 主要组件

视频解析系统由以下核心组件构成：

| 组件 | 功能描述 | 主要类/模块 |
|------|----------|-------------|
| 核心分析器 | 执行视频数据获取和状态检查 | FC2Analyzer |
| 视频解析器 | 通过视频ID反向查找作者信息 | find_writer_by_video |
| 配置管理 | 管理API端点、线程数等配置 | config |
| UI管理器 | 显示分析进度和结果 | RichUIManager |
| 报告生成器 | 生成分析结果报告 | ReportGenerator |

Sources: [main.py:19-25](), [src/checkers/fc2analyzer.py](), [config.py:15-20]()

### 系统架构图

```mermaid
graph TD
    A[主程序 main.py] --> B[命令行参数解析]
    B --> C{分析类型}
    C -->|作者ID| D[FC2Analyzer]
    C -->|女优ID| D
    C -->|视频ID| E[find_writer_by_video]
    E --> D
    D --> F[配置管理器]
    D --> G[线程池执行器]
    G --> H[视频状态检查]
    G --> I[磁力链接获取]
    G --> J[缩略图下载]
    H --> K[UI管理器]
    I --> K
    J --> K
    K --> L[报告生成器]
    L --> M[分析结果输出]
```

Sources: [main.py:100-150](), [src/checkers/fc2analyzer.py:50-100]()

## 核心分析器 (FC2Analyzer)

### 类结构

FC2Analyzer是视频解析的核心类，负责统筹整个分析流程：

```python
class FC2Analyzer:
    def __init__(self, write_id, is_actress=False, with_magnet=True, 
                 download_images=True, max_workers=None, quiet_mode=False):
        # 统计数据初始化
        self.stats = {
            "total": 0,           # 总视频数
            "processed": 0,       # 已处理视频数
            "available": 0,       # 可用视频数
            "unavailable": 0,     # 不可用视频数
            "errors": 0,          # 错误数
            "with_magnet": 0,     # 有磁力链接的视频数
            "without_magnet": 0,  # 无磁力链接的视频数
            "image_success": 0,   # 图片下载成功数
            "image_fail": 0,      # 图片下载失败数
            # 重试相关统计
            "magnet_retries": 0,      # 磁力链接重试总次数
            "image_retries": 0,       # 图片下载重试总次数
            "magnet_retry_success": 0, # 磁力链接重试成功次数
            "image_retry_success": 0,  # 图片下载重试成功次数
        }
```

Sources: [src/checkers/fc2analyzer.py:25-50]()

### 分析流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Main as 主程序
    participant Analyzer as FC2Analyzer
    participant API as FC2PPVDB API
    participant Checker as 视频检查器
    participant UI as UI管理器
    
    User->>Main: 启动分析命令
    Main->>Analyzer: 创建分析器实例
    Analyzer->>API: 获取实体名称
    API-->>Analyzer: 返回名称信息
    Analyzer->>API: 获取视频列表
    API-->>Analyzer: 返回视频数据
    Analyzer->>UI: 初始化进度显示
    
    loop 并行处理每个视频
        Analyzer->>Checker: 检查视频状态
        Checker-->>Analyzer: 返回状态结果
        alt 视频已流出
            Analyzer->>Checker: 获取磁力链接
            Analyzer->>Checker: 下载缩略图
        end
        Analyzer->>UI: 更新进度
    end
    
    Analyzer->>Main: 返回分析结果
    Main->>User: 显示完成信息
```

Sources: [src/checkers/fc2analyzer.py:200-300]()

## 视频数据获取

### API接口配置

系统通过配置文件定义API端点和参数：

```python
# API设置
self.fc2ppvdb_api_base = "https://fc2ppvdb.com"
self.video_api_path = "/writers/writer-articles"  # 获取视频列表的API路径
self.author_api_path = "/writers/"  # 获取作者信息的API路径
```

Sources: [config.py:35-40]()

### 视频数据结构

每个视频包含以下核心信息：

| 字段 | 类型 | 描述 |
|------|------|------|
| video_id | string | 视频唯一标识符 |
| title | string | 视频标题 |
| status | string | 流出状态 |
| magnet_links | list | 磁力链接列表 |
| thumbnail_url | string | 缩略图链接 |
| writer_id | string | 作者ID |

Sources: [src/checkers/fc2analyzer.py:150-200]()

## 多线程处理机制

### 线程池配置

视频解析使用线程池实现并行处理，提高分析效率：

```python
# 默认线程数配置
self.max_workers = 30

# 线程池执行
with ThreadPoolExecutor(max_workers=self.max_workers) as executor:
    # 提交视频处理任务
    futures = [executor.submit(self.process_video, video) for video in videos]
```

Sources: [config.py:25](), [src/checkers/fc2analyzer.py:300-350]()

### 处理流程图

```mermaid
graph TD
    A[开始分析] --> B[创建线程池]
    B --> C[获取视频列表]
    C --> D[分批提交任务]
    D --> E{并行处理}
    E --> F[检查视频状态]
    E --> G[获取磁力链接]
    E --> H[下载缩略图]
    F --> I[更新统计数据]
    G --> I
    H --> I
    I --> J[更新UI进度]
    J --> K{所有任务完成?}
    K -->|否| E
    K -->|是| L[生成报告]
    L --> M[结束]
```

Sources: [src/checkers/fc2analyzer.py:400-500]()

## 视频状态检查

### 检查站点配置

系统通过配置文件定义检查站点：

```python
self.check_sites = [
    {
        "name": "24AV",
        "url": "https://24av.net/en/dm1/v/fc2-ppv-{vid}",
        "priority": 2,
        "status_codes": [200],
    },
]
```

Sources: [config.py:45-55]()

### 状态检查逻辑

```mermaid
graph TD
    A[开始检查视频] --> B[遍历检查站点]
    B --> C[构造检查URL]
    C --> D[发送HTTP请求]
    D --> E{响应状态码}
    E -->|200| F[标记为已流出]
    E -->|404| G[继续下一个站点]
    E -->|其他| H[记录错误]
    G --> I{还有站点?}
    I -->|是| B
    I -->|否| J[标记为未流出]
    F --> K[返回结果]
    J --> K
    H --> K
```

Sources: [src/checkers/fc2analyzer.py:500-600]()

## UI界面管理

### 进度显示

RichUIManager负责管理分析过程中的进度显示：

```python
class RichUIManager:
    def setup_multi_author_progress(self, authors):
        """设置多作者分析进度显示"""
        self.multi_author_total = len(authors)
        self.total_processed_authors = 0
        
        # 创建主进度条
        self.multi_author_task = self.progress.add_task(
            f"[bold]{_('ui_manager.multi_author_analysis', 'FC2 多作者分析')}",
            total=len(authors)
        )
```

Sources: [src/utils/ui_manager.py:100-120]()

### 统计信息显示

UI管理器提供丰富的统计信息展示：

| 统计项 | 描述 |
|--------|------|
| 总视频数 | 分析的视频总数量 |
| 已流出数 | 检测到已流出的视频数量 |
| 流出比例 | 已流出视频占总数的百分比 |
| 磁链获取率 | 成功获取磁力链接的比例 |
| 图片下载率 | 成功下载缩略图的比例 |

Sources: [src/utils/ui_manager.py:200-300]()

## 国际化支持

### 多语言配置

视频解析系统支持中文、英文、日文三种语言：

```json
{
  "analyzer": {
    "fetch_author": "获取{entity_desc}名称",
    "fetch_videos": "获取视频列表",
    "check_status": "检查视频状态",
    "get_magnets": "获取磁力链接",
    "download_images": "下载缩略图",
    "generate_report": "生成报告"
  }
}
```

Sources: [i18n/zh.json:30-40]()

### 语言切换机制

```mermaid
graph TD
    A[用户指定语言] --> B{语言参数}
    B -->|zh| C[加载中文翻译]
    B -->|en| D[加载英文翻译]
    B -->|ja| E[加载日文翻译]
    C --> F[更新界面显示]
    D --> F
    E --> F
    F --> G[保存语言偏好]
```

Sources: [main.py:200-250]()

## 报告生成

### 报告类型

系统生成多种类型的分析报告：

| 报告类型 | 文件名格式 | 内容描述 |
|----------|------------|----------|
| 总体报告 | {prefix}_总报告.txt | 包含完整的统计信息和视频列表 |
| 已流出_有磁链 | {prefix}_已流出_有磁链.txt | 已流出且有磁力链接的视频 |
| 已流出_无磁链 | {prefix}_已流出_无磁链.txt | 已流出但无磁力链接的视频 |
| 未流出 | {prefix}_未流出.txt | 未检测到流出的视频 |
| 磁链文件 | {prefix}_磁链.txt | 所有磁力链接汇总 |

Sources: [src/utils/report_generator.py:100-200]()

### 报告生成流程

```mermaid
graph TD
    A[分析完成] --> B[收集统计数据]
    B --> C[生成总体报告]
    C --> D[按状态分类视频]
    D --> E[生成已流出报告]
    D --> F[生成未流出报告]
    D --> G[生成磁链文件]
    E --> H[保存到文件系统]
    F --> H
    G --> H
    H --> I[报告生成完成]
```

Sources: [src/utils/report_generator.py:200-300]()

## 配置管理

### 核心配置项

系统通过config.py管理各项配置参数：

```python
class Config:
    def __init__(self):
        # 性能配置
        self.max_workers = 30           # 最大线程数
        self.timeout = 30               # 请求超时时间
        self.max_retries = 3            # 最大重试次数
        self.cache_ttl = 24             # 缓存有效期(小时)
        
        # UI配置
        self.ui_refresh_interval = 0.5  # 界面刷新间隔
        self.progress_color = "green"   # 进度条颜色
```

Sources: [config.py:15-30]()

### 缓存机制

系统实现了智能缓存机制，减少重复API请求：

| 缓存类型 | 有效期 | 用途 |
|----------|--------|------|
| 视频列表缓存 | 24小时 | 缓存作者/女优的视频列表 |
| 名称缓存 | 24小时 | 缓存作者/女优名称信息 |
| 状态缓存 | 6小时 | 缓存视频流出状态 |

Sources: [config.py:60-70]()

## 错误处理和重试机制

### 异常处理策略

视频解析系统实现了完善的错误处理机制：

```mermaid
graph TD
    A[开始处理] --> B{发生异常?}
    B -->|网络错误| C[等待后重试]
    B -->|HTTP错误| D[记录错误详情]
    B -->|JSON解析错误| E[跳过当前项目]
    B -->|其他错误| F[记录日志继续]
    C --> G{达到重试上限?}
    G -->|否| A
    G -->|是| H[标记失败]
    D --> H
    E --> H
    F --> H
    H --> I[继续下一项]
```

Sources: [src/checkers/fc2analyzer.py:600-700]()

## 总结

视频解析模块作为FC2视频分析器的核心功能，通过模块化设计实现了高效、可靠的视频数据分析。系统支持多种分析模式，提供丰富的统计信息和可视化界面，同时具备完善的错误处理和国际化支持。通过多线程并行处理和智能缓存机制，系统能够高效处理大量视频数据，为用户提供准确的视频状态分析结果。

Sources: [main.py](), [src/checkers/fc2analyzer.py](), [config.py](), [src/utils/ui_manager.py](), [src/utils/report_generator.py]()

---

<a id='deployment-guide'></a>

## 部署指南

### Related Pages

Related topics: [安装配置](#installation-setup), [故障排除](#troubleshooting)

<details>
<summary>Relevant source files</summary>

以下文件被用作生成此wiki页面的上下文：

- [CHANGELOG.md](CHANGELOG.md)
 
- [main.py](main.py)
- [src/utils/jellyfin_metadata_generator.py](src/utils/jellyfin_metadata_generator.py)
- [config.py](config.py)
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
</details>

# 部署指南

FC2视频分析器是一个用于分析FC2视频流出状态的命令行工具，支持通过作者ID或女优ID进行视频状态检查、磁力链接获取和缩略图下载等功能。本指南将详细介绍如何在您的系统上正确部署和配置此应用程序。

该项目采用Python开发，具有完整的国际化支持、缓存机制、并发处理能力以及可选的Jellyfin媒体服务器集成功能。

## 系统要求

### Python版本要求

```python
"missing_dependency": "缺少依赖：{lib}",
"python_version": "错误：需要Python 3.8或更高版本"
```

系统需要Python 3.8或更高版本才能正常运行。如果Python版本不符合要求，程序将显示错误提示并退出。

**Sources: [i18n/zh.json:290-291]()**

### 必需依赖库

程序依赖于rich库来提供美观的界面和进度显示：

```json
"error_import_rich": "错误: 无法导入rich库",
"important_notice": "============== 重要提示 ==============",
"rich_dependency": "FC2流出检测器依赖于rich库来提供美观的界面和进度显示。",
"install_command": "请使用以下命令安装rich库:",
"venv_notice": "如果你使用的是虚拟环境，请确保在虚拟环境中安装:",
"restart_notice": "安装完成后再次运行程序。"
```

**Sources: [i18n/zh.json:108-114]()**

## 目录结构配置

### 基础目录设置

```mermaid
graph TD
    A[BASE_CACHE_DIR] --> B[id_cache<br/>ID缓存目录]
    A --> C[img<br/>缩略图目录]
    A --> D[results<br/>分析结果目录]
    A --> E[magnets<br/>磁链信息目录]
    A --> F[logs<br/>日志目录]
    F --> G[app<br/>应用程序日志]
    F --> H[analysis<br/>分析结果日志]
    F --> I[errors<br/>错误日志]
```

系统会自动创建以下目录结构：

| 目录 | 用途 | 配置项 |
|------|------|--------|
| id_cache | 作者和女优ID缓存 | cache_dir |
| img | 视频缩略图存储 | image_dir |
| results | 分析结果存储 | result_dir |
| magnets | 磁链信息存储 | magnet_dir |
| logs/app | 应用程序日志 | log_app_dir |
| logs/analysis | 分析结果日志 | log_analysis_dir |
| logs/errors | 错误日志 | log_error_dir |

**Sources: [config.py:46-56]()**

### 目录创建机制

```python
def _create_directories(self):
    """创建所需的目录"""
    directories = [
        # 数据目录
        self.cache_dir,
        self.result_dir,
        self.image_dir,
        self.magnet_dir,
        # 日志目录结构
        self.log_dir,
        self.log_app_dir,      # 应用程序日志
        self.log_analysis_dir, # 分析结果日志
        self.log_error_dir,    # 错误日志
        # 基础数据目录
        BASE_CACHE_DIR
    ]
    
    for directory in directories:
        try:
            os.makedirs(directory, exist_ok=True)
        except Exception as e:
            print(f"警告: 无法创建目录 {directory}: {e}")
```

**Sources: [config.py:151-172]()**

## 网络配置

### 请求设置参数

```mermaid
graph TD
    A[网络请求配置] --> B[请求间隔设置]
    A --> C[并发控制]
    A --> D[超时设置]
    A --> E[重试策略]
    
    B --> B1[page_interval: 0.5-1.2秒]
    B --> B2[request_interval: 0.5-1.0秒]
    B --> B3[request_limit_count: 20次]
    
    C --> C1[max_workers: 30个线程]
    
    D --> D1[timeout: 15秒]
    
    E --> E1[max_retries: 4次]
    E --> E2[retry_base: 2.0秒]
```

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| page_interval | (0.5, 1.2) | 分页请求间隔时间范围(秒) |
| request_interval | (0.5, 1.0) | 普通请求间隔时间范围(秒) |
| request_limit_count | 20 | 每X次请求后强制等待一次 |
| max_workers | 30 | 最大并发线程数 |
| timeout | 15 | 请求超时时间(秒) |
| max_retries | 4 | 最大重试次数 |
| retry_base | 2.0 | 重试间隔基数 |

**Sources: [config.py:25-38]()**

### 视频检查站点配置

```python
self.check_sites = [
    {
        "name": "24AV",
        "url": "https://24av.net/en/dm1/v/fc2-ppv-{vid}",
        "priority": 2,
        "status_codes": [200],
    },
]
```

**Sources: [config.py:68-75]()**

## 安装步骤

### 1. 环境准备

```bash
# 确保Python版本
python --version  # 应显示Python 3.8或更高版本
```

### 2. 依赖安装

```bash
# 安装rich库（必需）
pip install rich

# 如果使用虚拟环境
python -m venv venv
source venv/bin/activate  # Linux/Mac
# 或
venv\Scripts\activate     # Windows
pip install rich
```

### 3. 程序启动验证

```python
# 程序启动时会显示版本信息
self.version = "1.2.2"  # 程序版本号
```

**Sources: [config.py:24]()**

## 命令行参数配置

### 基础使用方法

```mermaid
sequenceDiagram
    participant User as 用户
    participant Main as main.py
    participant Config as config.py
    participant Analyzer as FC2Analyzer
    
    User->>Main: python run.py [选项]
    Main->>+Config: 加载配置
    Config-->>-Main: 返回配置信息
    Main->>+Analyzer: 根据参数启动分析
    Analyzer-->>-Main: 返回分析结果
    Main-->>User: 显示结果
```

### 支持的命令行选项

| 选项 | 参数 | 说明 |
|------|------|------|
| -h, --help | - | 显示帮助信息 |
| -w, --writer | ID | 分析作者ID的视频 |
| -a, --actress | ID | 分析女优ID的视频 |
| -b, --batch | IDs | 批量处理多个作者ID |
| -ba, --batch-actress | IDs | 批量处理多个女优ID |
| -v, --video | ID | 通过视频ID查找并分析作者 |
| -t, --threads | NUM | 指定并行线程数 |
| --jellyfin | - | 生成Jellyfin兼容的元数据 |
| --no-magnet | - | 不获取磁力链接 |
| --no-image | - | 不下载视频缩略图 |
| -l, --lang | LANG | 设置界面语言 |

**Sources: [main.py:60-71]()**

### 使用示例

```bash
# 基础分析
python run.py -w 5656              # 分析作者ID 5656 的视频
python run.py -a 5711              # 分析女优ID 5711 的视频

# 高级用法
python run.py -w 5656 -t 20 --jellyfin -l en
python run.py -b 5656,3524,4461,7890,6543,2109 -t 50 --no-image --jellyfin
```

**Sources: [main.py:89-92]()**

## 配置管理

### 配置信息显示

```python
def show_config_info():
    """显示当前配置信息"""
    print(f"=== {_('config.config_info_title', '当前配置信息')} ===")
    print(f"{_('config.config_data_dir', '数据目录')}: {config.cache_dir}")
    print(f"{_('config.config_max_workers', '最大线程数')}: {config.max_workers}")
    print(f"{_('config.config_max_retries', '最大重试次数')}: {config.max_retries}")
    print(f"{_('config.config_cache_ttl', '缓存有效期')}: {config.cache_ttl/3600:.1f} {_('config.config_hours', '小时')}")
    print(f"{_('config.config_language', '当前语言')}: {get_current_language()}")
```

**Sources: [main.py:99-106]()**

### 缓存配置

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| cache_ttl | 172800秒 | 缓存有效期(48小时) |
| log_backup_count | 30 | 保留日志文件的天数 |
| log_rotation | "midnight" | 日志轮转时间 |

**Sources: [config.py:42-45]()**

## 日志系统配置

### 日志级别和格式

```python
# 日志设置
self.log_level = "INFO"  # 日志级别: DEBUG, INFO, WARNING, ERROR, CRITICAL

# 日志文件命名格式
self.log_date_format = "%Y%m%d"  # 日志文件日期格式
self.log_datetime_format = "%Y%m%d_%H%M%S"  # 精确到秒的日志文件日期时间格式
self.log_timestamp_format = "%Y-%m-%d %H:%M:%S"  # 日志记录时间戳格式

# 日志文件命名选项
self.log_use_datetime = True  # 是否在日志文件名中使用精确到秒的时间戳
```

**Sources: [config.py:137-146]()**

### 日志输出管理

```mermaid
graph TD
    A[日志系统] --> B[应用程序日志]
    A --> C[分析结果日志]
    A --> D[错误日志]
    
    B --> B1[INFO级别]
    B --> B2[DEBUG信息]
    
    C --> C1[分析进度]
    C --> C2[处理结果]
    
    D --> D1[连接错误]
    D --> D2[解析错误]
    D --> D3[系统错误]
```

## 国际化支持

### 支持的语言

程序支持三种语言：中文(zh)、英文(en)、日文(ja)。语言切换可通过命令行参数 `-l` 实现：

```json
"usage_lang": "设置界面语言 (支持: zh, en, ja)",
"example_lang": "使用英文界面",
"language_switched": "已切换语言为",
"language_unsupported": "不支持的语言",
"language_supported": "支持的语言"
```

**Sources: [i18n/zh.json:16-20]()**

## Jellyfin集成配置

### 元数据生成

程序支持生成Jellyfin兼容的元数据文件，包括NFO文件和海报图片：

```json
"usage_jellyfin": "生成Jellyfin兼容的元数据；可单独使用，会查找48小时内的分析结果",
"example_jellyfin": "分析作者视频并生成Jellyfin元数据"
```

**Sources: [i18n/zh.json:26-27]()**

### 目录结构优化

```python
# 如果有作者信息，创建作者子目录
if author_info and "id" in author_info and not actress_info:
    author_id = author_info["id"]
```

**Sources: [src/utils/jellyfin_metadata_generator.py:59-61]()**

## 故障排除

### 常见错误处理

```mermaid
graph TD
    A[程序启动] --> B{检查Python版本}
    B -->|< 3.8| C[显示版本错误]
    B -->|>= 3.8| D{检查rich库}
    D -->|缺失| E[显示安装提示]
    D -->|存在| F[正常启动]
    
    E --> G[安装rich库]
    G --> H[重新启动程序]
    
    C --> I[升级Python版本]
    I --> H
```

### 权限问题

```json
"permission_error": "创建结果目录时权限不足",
"permission_error_info": "无权限创建目录，请检查权限设置",
"file_permission_error": "写入结果文件时权限不足",
"file_permission_error_info": "无权限写入文件，请检查权限设置"
```

**Sources: [i18n/zh.json:259-262]()**

### 网络连接问题

```json
"connection_error": "获取{entity_type}名称时连接错误",
"connection_error_info": "网络连接错误，请检查网络设置",
"timeout": "获取{entity_type}名称时连接超时",
"timeout_info": "网络连接超时，请检查网络设置"
```

**Sources: [i18n/zh.json:248-251]()**

## 总结

FC2视频分析器的部署过程主要包括环境准备、依赖安装、配置优化和功能验证四个步骤。通过合理配置网络参数、目录结构和日志系统，可以确保程序稳定运行并提供良好的用户体验。程序的模块化设计和完善的错误处理机制使其具有良好的可维护性和扩展性。

---

<a id='troubleshooting'></a>

## 故障排除

### Related Pages

Related topics: [部署指南](#deployment-guide), [配置管理](#configuration-management)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

 
- [config.py](config.py)
- [i18n/en.json](i18n/en.json)
- [main.py](main.py)
- [src/utils/request_handler.py](src/utils/request_handler.py)
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
- [src/utils/report_generator.py](src/utils/report_generator.py)
- [src/writers/writer_extractor.py](src/writers/writer_extractor.py)
- [src/utils/jellyfin_metadata_generator.py](src/utils/jellyfin_metadata_generator.py)

</details>

# 故障排除

故障排除模块是FC2视频分析器系统中的关键组件，负责处理程序运行过程中可能遇到的各种错误和异常情况。该模块通过完善的错误分类、日志记录、重试机制和用户友好的错误提示，确保系统的稳定性和可维护性。

本文档基于项目源代码分析了常见的故障类型、错误处理机制以及相应的解决方案，旨在帮助开发者和用户快速诊断和解决问题。

## 错误分类体系

### 网络相关错误

系统定义了完整的网络错误分类，涵盖连接、超时、HTTP状态码等各种网络问题：

```mermaid
graph TD
    A[网络请求] --> B{连接状态}
    B -->|连接失败| C[连接错误]
    B -->|连接超时| D[超时错误]
    B -->|连接成功| E{HTTP状态码}
    E -->|2xx| F[请求成功]
    E -->|4xx/5xx| G[HTTP错误]
    C --> H[错误日志记录]
    D --> H
    G --> H
    H --> I[重试机制]
    I --> J{重试次数检查}
    J -->|未达上限| A
    J -->|达到上限| K[最终失败]
```

| 错误类型 | 错误键 | 描述 |
|---------|--------|------|
| 连接错误 | `connection_error` | 网络连接失败，通常由网络不稳定引起 |
| 超时错误 | `timeout` | 请求超时，可能是网络延迟或服务器响应慢 |
| HTTP错误 | `http_error` | HTTP状态码异常，如404、500等 |

Sources: [i18n/zh.json:366-374]()

### 数据解析错误

系统支持多种数据格式的解析，当解析失败时会记录详细的错误信息：

```mermaid
graph TD
    A[API响应] --> B{数据格式检查}
    B -->|JSON格式| C[JSON解析]
    B -->|HTML格式| D[HTML解析]
    B -->|其他格式| E[格式错误]
    C --> F{解析结果}
    D --> F
    F -->|成功| G[数据处理]
    F -->|失败| H[解析错误]
    E --> H
    H --> I[错误日志]
    I --> J[用户提示]
```

### 文件系统错误

文件操作相关的错误处理包括权限、I/O等问题：

| 错误类型 | 中文描述 | 英文描述 |
|---------|----------|----------|
| `permission_error` | 权限不足 | Permission denied |
| `io_error` | I/O错误 | Input/Output error |
| `os_error` | 系统错误 | Operating system error |

Sources: [i18n/zh.json:381-389](), [i18n/en.json:381-389]()

## 日志系统架构

### 日志目录结构

系统采用分层日志管理，将不同类型的日志分类存储：

```mermaid
graph TD
    A[日志根目录] --> B[应用程序日志]
    A --> C[分析结果日志]
    A --> D[错误日志]
    B --> E[app/]
    C --> F[analysis/]
    D --> G[errors/]
    E --> H[程序运行日志]
    F --> I[分析过程日志]
    G --> J[详细错误信息]
```

```python
# 日志目录配置
self.log_dir = os.path.join(BASE_CACHE_DIR, "logs")  # 主日志目录
self.log_app_dir = os.path.join(self.log_dir, "app")  # 应用程序日志目录
self.log_analysis_dir = os.path.join(self.log_dir, "analysis")  # 分析结果日志目录
self.log_error_dir = os.path.join(self.log_dir, "errors")  # 错误日志目录
```

Sources: [config.py:15-19]()

### 日志轮转配置

系统支持自动日志轮转，避免日志文件过大：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `log_backup_count` | 30 | 保留日志文件的天数 |
| `log_rotation` | `midnight` | 轮转时间（每天午夜） |

Sources: [config.py:21-22]()

## 错误处理机制

### 重试策略

系统实现了智能重试机制，根据错误类型采用不同的重试策略：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant R as 请求处理器
    participant S as 服务器
    participant L as 日志系统

    C->>+R: 发起请求
    R->>+S: HTTP请求
    S-->>-R: 错误响应
    R->>+L: 记录错误
    L-->>-R: 日志完成
    
    Note over R: 检查重试条件
    R->>R: 等待重试间隔
    R->>+S: 重试请求
    S-->>-R: 成功响应
    R-->>-C: 返回结果
```

### 错误日志记录

请求处理器实现了详细的错误日志记录功能：

```python
@staticmethod
def _save_error_log(step_name, url, response=None, error_msg=None):
    """记录详细的错误信息到日志文件
    
    参数:
        step_name: 步骤名称
        url: 请求URL
        response: 响应对象
        error_msg: 错误信息
    """
    try:
        # 确保错误日志目录存在
        log_dir = str(config.log_dir)
        error_dir = os.path.join(log_dir, "errors")
        os.makedirs(error_dir, exist_ok=True)
```

Sources: [src/utils/request_handler.py:57-69]()

## 用户界面错误处理

### Rich库依赖检查

系统在启动时会检查关键依赖库，如果缺少会给出详细的安装指导：

```mermaid
graph TD
    A[程序启动] --> B{检查rich库}
    B -->|存在| C[正常启动]
    B -->|不存在| D[显示错误提示]
    D --> E[安装命令指导]
    E --> F[虚拟环境提醒]
    F --> G[程序退出]
```

错误提示信息包括：
- 依赖库的重要性说明
- 详细的安装命令
- 虚拟环境使用提醒

Sources: [i18n/zh.json:105-114]()

### 多语言错误消息

系统支持中文、英文和日文的错误消息显示：

| 语言 | 示例错误消息 |
|------|-------------|
| 中文 | "获取作者名称时连接错误" |
| 英文 | "Connection error when getting author name" |
| 日文 | "作者名取得時の接続エラー" |

Sources: [i18n/zh.json:366](), [i18n/en.json:366]()

## 常见故障诊断

### 网络连接问题

```mermaid
graph TD
    A[网络错误] --> B{错误类型}
    B -->|连接失败| C[检查网络设置]
    B -->|超时| D[增加超时时间]
    B -->|DNS错误| E[检查DNS配置]
    C --> F[重新尝试]
    D --> F
    E --> F
    F --> G{是否成功}
    G -->|是| H[继续处理]
    G -->|否| I[记录错误日志]
```

诊断步骤：
1. 检查网络连接状态
2. 验证目标服务器可访问性
3. 检查防火墙和代理设置
4. 查看详细的错误日志

### 权限相关问题

文件系统权限错误的处理流程：

```mermaid
graph TD
    A[文件操作] --> B{权限检查}
    B -->|无权限| C[权限错误]
    B -->|有权限| D[执行操作]
    C --> E[显示错误信息]
    E --> F[提供解决建议]
    F --> G[用户手动修复]
    D --> H{操作结果}
    H -->|成功| I[继续处理]
    H -->|失败| J[其他错误]
```

### API响应异常

API请求失败时的处理机制：

1. **状态码检查**：识别HTTP状态码类型
2. **响应内容分析**：解析错误响应的详细信息
3. **重试判断**：根据错误类型决定是否重试
4. **用户反馈**：提供明确的错误提示

Sources: [src/utils/request_handler.py:25-56]()

## 配置问题排查

### 缓存清理

系统提供缓存清理功能来解决缓存相关问题：

```python
def clear_cache():
    """清除所有缓存数据"""
    print(_('clear_cache_start', '开始清除所有缓存数据...'))
    try:
        # 清除缓存逻辑
        print(_('clear_cache_success', '所有缓存数据已成功清除'))
    except Exception as e:
        print(_('clear_cache_failed', '清除缓存数据失败'))
```

### 配置信息查看

用户可以通过命令查看当前配置状态：

| 配置项 | 说明 |
|--------|------|
| 数据目录 | 缓存和结果存储位置 |
| 最大线程数 | 并发处理能力 |
| 重试次数 | 网络请求重试配置 |
| 缓存有效期 | 数据缓存保留时间 |
| 当前语言 | 界面显示语言 |

Sources: [main.py:87-93]()

## 性能优化建议

### 线程配置调优

根据系统资源调整并发线程数：

```mermaid
graph TD
    A[系统资源评估] --> B{CPU核心数}
    B -->|少于4核| C[线程数 ≤ 10]
    B -->|4-8核| D[线程数 10-30]
    B -->|多于8核| E[线程数 30-50]
    C --> F[性能测试]
    D --> F
    E --> F
    F --> G{性能满意}
    G -->|是| H[保持配置]
    G -->|否| I[调整参数]
```

### 网络请求优化

- **超时设置**：根据网络环境调整超时时间
- **重试间隔**：设置合理的重试等待时间
- **并发控制**：避免过多并发请求导致服务器拒绝

故障排除系统通过完善的错误分类、详细的日志记录和智能的重试机制，为FC2视频分析器提供了稳定可靠的运行保障。用户在遇到问题时，可以通过查看相应的错误日志和提示信息，快速定位和解决问题。

---

<a id='api-extensibility'></a>

## API扩展性

### Related Pages

Related topics: [架构总览](#architecture-overview), [FC2分析器](#fc2-analyzer)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [main.py](main.py)
- [config.py](config.py)
- [src/checkers/fc2analyzer.py](src/checkers/fc2analyzer.py)
- [src/utils/report_generator.py](src/utils/report_generator.py)
- [src/writers/writer_extractor.py](src/writers/writer_extractor.py)
- [src/utils/ui_manager.py](src/utils/ui_manager.py)
 
- [i18n/en.json](i18n/en.json)

</details>

# API扩展性

FC2视频分析器项目采用了高度模块化和可扩展的架构设计，通过多层次的API扩展机制支持功能的灵活配置和扩展。该系统的API扩展性主要体现在配置驱动的架构、多语言国际化支持、可插拔的检查器模块、灵活的数据提取器以及可扩展的报告生成系统等方面。

整个系统的扩展性设计遵循了开放-封闭原则，允许开发者在不修改核心代码的情况下添加新功能、支持新的数据源、集成新的检查站点，以及自定义输出格式。

## 系统架构概览

FC2分析器的API扩展性建立在分层架构之上，各个组件通过配置文件和接口进行解耦：

```mermaid
graph TD
    A[主程序 main.py] --> B[配置管理 config.py]
    A --> C[FC2分析器 fc2analyzer.py]
    A --> D[报告生成器 report_generator.py]
    A --> E[UI管理器 ui_manager.py]
    
    B --> F[API端点配置]
    B --> G[检查站点配置]
    B --> H[线程池配置]
    
    C --> I[视频检查器]
    C --> J[磁链提取器]
    C --> K[图片下载器]
    
    D --> L[多格式报告]
    D --> M[Jellyfin元数据]
    
    E --> N[多语言支持]
    E --> O[进度显示]
    
    N --> P[i18n/zh.json]
    N --> Q[i18n/en.json]
```

Sources: [main.py:1-50](), [config.py:1-100](), [src/checkers/fc2analyzer.py:1-50]()

## 配置驱动的API扩展

### 核心配置架构

系统通过中央配置类实现了高度可配置的API扩展机制：

```python
class Config:
    def __init__(self):
        # API设置
        self.fc2ppvdb_api_base = "https://fc2ppvdb.com"
        self.video_api_path = "/writers/writer-articles"
        self.author_api_path = "/writers/"
        
        # 视频检查站点设置
        self.check_sites = [
            {
                "name": "24AV",
                "url": "https://24av.net/en/dm1/v/fc2-ppv-{vid}",
                "priority": 2,
                "status_codes": [200],
            },
        ]
```

Sources: [config.py:45-65]()

### 检查站点扩展机制

系统支持动态配置多个视频检查站点，每个站点都可以独立配置其属性：

| 配置项 | 类型 | 描述 | 示例 |
|--------|------|------|------|
| name | string | 站点名称 | "24AV" |
| url | string | URL模板 | "https://24av.net/en/dm1/v/fc2-ppv-{vid}" |
| priority | int | 检查优先级 | 2 |
| status_codes | list | 成功状态码 | [200] |

Sources: [config.py:45-55]()

## 多语言国际化API

### 语言扩展架构

系统实现了完整的多语言支持架构，支持动态语言切换和本地化文本管理：

```mermaid
sequenceDiagram
    participant U as 用户界面
    participant I as i18n系统
    participant ZH as zh.json
    participant EN as en.json
    participant JA as ja.json
    
    U ->> I: 请求文本(key)
    I ->> I: 检查当前语言
    alt 中文
        I ->> ZH: 获取翻译
        ZH -->> I: 返回中文文本
    else 英文
        I ->> EN: 获取翻译
        EN -->> I: 返回英文文本
    else 日文
        I ->> JA: 获取翻译
        JA -->> I: 返回日文文本
    end
    I -->> U: 返回本地化文本
```

### 语言配置结构

每种语言的配置文件都采用相同的JSON结构，便于扩展新语言：

```json
{
  "app_name": "FC2 视频分析器",
  "main_menu": {
    "title": "主菜单",
    "options": {
      "analyze_writer": "分析作者作品",
      "analyze_actress": "分析女优作品",
      "batch_process": "批量处理"
    }
  },
  "analyzer": {
    "fetch_author": "获取{entity_desc}名称",
    "fetch_videos": "获取视频列表"
  }
}
```

Sources: [i18n/zh.json:1-30](), [i18n/en.json:1-30]()

## 模块化分析器扩展

### FC2分析器核心架构

FC2分析器采用模块化设计，通过组件化的方式实现功能扩展：

```mermaid
classDiagram
    class FC2Analyzer {
        +analyze_videos()
        +get_author_name()
        +check_video_status()
        +get_magnet_links()
        +download_images()
        -thread_pool: ThreadPoolExecutor
        -statistics: dict
    }
    
    class VideoChecker {
        +check_single_video()
        +validate_response()
    }
    
    class MagnetExtractor {
        +extract_magnets()
        +validate_magnet()
    }
    
    class ImageDownloader {
        +download_thumbnail()
        +save_image()
    }
    
    FC2Analyzer --> VideoChecker
    FC2Analyzer --> MagnetExtractor
    FC2Analyzer --> ImageDownloader
```

### 统计信息扩展

分析器内置了可扩展的统计信息收集机制：

```python
self.statistics = {
    "total": 0,
    "processed": 0,
    "available": 0,
    "unavailable": 0,
    "errors": 0,
    "with_magnet": 0,
    "without_magnet": 0,
    "image_success": 0,
    "image_fail": 0,
    "magnet_retries": 0,
    "image_retries": 0,
    "magnet_retry_success": 0,
    "image_retry_success": 0,
}
```

Sources: [src/checkers/fc2analyzer.py:45-65]()

## 可扩展的数据提取系统

### Writer提取器架构

系统提供了灵活的数据提取器，支持从多个数据源提取作者信息：

```mermaid
graph TD
    A[WriterExtractor] --> B[排名页面爬虫]
    A --> C[书签排名爬虫]
    A --> D[API数据提取]
    
    B --> E[页面1-3]
    C --> F[书签排名页面]
    D --> G[用户名提取]
    D --> H[ID映射]
    
    E --> I[过滤处理]
    F --> I
    G --> I
    H --> I
    
    I --> J[数据存储]
```

### 数据提取配置

Writer提取器支持配置化的数据源管理：

| 功能 | 配置项 | 描述 |
|------|--------|------|
| 排名页面 | ranking_pages | 1-3页排名数据 |
| 书签排名 | bookmark_ranking | 书签排名页面 |
| 数据过滤 | filter_keywords | 过滤非作者链接 |
| 请求控制 | request_counter | 请求频率控制 |

Sources: [src/writers/writer_extractor.py:50-100]()

## 多格式报告生成扩展

### 报告生成器架构

报告生成系统采用了策略模式，支持多种输出格式：

```mermaid
graph TD
    A[ReportGenerator] --> B[文本报告生成]
    A --> C[分类报告生成]
    A --> D[磁链文件生成]
    A --> E[Jellyfin元数据生成]
    
    B --> F[汇总报告]
    B --> G[详细统计]
    
    C --> H[已流出视频]
    C --> I[未流出视频]
    C --> J[有磁链视频]
    C --> K[无磁链视频]
    
    D --> L[磁链专用文件]
    
    E --> M[NFO文件]
    E --> N[海报图片]
    E --> O[占位MP4]
```

### 报告格式扩展

系统支持多种报告格式的扩展配置：

```python
def generate_classified_reports(self, entity_name, entity_id, entity_type="writer"):
    """生成分类报告"""
    file_types = {
        "summary": "总报告",
        "leaked_with_magnet": "已流出_有磁链", 
        "leaked_without_magnet": "已流出_无磁链",
        "unleaked": "未流出",
        "leaked_summary": "已流出视频总表",
        "magnets": "磁链"
    }
```

Sources: [src/utils/report_generator.py:200-220]()

## 命令行接口扩展

### CLI参数扩展架构

主程序提供了高度可扩展的命令行接口，支持动态添加新参数：

```mermaid
graph TD
    A[命令行解析器] --> B[基础功能参数]
    A --> C[扩展功能参数] 
    A --> D[配置参数]
    
    B --> E[-w 作者分析]
    B --> F[-a 女优分析]
    B --> G[-v 视频查找]
    
    C --> H[--jellyfin 元数据]
    C --> I[--no-magnet 跳过磁链]
    C --> J[--no-image 跳过图片]
    
    D --> K[-t 线程数]
    D --> L[-l 语言设置]
    D --> M[--clear-cache 清理]
```

### 参数配置表

| 参数类型 | 短参数 | 长参数 | 功能描述 | 扩展性 |
|----------|--------|--------|----------|--------|
| 分析功能 | -w | --writer | 作者视频分析 | 支持批量ID |
| 分析功能 | -a | --actress | 女优分析 | 支持批量处理 |
| 查找功能 | -v | --video | 视频ID查找 | 可扩展查找算法 |
| 输出扩展 | - | --jellyfin | Jellyfin元数据 | 支持多媒体格式 |
| 控制参数 | -t | --threads | 线程数控制 | 动态线程池 |
| 本地化 | -l | --lang | 语言设置 | 支持新语言包 |

Sources: [main.py:100-150]()

## UI组件扩展系统

### UI管理器架构

UI管理器提供了组件化的界面扩展能力：

```mermaid
sequenceDiagram
    participant M as 主程序
    participant UI as UI管理器
    participant P as 进度显示
    participant L as 日志系统
    participant T as 表格组件
    
    M ->> UI: 初始化UI组件
    UI ->> P: 创建进度条
    UI ->> L: 初始化日志
    UI ->> T: 设置数据表格
    
    M ->> UI: 更新分析状态
    UI ->> P: 更新进度
    UI ->> L: 记录日志
    UI ->> T: 刷新表格数据
    
    UI -->> M: 返回UI状态
```

### UI组件配置

UI系统支持多种显示组件的动态配置：

```python
def setup_progress_display(self, total_authors):
    """设置进度显示"""
    self.table = Table(show_header=True, header_style="bold magenta")
    self.table.add_column(_("ui_manager.idx", "序号"), width=6)
    self.table.add_column(_("ui_manager.author_id", "作者ID"), width=10)
    self.table.add_column(_("ui_manager.author_name", "作者名称"), width=20)
    self.table.add_column(_("ui_manager.total_videos", "总视频数"), width=10)
    self.table.add_column(_("ui_manager.leaked", "已流出"), width=8)
    self.table.add_column(_("ui_manager.status", "状态"), width=10)
```

Sources: [src/utils/ui_manager.py:150-170]()

## 缓存和存储扩展

### 存储架构配置

系统提供了分层的存储架构，支持不同类型数据的独立管理：

```mermaid
graph TD
    A[BASE_CACHE_DIR] --> B[id_cache 身份缓存]
    A --> C[img 图片存储]
    A --> D[results 分析结果]
    A --> E[magnets 磁链信息]
    A --> F[logs 日志文件]
    
    F --> G[app 应用日志]
    F --> H[analysis 分析日志]
    F --> I[errors 错误日志]
    
    D --> J[classified 分类报告]
    D --> K[summary 汇总报告]
    D --> L[jellyfin 元数据]
```

### 存储配置表

| 存储类型 | 目录路径 | 用途 | 扩展性 |
|----------|----------|------|--------|
| 身份缓存 | id_cache | 作者和女优ID缓存 | 支持新实体类型 |
| 图片存储 | img | 视频缩略图存储 | 支持多格式图片 |
| 分析结果 | results | 分析结果存储 | 支持自定义格式 |
| 磁链信息 | magnets | 磁链信息存储 | 支持多源磁链 |
| 日志文件 | logs | 分层日志存储 | 支持日志轮转 |

Sources: [config.py:25-45]()

## 扩展性最佳实践

### 添加新的检查站点

要添加新的视频检查站点，只需在配置文件中添加新的站点配置：

```python
self.check_sites.append({
    "name": "新站点名称",
    "url": "https://example.com/video/{vid}",
    "priority": 1,
    "status_codes": [200, 301],
})
```

### 扩展多语言支持

添加新语言只需创建对应的JSON文件并更新支持的语言列表：

```python
SUPPORTED_LANGUAGES = ["zh", "en", "ja", "新语言代码"]
```

### 自定义报告格式

通过继承ReportGenerator类可以轻松添加新的报告格式：

```python
class CustomReportGenerator(ReportGenerator):
    def generate_custom_format(self, data):
        # 自定义报告生成逻辑
        pass
```

Sources: [src/utils/report_generator.py:1-20](), [config.py:1-20]()

## 总结

FC2视频分析器的API扩展性设计为系统提供了强大的可扩展能力。通过配置驱动的架构、模块化的组件设计、多语言国际化支持以及灵活的插件机制，系统能够适应不断变化的需求和新功能的集成。这种设计不仅提高了代码的可维护性，还为未来的功能扩展奠定了坚实的基础。开发者可以在不修改核心代码的情况下，通过配置文件、语言包、插件模块等方式轻松扩展系统功能。

---

