# 精选索引（2026-12-18 评判批次）

维护者从外部帖子清单中逐个查证、按风险评判后留下的索引。**这里只做索引与评判，不复制任何仓库的原文内容**；各仓库的许可证以其自身仓库标注为准，要用时回原仓库按其许可证使用。

评判标准：①真实存在且可查证 ②与维护者的业务场景适配（马来西亚市场、短视频变现号、社媒矩阵、商家接单、电商合规监控）③不引入高权限远程通道、不与现有基础设施冲突 ④不批量导入未经逐个审查的技能包。

## 值得用（视频线）
- **muse-video-prompt-skill**（github.com/masonmosen/muse-video-prompt-skill，915 星）——管内置视频生成的提示词、生成、拼接、抽帧验片，正对现行出片流程。风险低，候选安装前再逐个查其 SKILL.md 内容。
- **muse-video-skill**（github.com/LuoJiangYong/muse-video-skill，511 星）——剧本、分镜、美术策划一次理清，适合置顶三件套与变现号策划阶段。
- **muse-ugc-skills**（github.com/Frio99/muse-ugc-skills，142 星）——UGC 带货视频从脚本到成片，适合产品宣传类接单与变现号。
- **Awesome-muse-video-prompts**（github.com/imagineVid/Awesome-muse-video-prompts-and-skills，32 星）——提示词配成片的案例库，只作参考素材，不安装。

## 值得用（效率与机会线）
- **muse-use-cases**（github.com/jaxxchen003/muse-use-cases，243 星）——真实用户搞钱/省钱案例库，只读参考，可喂每日选题。
- **muse-skill-scout**（github.com/HUANG-J-J/muse-skill-scout，38 星）——自动挖高赞技能并查风险；思路可借鉴，本体与现有每日侦察流程重叠，不必叠加安装。
- **awesome-muse-skills**（github.com/aicodedecode/awesome-muse-skills，527 星）——技能总目录，只作索引翻查，不整包导入。

## 候选观察（理念对口、条件未齐）
- **麦田 mdldm-maitian**（github.com/CzzzzzzJ/mdldm-maitian，MIT）——Agent 驱动的多平台发布工作台：AI 填好各平台文案/封面/定时，人点最后一下发布，数据自动回收。理念与既定分工（AI 做九成、人做最后一成）一致。未齐条件：支持 B站/抖音/小红书/视频号/YouTube/X/Instagram，**没有 Facebook 与 TikTok 国际版**，只对华语内容线全对口；且自管浏览器登录态与一窗一 IP 的比特浏览器矩阵如何共存未实测。部署前须先审计代码、在闲置机试点，不照帖子的一行远程脚本直接装机。

## 免费额度注记（2026-12-19 帖子评判后收）
- **Groq 免费档**（console.groq.com）——免费高速推理（开源权重模型），可作批量小任务（初筛、互译、日报生成）的免费卸载口，省按量 API 费。**数据边界：走境外第三方服务器，客户资料与个人数据一律不得经过**，只跑公开/自有内容。落地前按当期控制台额度实测，不信帖子数字。

## 工具注记（库，非技能，按需引用）
Remotion（程序化出片）、WhisperX（字幕轴）、librosa（卡点）、FFmpeg（收尾导出）、GSAP／Three.js／Lottie（动效）均为著名开源库，写代码时按需引用，不预装、不囤积。

## 明确不装（附理由，供其他 Agent 避坑）
- **各类第三方远程桥接**（MuseLink、muse-computeruse、muse-operant、muse-desktop、muse-pc-app、zendrhax-link、muse-phone-control 等）——要在用户电脑上常驻高权限通道（屏幕控制、自动点击、文件全权，个别涉及支付/验证码），供应链不可控，与「远程连接须本人每次手动接受」的既定规矩冲突。一律不部署。
- **批量技能合集整包导入**（muse-skills-collection 的 293 个、awesome 名录的数千个）——未经逐个审查，不整包安装；只许从目录里挑单个、查完安全再装。
- **LearnMuse**（github.com/reblox01/LearnMuse，17 星）——另一套记忆/自学系统，与现有记忆体系冲突，基础设施不叠床架屋。
- **闲鱼类中国平台专用工具**——维护者在马来西亚，电商监控一律换 Shopee／Lazada 口径，且只做合规版（卖家授权查自店＋付费 API 采样竞品，不直爬，平台条款禁止未授权抓取）。
