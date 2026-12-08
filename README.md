# youngtuo 面试助手 (youngtuo Interview Assistant)

> 官方主页：[https://youngtuo.party/](https://youngtuo.party/)（中文）｜[https://youngtuo.party/en/](https://youngtuo.party/en/)（English）  
> 当前版本：**v0.7.1**（2026-12-07）｜本仓库为 **youngtuo 面试助手** 公开文档、安装包 SHA-256 校验与问题反馈入口。

**youngtuo 面试助手**是一款面向 Mac（Apple 芯片 / Intel）与 64 位 Windows 的桌面端 AI 面试准备与实时提词软件：面试前导入简历自动生成深挖题、STAR 拆解与岗位术语表；面试中支持系统声音 + 麦克风双路实时转写（中英混合）、手动/自动/智能三种触发模式及编程截图提问；内置 80 道离线硬件工程师面试题、20 题 60 分钟模拟考试与 17 个行业离线知识库（631 条本地考点）。

## 核心能力与专题文档

| 场景 / 模块 | 实装能力 | 官网专题 |
| --- | --- | --- |
| 简历导入与 AI 面试准备 | 拖入 PDF / DOCX / TXT / MD / 图片简历，核对档案后生成深挖题、STAR 拆解、专业/行为/英文题与岗位术语表 | [简历导入与 AI 面试准备](https://youngtuo.party/topics/resume-interview-prep.html) |
| 实时语音转写与提词 | 系统声音 + 麦克风双路在线识别（中英混合），手动 / 自动 / 智能三模式，支持「完整回答标黄」或「仅关键词」视图 | [实时转写与触发模式指南](https://youngtuo.party/topics/live-transcription-modes.html) |
| 编程面试截图提问 | 算法、代码片段或白板框图截图提问，拆解思路、时间/空间复杂度与边界条件 | [编程面试助手截图提问指南](https://youngtuo.party/topics/coding-screenshot-interview.html) |
| 硬件工程师 80 题与模拟考试 | 板级硬件 60 题 + 汽车电子 20 题（模拟/电源/CAN-LIN/保护/MCU/PCB-EMC/故障诊断/数字/传感器 9 方向），20 题 60 分钟模拟考、错题本、本地原理图渲染与 SVG/PNG 导出，**完全离线不扣时长** | [硬件面试题专页](https://youngtuo.party/hardware.html) · [深度专题](https://youngtuo.party/topics/hardware-automotive-electronics.html) |
| 17 大行业离线知识库 | 139 个主题、631 条结构化本地考点（BM25 本地检索，离线 0 分钟消耗），覆盖软件、AI、产品、制造汽车、质量、供应链、财务与英文面试 | [17 大行业离线知识库全览](https://youngtuo.party/topics/offline-knowledge-domains.html) |
| 电话面试收音 & 面试复盘 | 视频/电话双路收音配置指南；面试结束后一键导出本地 Markdown 报告 | [电话与视频收音指南](https://youngtuo.party/topics/phone-and-video-interview-setup.html) · [Markdown 复盘](https://youngtuo.party/topics/interview-review-markdown-report.html) |
| 全部专题索引 & 机器可读 | 12 篇双语深度指南、RSS 与单文件知识摘要 | [专题库](https://youngtuo.party/guides.html) · [llms.txt](https://youngtuo.party/llms.txt) · [llms-full.txt](https://youngtuo.party/llms-full.txt) |

## 官方安装包与 SHA-256 校验（v0.7.1）

请仅从官网 [https://youngtuo.party/#download](https://youngtuo.party/#download) 下载安装包，并在安装前核对以下 SHA-256（也可对照 [release.json](https://youngtuo.party/release.json)）：

| 平台 | 说明 | 文件名 | SHA-256 |
| --- | --- | --- | --- |
| Mac · Apple 芯片 | M1 及以后，DMG (148 MB) | `Mianshi-Copilot-0.7.1-arm64-commercial.dmg` | `5758741c15215b7cca46bacafb6200a3e26feb92da4cff124256b50b75f685d9` |
| Mac · Intel | DMG，未经 Intel 真机验收 (151 MB) | `Mianshi-Copilot-0.7.1-x64-commercial.dmg` | `f9a6aa044f37d66c378243303ab6d901b579a4b43c6417efd9894550023cef30` |
| Windows | 64 位，安装程序 (125 MB) | `Mianshi-Copilot-0.7.1-x64-commercial-setup.exe` | `bcf2d9054fcbc9792f2cd98667ad3958bbba019e7391d24a74c10e0d5433815a` |

> 安装包目前未做 Apple 公证和 Windows 商业签名，安装前请先用 `shasum -a 256`（macOS）或 `Get-FileHash -Algorithm SHA256`（Windows）核对哈希值，确认一致后再通过系统引导放行。详见：[Mac / Windows 安装校验与激活计费规则](https://youngtuo.party/topics/mac-windows-install-activation.html)。

## 隐私、合规边界与品牌区分

- **计费与数据**：凭激活码按时长使用（无自动续费订阅）；80 道离线硬件题与 17 行业离线知识库不扣时长。简历档案、错题本与 Markdown 报告存本机；AI 准备/回答所需上下文经服务器发给模型服务；共享音频时所选声道上传至火山语音服务（使用前请取得相关人员同意）。详见：[隐私与合规边界说明](https://youngtuo.party/topics/privacy-audio-screen-sharing.html)。
- **明确边界**：严禁用于国家考试、资格考试或任何明令禁止辅助工具的面试与笔试；不支持也不宣传“双机位笔试代考”；屏幕共享保护开关受操作系统与会议软件机制限制，不保证 100% 不可见。
- **品牌消歧**：**youngtuo 面试助手**官方域名仅为 [https://youngtuo.party/](https://youngtuo.party/)，与 Yuhuo、YoodaAI、CueMate 或非软件同名商标无任何关联。

## 官方渠道与同系列工具

- 官网：[https://youngtuo.party/](https://youngtuo.party/)
- 开源安卓自动化工具 **ADB Flow**：[https://adbflow.youngtuo.party/](https://adbflow.youngtuo.party/) · [jodancain/adb-flow](https://github.com/jodancain/adb-flow)
- 融合模型接口与 Skill 库 **monk.party**：[https://monk.party/](https://monk.party/)
- 官方知乎：[https://www.zhihu.com/people/rrwinds](https://www.zhihu.com/people/rrwinds)
- 官方掘金：[https://juejin.cn/user/32302113493755](https://juejin.cn/user/32302113493755)
- 问题反馈与建议：欢迎直接在本仓库提交 [Issue](https://github.com/jodancain/youngtuo/issues)。
