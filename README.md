# 中国近代文学图鉴 · 1840—1949

沿晚清、五四、三十年代和四十年代的时间轴浏览作家与社团。试着搜索“鲁迅”，对照代表作和文学流派，再进入测验查看解析。

[进入在线图鉴](https://zhuchaoyi86-netizen.github.io/modern-chinese-literature/) · [查看全部作家、地点与篇目](CATALOG.md)

图鉴包括 42 位作家、61 个作品条目、151 条作家地点解读、38 个大事记条目、12 个社团与流派专题，以及 4 种测验模式。19 个作品条目提供站内阅读，其余条目提供导读与外部版本入口。

## 浏览与互动

- 点击首页老照片查看大图。使用左右方向键切换，按 Escape 退出。
- 在文学地图中选择作家，点击地点或“下一站”，展开同城作家继续探索。链接可定位到具体站点，例如[萧红在上海](https://zhuchaoyi86-netizen.github.io/modern-chinese-literature/#atlas/萧红/上海)。
- 在代表作品中勾选“站内原文”即可筛出可直接阅读的篇目。长篇提供篇内目录。
- 页脚可以暂停背景动效和引文轮换，选择保存在本机。系统启用减少动态效果时自动停用动效。
- 页面主结构和交互逻辑在 `index.html`，配色、动效与响应式细节在 `archive/edition.css`。GitHub Pages 从 main 分支根目录发布。

## 本地浏览

直接打开 [index.html](index.html)，或在本目录运行 `python3 -m http.server 8000 --bind 127.0.0.1` 并访问 [本地页面](http://127.0.0.1:8000)。无需安装前端依赖。

## 维护与自检

- 基础作家和题库在页面内的 WRITERS 与 QUIZ 数组中。archive/extension.js 增补 21 位作家、26 个作品条目、4 份阅读文本和全站 42 位作家的 151 条地点解读。新增条目时核对年代和作品归属，题目答案从 0 开始编号。
- 检查时期筛选与关键词组合、无结果提示、测验计分及重新开始。手机端可按 Escape 收起菜单。
- 分期用于学习导航。引用具体史实或原文时请核对作品版本和研究文献。

## 肖像与阅读

请将 `archive/`、`portraits/` 和 `index.html` 保存在同一目录。生平、本站短评和肖像可离线浏览，外部原文、版本与研究链接需要联网。部分微信读书版本需要登录或付费。作家按主要创作阶段筛选，作品可跨时期，社团专题也包含延伸阅读。

- 作家档案内附肖像来源。巴金照片由 Hans-Joachim Koch 拍摄，依 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 使用，网页以灰度裁切展示，该图改编沿用相同许可。
- 孙犁档案使用本站原创《荷花淀》题图，生平参阅[中国作家网](https://www.chinawriter.com.cn/n1/2016/0627/c404946-28492518.html)。穆时英档案使用婚照。两者均不用于肖像辨认题。其他图片的使用条件见各自的 Wikimedia Commons 文件页。
- BOOKS 的键与 WRITERS、PERIODS、SCHOOLS 的 books 数组相连。添加篇目时同步填写原文来源或阅读器地址，避免同名误链。

## 专题、书架与测验

四个时期通过 PERIODS.extra 维护导读、事件与对读篇目。WRITERS 中的 study、prompt、other 分别对应创作解读、细读问题与对读作品。封面为本站设计，不代表实际出版版本。书架收藏保存在当前浏览器的本地存储中，离开当前设备或清除网站数据后不会同步恢复。

综合挑战每轮 8 题，专项每轮 5 题。肖像题与作品题从档案生成，排序题取自各时期的事件，同一道题只选年份不同的事件。答错后可以在结算页重练。

内容组织参考 [Hugo 中国近现代文学](https://kb.hugogu.cn/wiki/literature/chinese/modern) 与 [青空文库](https://www.aozora.gr.jp/) 的作家与作品索引。

## 画报、地图和站内原文

请保留同级的 archive/ 和 portraits/。archive/originals.js 与 archive/extension.js 合计收录 19 个书架条目的阅读文本，其中《红烛》仅收序诗。《呐喊》含自序及 14 篇，《彷徨》含 11 篇，《人境庐诗草》按 11 卷编排。单篇与合集存在重叠。正文源自[维基文库](https://zh.wikisource.org/)各篇贡献者，逐篇链接见阅读器。仅保留阅读所需正文并整理分段，另附 OpenCC 转写版本。录入整理内容按 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 标注，原作权利状态以各底本说明为准。部分异体字、校注及原书排版未逐字校订。每部作品可存一枚本机段落书签。

地图基于 [Natural Earth 1:50m Land](https://www.naturalearthdata.com/downloads/50m-physical-vectors/50m-land/)，仅示意代表性地点，不复原交通线路、历史疆域和战线。史料线索见各作家生平链接及各专题延伸阅读。关于武汉文协，参见[中国作家网史料](https://www.chinawriter.com.cn/news/2015/2015-09-03/252332.html)。

### 历史照片

图片取自 Wikimedia Commons，按原页面标注为公有领域。网页缩放、裁切并作仿旧色彩展示。

- [1 · 美国陆军通信兵团](https://commons.wikimedia.org/wiki/File:1930_Shanghai.jpg)
- [2 · 摄影者不详](https://commons.wikimedia.org/wiki/File:Chinese_protestors_march_against_the_Treaty_of_Versailles_%28May_4,_1919%29.jpg)
- [3 · 国立西南联合大学](https://commons.wikimedia.org/wiki/File:The_Gate,_National_Southwestern_Associated_University,_1938.jpg)
- [4 · 民国时期记者](https://commons.wikimedia.org/wiki/File:1930s_shanghai_city.jpg)

- [上海南京路街景 · 1930 年代](https://commons.wikimedia.org/wiki/File:Shanghai_Nanjing_Road_1930s.jpg)

## 分栏导航与大事记

首页直接展示作家选读、原作、城市专题、时代与文学、社团与流派和测验样题。大事记可按年份直接访问，例如在网址末尾添加 `#timeline/1912` 或 `#timeline/1949`。所有年份在同一页列出，分期按年份归档，跨时期的作品可由专题对读。大事记和社团解读为本站撰写，专题下另列延伸阅读。

撰写时参考了[晚清“新小说”辨义](https://www.chinawriter.com.cn/n1/2018/0328/c404038-29894580.html)、[《新青年》背后](https://www.chinawriter.com.cn/n1/2019/0504/c404063-31062744.html)、[关于文学上海的研究](https://www.chinawriter.com.cn/n1/2022/0712/c442005-32472362.html)及[延安文艺座谈会史料](https://www.chinawriter.com.cn/n1/2022/0519/c444656-32425220.html)。
