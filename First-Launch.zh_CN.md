# 首次启动

第一次启动 FOrcaSlicer 时，有几个一次性提示需要处理、几项设置需要选择，随后是一段设置混直径的简短流程。如果你还没安装，请先看 [下载与安装](Download-and-Install.zh_CN)。

---

## 1. 更新提示现在是 FOrcaSlicer 自己的

自 8.6 起，FOrcaSlicer 会在启动时检查 **FOrcaSlicer** 的新版本，也可通过**帮助 -> 检查更新**随时检查。对话框仍沿用继承来的标题"发现新版本的 Snapmaker Orca"，但它提供的是 FOrcaSlicer 的版本，正文就是该版本的说明。

![更新提示对话框](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/check_for_updates.png)

- **下载**会在浏览器中打开发布页面。FOrcaSlicer 自己绝不会下载或安装任何东西。
- **只检查稳定版更新**控制是否提供预发布版本（beta）。
- 启动提示上的**跳过此版本**只屏蔽那一个版本，不会关闭检查。

检查通过 GitHub 进行，在 GitHub 被屏蔽的网络上会回落到一台自托管服务器。

> 在 8.5.6 及更早版本中，这个提示提供的是 *Snapmaker Orca* 的更新，并不是 FOrcaSlicer 的版本；当时的建议是跳过它。现在不再适用。

---

## 2. 设置向导已被跳过

FOrcaSlicer 不运行 Snapmaker 的启动向导。该向导需要登录 Snapmaker 账号，而它下载的预设来自更新的 Snapmaker 发行版，本代码库无法读取。

FOrcaSlicer **内置 Snapmaker U1 配置包**（8.6.1 起为 02.02.55.03，由 2.3.1 时代的预设升级而来，并在首次启动时刷新）。向导能获取的东西，你都不需要。

自动系统预设同步默认也是关闭的，原因相同，请保持关闭，完整解释见 [技术护栏](Technical-Guardrails.zh_CN)。

---

## 3. 选择你的区域

打开**偏好设置**。

![从菜单打开偏好设置](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/menu_preferences.jpg)

选择你的语言和区域。

![语言与区域偏好设置](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/choose_region_zh_CN.jpg)

顺便：你还可以在这里选择**哪个鼠标键拖动以旋转、哪个平移、哪个不分配**。这是 FOrcaSlicer 新增的， Snapmaker Orca 里没有。

---

## 4. 若列表中没有打印机，请添加

如果打印机下拉列表中没有出现 **Snapmaker U1**，点击这里：

![添加打印机按钮](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/add_printer_zh_CN.jpg)

然后选择 Snapmaker U1。

![选择 Snapmaker U1 打印机](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/choose_U1_zh_CN.jpg)

---

## 5. 设置混直径

**请仔细按照以下步骤操作：**

1. 在侧栏的**挤出口**面板中，把**同步 / 独立**开关（8.6.3 之前名为**混直径模式**）切到**独立**并确认。把挤出口 1 - 挤出口 4 各自设为其物理直径（本例中为 0.2 / 0.4 / 0.6 / 0.8 mm）。打印机预设声明几个挤出口，面板就显示几行——U1 上是四行。
2. 打开**打印机设置（Printer setting）**窗口。
3. 在打印机预设（PTP）下拉框旁点击**保存当前机器（Save current Machine）**。
4. 输入一个能反映你挤出口排布的 PTP 名称（推荐），然后点击 **OK**。

![设置打印流程预设与挤出口直径](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/setup_PTP_zh_CN.jpg)

5. 在**打印设置 -> 多材料 -> 各特征的耗材**中分配角色：外墙、内壁、填充、实心填充。
6. 如果你使用支撑或换料塔，请在同一面板里为**支撑/筏层主体**、**支撑/筏层界面**和**擦塔外墙**（8.6.4 之前名为"擦拭塔"）各选一种耗材。自 8.6.4 起，这三个下拉列表顶部还各有一个**自定义**选项，可以精确勾选允许承担该任务的挤出口——见 [技术护栏](Technical-Guardrails.zh_CN)。在混直径下，它们不再默默回退到挤出口 1——在你选定耗材或挤出口之前切片会被拒绝，提示会指明需要选择的是哪一项。（在 8.4 之前保存的项目，出于同样原因，打开时可能尚未做出选择。）
7. 检查**耗材到挤出口映射**——**耗材池**标题栏上的**把耗材映射到挤出口**图标。新项目中它就是最直观的那种：1 号耗材接挤出口 1，依此类推，可以不去动它。一旦耗材数量多于挤出口，或接入了供料系统，它就开始起作用。-> [耗材到挤出口映射](Filament-to-Nozzle-Map.zh_CN)

**独立**模式下，每个挤出口都是独立的——设四个不同的直径，把每个特征分配给最合适的那个挤出口。自 8.6.3 起，独立模式在四个直径*完全相同*时同样可用，因此同尺寸的挤出口也可以携带不同的打印流程预设；这一选择保存在打印机配置中——重启和切换打印机后依然保留。

![由独立切回同步的完整流程——1：同步 / 独立开关；2：确认对话框，指明将同步到的直径和将切换到的内置配置；3：随后照常询问未保存的修改，你的自定义配置原样保留](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/desynced_to_synced_flow_zh_CN.jpg)

![独立模式下的特征分配](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/features_with_mixed_nozzle_zh_CN.jpg)

**同步**模式下，更改任一挤出口都会把四个同步为同一直径，并切换到匹配的内置预设。这是标准的单直径工作流程。把一个自定义混直径配置切回同步绝不会改写你的配置：切片器会切换到匹配的内置配置，并在你确认之前指明它的名称（8.6.3——更早版本可能用同步后的直径覆盖自定义配置）。

如果打印机预设本身已带有不同的直径，FOrcaSlicer 也会在加载时自动切换到独立模式。

> **命名说明：**本 wiki 用**稀疏填充（Sparse infill）**指代内部晶格，与切片术语一致。在 FOrcaSlicer 界面中，该特征只标为**填充（Infill）**。

### 逐挤出口的打印流程预设、线宽与速度

每个挤出口都带有各自的打印流程预设（PRP），并以各自的线宽和速度打印。在**质量**页（线宽、首层线宽，以及逐挤出口的**换料塔线宽**）和**速度**页的逐挤出口标签页（U1 上为挤出口 1 - 挤出口 4）中设置。一个特征被分配给哪个挤出口，就从那个挤出口的标签页取用线宽和速度。填入挤出口 2 - 挤出口 4 标签页的值即刻生效；无需先重新加载预设。修改某个挤出口的直径后，该挤出口会立即重新匹配一个相符的打印流程预设（8.6.4）；在打印机设置中输入直径后，该挤出口的最大、最小层高会自动填入（8.6.3）。

自 8.6 起，**首层线宽**也是逐挤出口的——它过去是一个应用于所有工作头的全局数值。逐挤出口的行与标签页跟随打印机声明的挤出口数量，没有上限：声明五个或八个工作头的预设就有五行或八行，每行有自己按该槽位直径过滤的预设下拉框。（5 头和 8 头配置仅在软件中验证过；只有 U1 经过硬件验证。）

![五挤出口配置上的逐挤出口打印流程预设](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/per_nozzle_preset.png)

逐挤出口的速度设置也许是多余的，因为**其它层速度**里本就为每种特征类型带有一个速度。这一点还需要更多测试与反馈。

![逐挤出口的打印流程预设、线宽与速度设置](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/per_nozzle_settings_zh_CN.jpg)

> **注意：**如果四个挤出口都是同一尺寸，以上这些都不会改变任何东西——输出与单直径切片完全一致。

层高和首层高度是例外——它们是单一的全局设置，显示在挤出口标签页下方，受你实际使用的最小挤出口最大、最小层高的限制。独立模式下，挤出口 1 行的上方有一条说明提醒你：只有 1 号挤出口的打印流程预设影响层高（8.6.4）。新对象会跟随当前的**打印设置 -> 多材料 -> 各特征的耗材**分配（外墙、内壁、填充、实心填充）。如果你想把整个对象改用单一耗材打印，有两种方式。

点击**查看所有对象的设置（View all object's settings）**（在**高级**切换旁边）；在**对象/零件设置**窗口中，打开**耗材**下拉框选择一种：

![在对象设置窗口中为对象指定单一耗材](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/all_object_settings_zh_CN.jpg)

或者打开**对象**列表，右键单击对象，从**统一此物体耗材（Unify Object Filaments）**菜单中选择一种耗材。

![更改对象的默认耗材](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/change_default_filament_zh_CN.jpg)

> **关于命名的说明：**这里耗材编号和挤出口编号并排出现。在使用默认映射的普通 U1 上，两者可以互换——1 号耗材就在挤出口 1 上，依此类推——这也是上面的下拉框写着"耗材"、而它们驱动的设置却属于挤出口的原因。自 8.6 起，两者是由[耗材到挤出口映射](Filament-to-Nozzle-Map.zh_CN)连接起来的两个独立概念：耗材是一种带颜色的材料，挤出口是某个工作头上一个给定直径的孔；配合[供料系统](Supply-Systems.zh_CN)，一个挤出口可以服务多种耗材。

### 关于打印流程预设的说明

FOrcaSlicer 现在允许每个挤出口选择自己的打印流程预设（PRP）。一个挤出口以什么线宽和速度打印，由它的直径连同你为它选择的耗材预设和打印流程预设共同决定。内置配置包现在为许多耗材提供 0.4 之外的 0.2 / 0.6 / 0.8 mm 变体（自 8.5.7-beta.2 起），但并未覆盖全部——你可以自由填入适合打印的任何数值，或自建预设。请记住，层高和首层高度受当前使用的最小挤出口封顶；如果某个层高值触发错误，请按上面的步骤把对象从最小挤出口上移开。

---

## 6. 切片与打印

准备就绪后，点击**切片盘面**或**切片全部**。在释放打印按钮之前，会提示你按下**校验挤出口尺寸（Verify nozzle sizes）**按钮——这是一道技术护栏，请确保所列的挤出口尺寸与你打印机上挤出口的实际排布**完全一致**（挤出口更换见 [打印前须知](Before-You-Print.zh_CN)）。**只有当所列排布与你的打印机完全一致时，才点击"校验挤出口尺寸"。**自 8.6.3 起，校验按钮下方新增**重启前不再确认**复选框，可将确认保留至本次运行结束；切换到其它打印机配置会清除它，因为一次校验只为*那一个*配置作保。

![切片并校验挤出口尺寸](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/slice_and_verify_zh_CN.jpg)

> **已知限制：** "校验挤出口尺寸"按钮同样把守着**导出 G-code 文件**按钮，但它**并不**把守**导出 G-code…**菜单项。该菜单路径可以绕过这道护栏——不过 Snapmaker U1 固件不允许混用挤出口尺寸，因此这样的文件你在打印机上本就无法打印。

![被校验把守的导出 G-code 文件按钮](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/export_gcode_gate_zh_CN.jpg)

校验通过后，**打印**按钮即被释放，点击**打印**进入下一屏。如果配置了供料系统，同一个下拉菜单中还会出现**发送到 multiACE**——见 [供料系统](Supply-Systems.zh_CN)。

![打印按钮已释放](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/print_button_zh_CN.jpg)

如果你切片时的挤出口排布与打印机的配置不符——例如 0.4 / 0.4 / 0.4 / 0.2 ——你会收到一个错误。

![挤出口排布不匹配错误](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/unmatched_nozzles.jpg)

切换到正确的排布后、挤出口匹配，则可以继续。

![挤出口排布匹配](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/matched_nozzles.jpg)

在下一屏你可以验证耗材分配，这是最后一道软件保障——发送打印前请确保每一项选择都正确。

![校验耗材分配并发送打印](https://github.com/jiyang1018/FOrcaSlicer/wiki/images/first_launch/send_to_print.jpg)

打印之前，请确保硬件相符：挤出口选择、热端更换和固件配置见 [打印前须知](Before-You-Print.zh_CN)。

---

## 7. 在主页隐藏在线模型

自 8.6.7 起，主页的**官方推荐**区域在刷新按钮右侧新增**隐藏在线模型**复选框。

- **勾选：**FOrcaSlicer 不再下载推荐模型列表及其缩略图，该区域改为显示一条简短提示，立即生效。
- **取消勾选：**立即重新加载模型。

该设置会在下次启动时保留，且只影响这一区域——**我的设备**、**近期文件**和登录不受影响。

隐藏在线模型可以省去下载并让主页更简洁，但不会明显改变内存占用或启动时间；主页本身仍会加载。

---

## 首次运行前拖放可能失效

在一台从未安装过 OrcaSlicer 的干净机器上，把 STL 拖到 FOrcaSlicer 窗口上可能没有反应。通过**文件 -> 导入**打开文件则正常工作。运行一次原版 OrcaSlicer 会注册外壳处理程序，可能会修复拖放。这是一个已知的安装程序问题——见 [已知限制](Known-Limitations.zh_CN)。
