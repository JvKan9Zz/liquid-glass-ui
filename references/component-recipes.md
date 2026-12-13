# 组件的材质与动效

按 [参考站布局说明](https://liquidglass.onemorethink.dev/docs/layout) 区分内容、操作和浮层。每行链接对应一个组件，源码包地址为 `https://liquidglass.onemorethink.dev/r/<slug>.json`。下文标出本地帮助函数，标为「组合」的组件需要宿主实现，「部分」只覆盖注明的子能力。不要假设存在同名导出。

## 先确定谁在动、谁被折射

1. 按背景、玻璃、前景绘制。轨道和滑块之间、按钮和菜单之间、页面和对话框之间的取样来源不同。透镜经过字形时只在镜内替换原像素，避免双字。
2. 用当前帧的轮廓求有符号距离，内部为负。两滴接近时以平滑最小值合并轮廓，用合并场计算法线和投影。小滴进入大滴时将平滑半径收至零，或使内侧余量大于该半径，避免鼓包。
3. 分开保存已提交的值、手势预览、视觉位置和速度。中断时继承位置与速度。只让一个指针控制手势，纵向滚动优先于横向拖动，取消时恢复旧值。减少动效时保留结果，省略行程、错峰和波纹。具体弹簧见[动效表](component-choreography.md)。

## 表面和操作

|组件与本地支持|光学与运动|交互和验收|
|---|---|---|
|[Card](https://liquidglass.onemorethink.dev/docs/card) · `mountCard`|逐采样点向中心取景，边缘位移迅速衰减，再磨砂和着色。投影表示离地高度，跨越边缘的背景弯曲体现厚度。禁止另画一圈内凹明暗带。|移动时更新取景坐标。让斜线穿过四角，检查中心文字清晰、边缘弯曲、无重复条纹。|
|[Button](https://liquidglass.onemorethink.dev/docs/button) · 组合|有纹理时折射背景，纯色区域用着色玻璃。悬停微胀，按住时光线增强，指针移出时有限拉伸。|命中区固定，松开按当前速度回弹。取消手势不触发点击，键盘焦点独立可见。|
|[Action Button](https://liquidglass.onemorethink.dev/docs/action-button) · 部分 `createWebGL2CohesionCanvas`|箭头水滴与主体融合，等待时原位出现进度，完成后绘制勾线并带动标签短暂膨胀。|等待真实异步结果，阻止重复提交。失败恢复可重试状态，检查合并终点平滑。|
|[Button Group](https://liquidglass.onemorethink.dev/docs/button-group) · 组合|相邻动作共用一个轮廓、背景和阴影。悬停整组膨胀，局部反馈跟随当前按钮。|分隔线只区分动作。保留独立按钮名称和焦点，跨分隔线移动不重建玻璃。|
|[Badge](https://liquidglass.onemorethink.dev/docs/badge) · 组合|在柔化的局部背景上叠加着色胶囊，文字带在透镜下循环，经过两端时弯曲。|按实测文字重复宽度取模，悬停父元素时平滑加速。只读出一次标签，减少动效时静止居中。|

## 操作控件和导航

|组件与本地支持|光学与运动|交互和验收|
|---|---|---|
|[Tabs](https://liquidglass.onemorethink.dev/docs/tabs) · `mountGlassTabs` 横向|静止胶囊置于文字下，滑行透镜采样文字和轨道。先动前端，尾端追随，横向拉长时纵向按伸长率平方根的倒数压缩。|按住预览最近项，松开提交，取消还原。方向键移动焦点，绑定真实面板。纵向实现交换轴，测试不等宽标签快速折返。|
|[Slider](https://liquidglass.onemorethink.dev/docs/slider) · `mountLiquidSlider`|细轨填充止于滑块中心，移动时透明透镜折射分界线。速度驱动拉伸，形变比位置更早收敛。|语义值使用业务单位。数字滚动时按位独立转鼓，仅播报最终值。检查端点和取消。|
|[Switch](https://liquidglass.onemorethink.dev/docs/switch) · `mountWebGL2Control`|按住或滑行时放大为透明透镜，折射轨道上下边，接近终点再收成实心。|点击切换，轻甩取近期速度方向，慢拖取中点。取消保持原值，快拖后长按应使速度过期。|
|[Checkbox](https://liquidglass.onemorethink.dev/docs/checkbox) · `mountWebGL2Control`|透明帽略超出底框，填色、勾线和帽体伸缩同步。勾线端点避开折射最强的边缘。|空格切换，快速反向从当前进度续画，勾线长度限幅，画布边界前阴影归零。|
|[Slide to Confirm](https://liquidglass.onemorethink.dev/docs/slide-to-confirm) · `mountSlideToConfirm`|轨道如弹性膜，填充包住滑块右端再留边，提示字从右缘外 4px 起显示。等待时解除遮罩。|从滑块起拖，短拖回弹，达标松手或明确轻甩后进入等待。取消不提交，失败重试。键盘使用等效确认并保留业务安全检查。|
|[Date Reel](https://liquidglass.onemorethink.dev/docs/date-reel) · 部分 `mountDateReel` 单列|每列仅一个鼓面。正弦决定行高位置，余弦和透视决定压缩与渐隐，多列共用固定中心带。|速度和摩擦决定落点，吸附合法行。宿主绑定日期范围、闰日、分钟步进和本地化。|
|[Carousel](https://liquidglass.onemorethink.dev/docs/carousel) · 组合|连续滚动距离控制相邻页的缩小与淡化，中央清晰，玻璃留在导航上。当前点伸为进度条。明确区分「完整单页」与「主动露出邻图」两种版式，禁止无意裁出几像素的邻页细边。|拖动、滚轮、方向键共用页索引，惯性结束后吸附一次。纵向交换轴，聚焦、手动输入和减少动效时暂停自动轮播。|

## 浮层、输入和页面过渡

|组件与本地支持|光学与运动|交互和验收|
|---|---|---|
|[Select](https://liquidglass.onemorethink.dev/docs/select) · 组合|列表从整个触发器长出，液颈拉细断开后内容错峰出现。空间足够再移走旧标签。|保留列表框选择、键入查找、当前项和选中项。Esc 放弃预览，重新打开定位选中项。|
|[Dropdown Menu](https://liquidglass.onemorethink.dev/docs/dropdown-menu) · 组合|锚点和列表初期连成一体，断开后两端各自回弹，关闭时反向收回。|命令菜单使用方向键导航和子菜单焦点。先定位可用方向再计算颈部，避免翻转时跳位。|
|[Menu](https://liquidglass.onemorethink.dev/docs/menu) · 部分 `mountGlassMenu`|触发器本身延展为目标轮廓，前沿快、后沿慢。首项出现和标签退场相互交叠，收回时反向交接。|本地函数提供缩放和位移。完整变形需按弹出方向重算起点，中途反向继承速度，Esc 归还焦点。|
|[Popover](https://liquidglass.onemorethink.dev/docs/popover) · 组合|围绕中心或锚边展开，主轴、横轴、圆角和磨砂分别调速，内容跟随玻璃。关闭时原标签随玻璃退让同步恢复，避免留下空胶囊。|允许内部交互，尺寸变化时重算锚点。检查触发器不会透过展开层且焦点可返回。|
|[Search](https://liquidglass.onemorethink.dev/docs/search) · 组合|空闲时按可用宽度分出搜索来源小滴，输入后融合，原玻璃向下扩张成结果面板。|建议补全与实际输入分开，处理输入法合成、过期结果、空列表、Esc 和键盘选择。|
|[Input](https://liquidglass.onemorethink.dev/docs/input) · 组合|原生文字和光标在磨砂层上。有可清除的值时末端分出清除滴，清空后回收。校验失败可短促横摆。|保留焦点、选区和输入法，前后缀独立于值。错误与字段关联，动效不得重置光标。|
|[Dialog](https://liquidglass.onemorethink.dev/docs/dialog) · 组合|页面静止并压暗，遮罩只合成一次。弹窗用可读磨砂，从自身中心弹起后轻微回落。|背景不可操作，焦点圈定和归还，警告框需明确应答。关闭时整块玻璃、文字与按钮同步退场，遮罩跟随，避免内容消失后空底板停留。检查中途取消、窄屏换行与退出键。|
|[Accordion](https://liquidglass.onemorethink.dev/docs/accordion) · 组合|测量内容后联动宽高与圆角，邻项同步让位。先撤标签，容器够大再显正文。|保持标题按钮身份、展开状态与面板关联。字体或内容变化重测，快速折返不丢焦点。|
|[Toast](https://liquidglass.onemorethink.dev/docs/toast) · 组合|最新通知上浮并变清晰，旧项缩小后移。展开按实测高度排布。展示场景可选 Gather 让背景短暂向落点聚拢再释放一圈波纹。|只播报一次，不抢焦点。悬停和聚焦暂停倒计时，堆叠时分别计时，工作台省略波纹。|
|[Sweep](https://liquidglass.onemorethink.dev/docs/sweep) · 组合|主题切换默认直接完成；仅在明确需要展示动效时启用 Sweep：对齐旧景和新景，颜色波前带局部折射和模糊，经过后露出新景，最终移除扭曲。|业务只提交一次。输入打断、减少动效或渲染失效时立即显示最终页面并释放快照、恢复交互。|

## 源码定位

[Card 源码包](https://liquidglass.onemorethink.dev/r/card.json) 中的 DOM 画笔、共享引擎、绑定层和组件默认值分工独立。[Menu](https://liquidglass.onemorethink.dev/r/menu.json) 额外包含弹出层几何。[Slider](https://liquidglass.onemorethink.dev/r/slider.json) 使用控件绘制器。移植时沿这些职责定位差异。参考站的 React 组件可能另需 UI SDK。分发上游代码前逐文件核对许可，尤其是数字滚轮和波浪模块。
