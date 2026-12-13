# 浩瀚心辰｜创作流程与 AIGC 协作

[返回项目](https://github.com/Zhiyuan-Xiong/heartverse) · [查看版本对照](https://xiongzhiyuan-portfolio.pages.dev/zh/work/heartverse/#making) · [体验互动礼物](https://heartverse-live.mystic-scout-0082.chatgpt.site/)

我把一个问题放在每一轮评审的开头。观众能不能从运动的画面里看出，主播正在为自己做一件礼物？

## 创作分工

```mermaid
flowchart LR
  A["我提出双向回礼"]:::human --> B["AIGC 辅助搜集参考"]:::ai
  B --> C["我编排分镜与运镜"]:::human
  C --> D["脚本辅助建模与预演"]:::ai
  D --> E["我审定造型、表演与光影"]:::human
  E --> F["分段渲染与 WebAR 体验"]:::output
  E -. "同帧对照与连播复核" .-> C
  classDef human fill:#dcefe5,stroke:#7caa96,color:#183d30;
  classDef ai fill:#eee8fa,stroke:#ada0d0,color:#392c57;
  classDef output fill:#fbefd3,stroke:#cbb574,color:#58461c;
```

## 从提案到原型的十步

| 阶段 | 设计问题 | 我的处理与工具分工 | 阶段产出 |
| --- | --- | --- | --- |
| **01 提出概念** | 让观众看到自己的心意被接住 | 把一句感谢拆成两个动作。观众送心，主播用双手比心。 | 双向回礼提案 |
| **02 完善玩法** | 让主播能自己决定停留时长 | 早期试过握拳、展掌收尾。我改为连完一组星座后，由主播决定是否继续。 | 手势和回礼规则 |
| **03 筛选参考** | 选择适合竖屏的轮廓与颜色 | 我用 AIGC 辅助整理轨道、地貌和材质参考，选定干净的同心圆、蓝紫色面与青色轮廓光。 | 视觉方向 |
| **04 绘制分镜** | 把心与宇宙的尺度差拍出来 | 先正视星环，再压低视点。沿旋涡穿入心核，最后看清完整的球体。 | 四段构图 |
| **05 镜头预演** | 检验空间连续性 | 我把连星和巡航加到分镜后半段，在 Blender 里用简模试镜。让近处的行星先掠过，远处的飞船移动得更慢。 | 六段动作预演 |
| **06 搭建初模** | 从远景轮廓过渡到地表细节 | 我控制球体、居所和配件的比例。用脚本辅助沿球面法线摆放建筑，保留圆润的天际线。 | 同一场景中的可复用模型 |
| **07 调整表演** | 让观众看清宇航员在回应谁 | 把转头、抬手、收臂和转身分开。第 75 至 105 帧重新调整相机转弯速度，让侧转接上螺旋推进。 | V04 至 V06 表演与运镜 |
| **08 细化模型** | 保持星球完整，避免线网遮挡 | 我锁定相机与表演，改用两组局部星座。AIGC 辅助修改模型和材质脚本，我对照同帧画面审定星环避让和面罩反光。 | V07 星座与 V08 美术定稿 |
| **09 渲染剪辑** | 在手机上保留光影与节奏 | 前 109 帧用 EEVEE 保留插画色块，从第 110 帧起用 Cycles 呈现景深和折射。直播版剪短三秒巡航，再接星尘消散。 | 3 秒开场与 17 秒正片预览 |
| **10 制作原型** | 让动画能停下来等人 | 我定义比心锁定、选星反馈和回礼时机。Codex 辅助实现追踪和实时绘制，再用不同屏幕比例检查切换与复位。 | 摄像头与触控两种体验 |

## Blender 版本对照

<table>
<tr>
<td width="33%" align="center"><img src="https://raw.githubusercontent.com/Zhiyuan-Xiong/heartverse/main/images/process-v01.webp" alt="V01 成球预演" width="100%"><br>V01 成球预演</td>
<td width="33%" align="center"><img src="https://raw.githubusercontent.com/Zhiyuan-Xiong/heartverse/main/images/process-v03.webp" alt="V03 穿环推进" width="100%"><br>V03 穿环推进</td>
<td width="33%" align="center"><img src="https://raw.githubusercontent.com/Zhiyuan-Xiong/heartverse/main/images/process-v04.webp" alt="V04 挥手表演" width="100%"><br>V04 挥手表演</td>
</tr>
</table>

<table>
<tr>
<td width="33%" align="center"><img src="https://raw.githubusercontent.com/Zhiyuan-Xiong/heartverse/main/images/process-v06.webp" alt="V06 空间连线" width="100%"><br>V06 空间连线</td>
<td width="33%" align="center"><img src="https://raw.githubusercontent.com/Zhiyuan-Xiong/heartverse/main/images/process-v07.webp" alt="V07 两组星座" width="100%"><br>V07 两组星座</td>
<td width="33%" align="center"><img src="https://raw.githubusercontent.com/Zhiyuan-Xiong/heartverse/main/images/process-v08.webp" alt="V08 材质与灯光" width="100%"><br>V08 材质与灯光</td>
</tr>
</table>

## 三次改变成片的决定

| 看到的问题 | 我保留了什么 | 我做的调整 | 怎样复核 |
| --- | --- | --- | --- |
| 宇航员突然出现在近景 | 已成立的上半段运镜 | 从右侧靠近，先看向观众，再抬手。等手臂收回，镜头才跟上。 | 连播入画和转身，检查头盔是否在画边闪现。 |
| 连线像一张罩住星球的网 | 漂浮节点、镜头和角色表演 | 放大飞船和卫星，两侧各保留三点两线。 | 观察转到背面的线段能否自然消失，球顶能否留白。 |
| 长屏上头盔变长 | 9∶16 原片与全屏摄像头 | 颜色和透明蒙版一起等比缩放。开场对齐手势，正片对齐实时星球。 | 对照 9∶16 与 390 × 844 视口，查看头盔、星环和转场。 |

## 审美与验收

我先缩小看轮廓，确认右侧宇航员和左下方的飞船仍能分辨。再看近景，检查织物与面罩的反光。最后连播整段，检查机翼和星环相交的位置、挥手后的焦点，以及消散后能否接收下一份礼物。

[八帧分镜](https://xiongzhiyuan-portfolio.pages.dev/zh/work/heartverse/#storyboard) · [移动端实现](https://xiongzhiyuan-portfolio.pages.dev/zh/work/heartverse/#mobile)
