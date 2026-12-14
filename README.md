# Light and Stone · Cologne Cathedral

[![Original work under CC BY-NC-SA 4.0](docs/license.svg)](#license) · **A minute inside the Kölner Dom** · Blender 4.5 LTS · [中文](#中文)

https://github.com/user-attachments/assets/7f746e16-84d7-44a3-9f4b-23d2ea1275c6

[**Download the Blender model** · 1.43 GB][model]　/　[**Download the 4K60 film** · 283 MB][film]　/　[Checksums][sha]

The film opens above Cologne. A few seconds later, the camera slips between the flying buttresses. By the time it reaches the nave, you can see the grain running through a carved oak leaf. All three views come from one Blender model, built at a scale of one metre per unit.

The player shows the full minute at 540p with stereo sound. The 4K download uses HEVC. For the editable scene, download `Cologne-Cathedral.blend` directly from [Releases][release]. GitHub’s **Code → Download ZIP** contains the gallery, survey files and documentation.

![Cologne Cathedral seen from the southeast, with the station roof to the right](gallery/city.jpg)

*From the southeast, seven chapels wrap around the choir. The long grey roof to the right belongs to Cologne Central Station.*

## From the skyline to the stone

Look through the spires in the first image. The gaps pick up the colour of the sky. Up close, the pattern resolves into rings of carved stone with leaves curling away from the edges.

| First light over the twin spires | Openwork on the south spire |
| --- | --- |
| ![Low morning sun between the two towers](gallery/first-light.jpg) | ![Open stone tracery and projecting foliage on the south spire](gallery/tracery.jpg) |

The following studies use a single pale material to show how the building fits together. Follow the line of the nave from the two western towers to the smaller tower at the crossing. Beyond it, the rows of buttresses turn into a fan around the east end.

| Southwest · the west front and nave | Southeast · the choir and its chapels |
| --- | --- |
| ![Orthographic view from the southwest](gallery/southwest.jpg) | ![Orthographic view from the southeast](gallery/southeast.jpg) |
| **Two tiers of flying buttresses** | **The crossing tower and roof ridges** |
| ![Two ranks of arches reaching across the aisle roofs](gallery/buttresses.jpg) | ![Four roof ridges meeting beneath the crossing tower](gallery/crossing.jpg) |

## Inside the cathedral

![A view down the central aisle between oak pews, beneath the suspended organ](gallery/nave.jpg)

*Stand in the centre aisle and look east. The organ hangs to the left, above the arches. To return to this part of the model, select camera B31 in scene 02.*

| Looking straight up at the vault | Looking east into the choir |
| --- | --- |
| ![Stone ribs converge at the vault bosses](gallery/vault.jpg) | ![Choir figures beneath a ring of tall windows](gallery/choir.jpg) |
| **Bavarian stained glass** | **Shrine of the Three Kings** |
| ![Painted glass divided by stone mullions](gallery/glass.jpg) | ![Gold shrine behind the glass of its display case](gallery/shrine.jpg) |
| **Carved oak on the end of a pew** | **Bronze fittings on the Portal of Mary** |
| ![Leaves and pointed arches carved into a pew end](gallery/oak.jpg) | ![A lion head holding a ring beside a winged handle](gallery/bronze.jpg) |

The stained glass combines photographs with modelled window divisions and leadwork. Each photograph was fitted to individual panes and adjusted for transmitted light. The gallery brings together Blender test renders from the modelling process and new architectural studies rendered from the published file.

## Explore the model

Open the file in **Blender 4.5 LTS**. All **185 images** are packed. The model opens without external libraries or automatic script execution. Start in Solid shading while you find a view.

- **01 · Licht und Stein** follows the film through twelve camera cuts over 3,600 frames at 60 fps. Use **Numpad 0** for the camera view. The finished film also includes atmospheric effects, denoising and colour grading.
- **02 · Bauaufnahme** shares the same geometry and materials. Select a camera under **Scene Properties → Camera**, then set the frame for the lighting. The camera stays selected as you move through the timeline.

| To see | Camera | Frame |
| --- | --- | ---: |
| Cathedral and city in daylight | B32 | 481 |
| Flying buttresses above the aisle | B56 | 796 |
| Bronze lion and winged handle | M07 | 1051 |
| Nave from eye level | B31 | 1351 |
| Iron trusses above the vaults | B13 | 1351 |
| Inside the openwork spire | F08 | 3106 |
| West front at dusk | B58 | 3421 |

For a different reading of the same building, try **C01** for the floor plan and **C05** for a longitudinal section in Solid shading. Collection **90** holds the survey comparison points. Collection **91** shows selected construction work from 2022. Both are hidden by default.

## From survey to model

The first plan placed the centre of the crossing at X = 79.25 m. Aligning the axes with airborne laser returns moved it one metre east to X = 80.25 m. The last pier on the straight side of the choir moved 1.30 m. Those changes carried through to the chapels and their buttresses.

| South elevation | Transverse section | Plan and control points |
| --- | --- | --- |
| ![Airborne laser returns projected onto the south elevation](survey/south.png) | ![Cross section through nave and aisle roofs](survey/section.png) | ![Adjusted axes over the point cloud](survey/plan.png) |

[Local point cloud · 121,159 points](survey/cathedral.ply) · [Axis adjustments · CSV](survey/axes.csv) · [Published dimensions](https://www.koelner-dom.de/erleben/der-dom-in-zahlen)

The local axes run east (+X), north (+Y) and up (+Z), with the cathedral floor at Z = 0. The same survey informed the fit and the subsequent checks. The drawings show how the model was built. They do not establish independent survey accuracy. Hidden structures, weathering and some sculptures are interpretations.

## Credits

The model uses Geobasis NRW survey data, Poly Haven skies and surfaces, Cleveland Museum of Art open-access objects and photographs from Wikimedia Commons. The organ performance follows *Es ist ein Ros entsprungen* in the [1906 English Hymnal, No. 19](https://hymnary.org/hymn/EH1906/19), with harmony chiefly by Michael Praetorius.

See [**Credits and source licences**][credits] for names, original works, links and changes. Retain the relevant credits when sharing. Adapted CC BY-SA image layers keep their respective licences.

## License

© 2026 Xiaoyao-Ren · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

You may share and adapt the original work for noncommercial purposes. When sharing, credit **Xiaoyao-Ren**, link to [this project](https://github.com/Xiaoyao-Ren/cologne-cathedral) and the licence, and indicate any changes. Share adaptations under the same terms or a compatible licence permitted by the [full licence](LICENSE). Commercial use of the covered work requires separate permission unless otherwise allowed by law.

This grant covers only the original contributions Xiaoyao-Ren can license independently, including those in the Blender file, images, film and documentation. [Third-party materials and their adapted layers][credits] retain their applicable terms. Public-domain material remains in the public domain.

---

## 中文

### 光与石 · 科隆大教堂

[**回到页首播放一分钟影片**](#light-and-stone--cologne-cathedral)　/　[**下载 Blender 模型** · 1.43 GB][model]　/　[**下载 4K60 影片** · 283 MB][film]　/　[校验值][sha]

影片从科隆上空开始。几秒后，镜头穿入飞扶壁之间。走进中殿，连橡木雕叶片上延伸的木纹都看得清。这三个尺度的画面来自同一个 Blender 模型，场景中一个单位对应一米。

页首可直接播放完整的一分钟立体声预览，分辨率为 540p。4K 版采用 HEVC 编码。要编辑模型，请从 [Releases 发布页][release] 单独下载 `Cologne-Cathedral.blend`。GitHub 的 **Code → Download ZIP** 只包含图集、测绘资料及文档。

[从东南方向俯瞰大教堂](gallery/city.jpg)，七座小堂环绕唱诗席。右侧灰色的长屋顶属于科隆中央车站。

### 从天际线到石雕

[晨光中的双塔](gallery/first-light.jpg)透出天空的颜色。[靠近南塔塔尖](gallery/tracery.jpg)，才看得清一圈圈镂空石饰，以及从边缘向外翻卷的石叶。

白模图用同一种浅色材质呈现建筑各部分的关系。从[西南方向](gallery/southwest.jpg)看，沿中殿屋脊从西侧双塔向东，可以找到横厅与中殿交会处的[交叉塔](gallery/crossing.jpg)。换到[东南方向](gallery/southeast.jpg)，能看到两侧成排的[双层飞扶壁](gallery/buttresses.jpg)如何在东端绕成扇形。

### 走进教堂

[站在中殿中央通道向东看](gallery/nave.jpg)，管风琴悬在左侧的拱券上方。在场景 02 中选用 B31 相机，就能回到这里。

| 仰望穹顶 | 向东看唱诗席 |
| --- | --- |
| [交汇于拱顶的石肋](gallery/vault.jpg) | [高窗下的唱诗席柱像](gallery/choir.jpg) |
| [巴伐利亚彩窗与石窗棂](gallery/glass.jpg) | [玻璃展柜中的三王圣龛](gallery/shrine.jpg) |
| [橡木排椅端板上的叶饰和尖拱](gallery/oak.jpg) | [圣母门上的衔环铜狮与翼形执手](gallery/bronze.jpg) |

彩窗把摄影图像与三维窗格、铅条结合起来。照片按每道窗格分别定位，再根据透光效果调整。图集收录了建模过程中的 Blender 试渲图，以及从本次发布的模型直接补渲的建筑白模图。

### 浏览模型

用 **Blender 4.5 LTS** 打开文件。**185 张图像**均已内嵌，无需外部链接库，也无需开启脚本自动执行。建议先用实体显示模式寻找视角。

- **01 · Licht und Stein（正片）** 按每秒 60 帧编排了 3,600 帧，时间轴上有十二个镜头。按**小键盘 0** 进入相机视角。成片还经过空气透视、降噪和调色处理。
- **02 · Bauaufnahme（自由机位）** 与正片共用几何体和材质。在**场景属性 → 摄影机**中选择相机，再跳转到对应帧切换光照。移动时间轴时，相机保持不变。

| 观察位置 | 相机 | 光照帧 |
| --- | --- | ---: |
| 日间教堂与城区全景 | B32 | 481 |
| 侧廊上方的飞扶壁 | B56 | 796 |
| 衔环铜狮和翼形执手 | M07 | 1051 |
| 平视中殿 | B31 | 1351 |
| 穹顶上方的铁屋架 | B13 | 1351 |
| 镂空塔盔内部 | F08 | 3106 |
| 暮色中的西立面 | B58 | 3421 |

在实体显示模式下，还可以选 **C01** 查看首层平面，选 **C05** 查看中殿纵剖。集合 **90** 保存航测对照点，集合 **91** 重建了 2022 年的部分施工区域。两者默认隐藏。

### 从测绘到建模

初版平面图把交叉中心定在 X = 79.25 米。用机载激光点云校正轴网后，交叉中心向东移动一米，落在 X = 80.25 米。唱诗席直段的末柱向东移动了 1.30 米。小堂与扶壁的位置也随之调整。

[南立面投影](survey/south.png) · [中殿与侧廊横剖](survey/section.png) · [俯视轴网与控制点](survey/plan.png)  
[局部点云 · 121,159 点](survey/cathedral.ply) · [轴线调整表 · CSV](survey/axes.csv) · [教堂公布的尺寸](https://www.koelner-dom.de/erleben/der-dom-in-zahlen)

局部坐标以东为 X 正向、北为 Y 正向、上为 Z 正向，教堂地坪为 Z = 0。建模拟合与复核共用同一批航测数据。图纸用于解释建模过程，无法据此认定独立测量精度。隐蔽结构、石材风化和部分雕塑含有推定成分。

### 素材与署名

模型使用了 Geobasis NRW 的测绘数据、Poly Haven 的天空与表面材质、克利夫兰艺术博物馆的开放馆藏，以及维基共享资源的摄影作品。管风琴演奏依据 [1906 年《The English Hymnal》第 19 首](https://hymnary.org/hymn/EH1906/19)中的德国曲调《Es ist ein Ros entsprungen》，和声主要出自 Michael Praetorius。

作者、作品、来源、许可及改动说明详见[**素材与署名**][credits]。分享时请保留相应署名。按 CC BY-SA 许可改编的图像层分别沿用各自的许可。

### 许可协议

© 2026 Xiaoyao-Ren · [CC BY-NC-SA 4.0 署名—非商业性使用—相同方式共享](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)

你可以出于非商业目的分享和改编原创内容。分享时请署名 **Xiaoyao-Ren**，附上[项目来源](https://github.com/Xiaoyao-Ren/cologne-cathedral)和许可链接，并注明改动。公开分享改编作品时，请沿用相同许可，或采用[许可全文](LICENSE)允许的兼容许可。除法律另有允许外，商用本授权涵盖的内容需另行取得许可。

本授权仅涵盖 Xiaoyao-Ren 有权独立授权的原创部分，包括 Blender 文件、图片、影片和文档中的相应内容。[第三方素材及其改编层][credits]继续适用各自的条款。公有领域素材仍属公有领域。

[model]: https://github.com/Xiaoyao-Ren/cologne-cathedral/releases/download/v1.0.0/Cologne-Cathedral.blend
[film]: https://github.com/Xiaoyao-Ren/cologne-cathedral/releases/download/v1.0.0/Light-and-Stone-4K60.mp4
[sha]: https://github.com/Xiaoyao-Ren/cologne-cathedral/releases/download/v1.0.0/SHA256SUMS.txt
[release]: https://github.com/Xiaoyao-Ren/cologne-cathedral/releases/tag/v1.0.0
[credits]: 素材与署名.md
