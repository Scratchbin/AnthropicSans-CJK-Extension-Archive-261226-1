> [!CAUTION]
> 
> This fork repository is to archive *Anthropic Sans CJK Extension* (https://github.com/Euphrosina/AnthropicSans-CJK-Extension), a typeface controversial with its usage of open source licensing on glyphs appropriating commercial typefaces.
>
> 此派生仓库旨在归档 Anthropic Sans CJK Extension (https://github.com/Euphrosina/AnthropicSans-CJK-Extension); 该字体存在争议于试图使用开源许可协议但其字形盗用自商业字体。
>
> Original readme text below. / 以下是原介绍文本。
>
> # AnthropicSans-CJK-Extension

> 一句话说完：给 Anthropic Sans 悄悄补上中文和繁体中文，后来日文假名与韩文音节也拎着小包袱住进来了；西文的骨架原样留住，字一排一排乖乖坐好。

[![version 1.3.0](https://img.shields.io/badge/version-1.3.0-2f6f4f?style=flat-square)](./README.md#技术规格) [![63,860 glyphs](https://img.shields.io/badge/glyphs-63%2C860-3b6ea5?style=flat-square)](./README.md#它认识多少字) [![UPM 2000](https://img.shields.io/badge/UPM-2000-6a5acd?style=flat-square)](./README.md#技术规格) [![13,097 TC pairs](https://img.shields.io/badge/TC%20pairs-13%2C097-d98b2b?style=flat-square)](./README.md#遇到繁体它轻轻翻一页) [![9 families](https://img.shields.io/badge/families-9-8f7a66?style=flat-square)](./README.md#九枚字体的分工) [![matching Latin](https://img.shields.io/badge/matching-Latin-Fangsong%20%2B%20Kai-3b6ea5?style=flat-square)](./FULLSTYLE.md) [![GitHub stars](https://img.shields.io/github/stars/Euphrosina/AnthropicSans-CJK-Extension?style=flat-square)](https://github.com/Euphrosina/AnthropicSans-CJK-Extension/stargazers) [![license OFL 1.1 + upstream](https://img.shields.io/badge/license-OFL%201.1%20%2B%20upstream-orange?style=flat-square)](./README.md#许可与授权)

它原本只认识拉丁字母，遇见汉字就只好装作没看见。这个仓库做的事很朴素：把 OPPO Sans 4.0 的简体中文字形、OPPO Sans 4.0 TC 的繁体字形，按比例搬到 Anthropic Sans 的坐标里，让同一段文字里 `Anthropic` 和「中文」站在一起时不高不矮、不胖不瘦。

后来又添了一趟远门。假名、Hangul 音节、日韩两地写惯的汉字笔形，从 Noto Sans CJK 的 JP 与 KR 变体里逐个重绘过来，仍旧按 2000 格的小屋摆好。西文一个点没动，原先那两套汉字也原样留着。

它不吵不闹，也不替你做决定：默认写简体，你说要看繁体、日文、韩文，它才轻轻翻一页。

再后来，又请来两位会写字的客人：一枚仿宋，一枚楷体。西文仍是那副老骨架，只把汉字的笔意换了一遍，一个瘦削清雅，一个带手写温度。详情在 [`STYLE-BRANCHES.md`](./STYLE-BRANCHES.md)。

最后补上了那半扇门：两枚「全风格版」把西文也换成中文源自带的那副拉丁，中西文终于同一支笔。名字里的 Full 是说笔意齐了，不是字变多了，写在 [`FULLSTYLE.md`](./FULLSTYLE.md)。

## 这里住着谁

按 GitHub 官方文档的说法，一篇 README 该先讲清楚「项目做什么、为什么有用、怎么开始、去哪求助、谁在维护」。那就照着这个顺序，慢慢说。

**它做什么。** 把一个只含西文的 TrueType 字体，扩成覆盖西文、简体中文、繁体中文、日文假名、韩文音节与字母的静态字体。拉丁字母、数字、标点仍然是原来的 Anthropic Sans，一个点都没有重画；新增的是汉字、中文标点、注音、全角字符、兼容汉字，以及后来搬来的假名、Jamo 与 Hangul。

**为什么有用。** 排版时最怕两件事：一是中文掉进豆腐块，二是中西文混排时汉字忽然比字母大一圈。这份字体把几套骨架统一到同一个 `unitsPerEm` 上，汉字按全角宽度排齐，混排时不必再手动调字号。

**给谁用。** 写文档、做界面稿、排双语或多语标题、或者只是想让代码编辑器里那句中文注释好看一点的人。它是一份字体文件，不是 npm 包，也不需要构建。

## 先看一眼长相

![同一段文字上下两行分别用简体字形与繁体字形排出的对照样张，含「天地玄黃 宇宙洪荒」「龍體國門 數據科學 繁體測試」等句子，以及一行中西文混排示例](./AnthropicSans-CJK-preview.png)

上面这张图是本仓库自带的简繁对照样张，用相对路径引用。GitHub 会按当前分支自动转换相对图片路径，所以 fork 出去、切到别的分支、或者 `git clone` 到本地，图都还在。图片下方的这句说明也不是客套：万一图没加载出来，你至少知道它本该告诉你什么。

想看更细的差别，可以盯住「骨、直、令、次、海、曾、為、這、說、測、詞」这几个字，繁体行里的笔形和简体行并不一样。

![纸样风浅底深字样张：暖白纸面，五个区块自上而下为头部元数据、字符集总览、10 至 72 字号阶梯、36 字行宽段落、两字细节特写，含拉丁大小写、中文常用字、平假名片假名与 Hangul 音节](./specimen-light.png)

![纸样风深底浅字反白检验版：近黑暖调纸面，同一套五区块，底部反白块用 10 与 12 两档小字检验小字号与反白表现](./specimen-dark.png)

这两张是 1.1.0 新铺的纸。按样张规范做成 2 倍图，成品 1800 像素宽、逻辑高 2530，四周留 9% 的边；五区块顺序固定、共用一条左边界，靠留白分组，一根分隔线都没画。字符集总览只列字体真有的字，三款候选字全命中，缺字跳过 0 个。细节特写放到 220 逻辑像素高，是按真实墨迹像素标出字腔、收笔角度与笔画端点，不是拿系统字体凑的替代稿。

JP 与 KR 两个分支各有同版式的一对，放在 [`specimens/`](./specimens/) 里。规矩与逐项自检写在 [`SPECIMEN-README.md`](./SPECIMEN-README.md)，渲染器在 [`scripts/render_specimen.py`](./scripts/render_specimen.py)。

风格分支另铺了三张纸：一张把黑体、仿宋、楷体三行摆在一起比笔形，另两张各给一枚分支单独亮相。

![三种中文脾气对照：同一段「天地玄黃 宇宙洪荒 日月盈昃」分别用原本黑体、仿宋、楷体排出，下方并有「永文骨」三字放大对照](./AnthropicSans-CJK-styles-compare.png)

![仿宋分支样张：细笔仿宋排出的五行中文与中西文混排，下方放大「永 文 骨 直」四字](./AnthropicSans-CJK-Fangsong-preview.png)

![楷体分支样张：糯楷手写楷体排出的五行中文与中西文混排，下方放大「永 文 骨 直」四字](./AnthropicSans-CJK-Kai-preview.png)

全风格版另铺了三张纸：一张把「原本分支」与「全风格版」四行摆在一起，专门比西文的端头，另两张各给一枚单独亮相。

![同一支笔写中西文：仿宋与楷体的原本分支、全风格版四行对照，每行有「中文排版 Anthropic 2026」与放大的 A l O 0 1，下方四组 A l 端头特写](./AnthropicSans-CJK-FullStyle-compare.png)

![仿宋全风格版样张：朱雀仿宋同源的拉丁与中文排出五行文字，下方放大「永 文 骨 直」](./AnthropicSans-CJK-Fangsong-Full-preview.png)

![楷体全风格版样张：糯楷同源的拉丁与中文排出五行文字，下方放大「永 文 骨 直」](./AnthropicSans-CJK-Kai-Full-preview.png)

## 把它抱回家

不需要装任何东西，只要把文件拿到手。

```bash
git clone https://github.com/Euphrosina/AnthropicSans-CJK-Extension.git
cd AnthropicSans-CJK-Extension
ls -lh *.ttf
```

预期会看到五个 `.ttf`，加起来约 93 MB：

```text
AnthropicSans-Regular-CJK.ttf        15M
AnthropicSans-Regular-CJK-TC.ttf     15M
AnthropicSans-Regular-CJK-Pan.ttf    21M
AnthropicSans-Regular-CJK-JP.ttf     21M
AnthropicSans-Regular-CJK-KR.ttf     21M
```

然后按系统安装：

- **macOS**：双击 `.ttf`，在「字体册」里点「安装字体」；或者把文件放进 `~/Library/Fonts/`。
- **Windows**：右键 `.ttf`，选「为所有用户安装」；或者拖进 `C:\Windows\Fonts`。
- **Linux**：放进 `~/.local/share/fonts/`，再跑一次 `fc-cache -fv`。

装完如果软件还显示旧字形，把那个软件关掉重开一次就好，字体缓存偶尔需要被轻轻拍一下。

> [!NOTE]
> 五个文件都是普通 TrueType，单文件最大约 21 MB，远低于 GitHub 单个文件 100 MB 的限制，因此没有用 Git LFS。仓库里的 `.gitattributes` 只是把 `.ttf`、`.png`、`.zip` 标成二进制，免得 Git 好心地把它们当文本去比对。

## 第一次使用

最小的一步，先在网页里试：

```html
<p style="font-family: 'Anthropic Sans CJK', sans-serif; font-size: 20px;">
  Anthropic 中文排版 2026，简体与繁體都在。
</p>
```

预期结果：一行里 `Anthropic` 保持原来的字形，汉字以整齐的全角宽度跟上，没有豆腐块，也没有哪个字忽然冒出头。

在 CSS 里正式声明时，建议把两款都写上，让 TC 版做兜底：

```css
@font-face {
  font-family: "Anthropic Sans CJK";
  src: url("./AnthropicSans-Regular-CJK.ttf") format("truetype");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Anthropic Sans CJK TC";
  src: url("./AnthropicSans-Regular-CJK-TC.ttf") format("truetype");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
```

想一份走天下，把主字体的 `src` 换成 `./AnthropicSans-Regular-CJK-Pan.ttf`、家族名换成 `Anthropic Sans CJK Pan` 就好。日文、韩文会跟着系统语言自己翻页，不用另写规则。

`font-weight` 只写 400。这份字体是静态字重，没有 100 到 700 的连续变化，写 `bold` 时浏览器会自己合成粗体，那是浏览器的主意，不是字体里真有另一套字形。

## 遇到繁体它轻轻翻一页

同一份主字体里，其实住着两套汉字：一套简体，一套繁体。共 13,097 个码位有简繁差异，两套字形都实打实地放在文件里，不是靠软件临时变形。

**它怎么知道该翻哪一页。** 字体里写了 OpenType 特性，说人话就是几个开关：

| 开关 | 谁会去按它 | 效果 |
| :--- | :--- | :--- |
| `locl` | shaping 引擎按系统语言自动按 | `zh-TW`、`zh-HK`、`zh-MO` 改用繁体字形 |
| `ss01` | 你手动按 | 不论什么语言，强制切到繁体字形 |

已用 HarfBuzz 实测过：默认输出简体字形；标成 `zh-tw` 或 `zh-hk` 后，整句都换成繁体；手动开启 `ss01` 结果一致。

**在常见软件里怎么用。**

- 大多数浏览器、macOS 和排版软件：把网页或段落的语言设成繁体中文，它自己就懂，不用你操心。
- 支持「字体特性 / Font Features」的编辑器（如 Figma、InDesign、部分 CSS 环境）：填 `ss01` 即可。
- CSS 里也可以写死：`font-feature-settings: "ss01" 1;`
- 完全不认特性、也不看语言的软件：请直接装 `AnthropicSans-Regular-CJK-TC.ttf`，那一版把繁体字形设成了默认，老老实实，一开门就是繁体。

**顺带解释一个小名词。** `GSUB` 是字体里负责「把 A 换成 B」的那张表；`cmap` 是「字符到字形」的门牌号。主字体的门牌号默认指向简体字形，`ss01` 与 `locl` 只在渲染时临时改道，文件本身没有被动过。TC 版则是把门牌号直接改到了繁体字形上，所以两套方法互不打架。

### 后来又多了两页

Pan 合并版在同一份文件里多挂了 `JAN ` 与 `KOR ` 两条语言分支，也多给了两个手动开关：

| 开关 | 谁会去按它 | 效果 |
| :--- | :--- | :--- |
| `locl` / `ja` | 系统语言是日文 | 汉字自动换成日文笔形 |
| `locl` / `ko` | 系统语言是韩文 | 汉字自动换成韩文笔形 |
| `ss02` | 你手动按 | 强制切到日文汉字笔形 |
| `ss03` | 你手动按 | 强制切到韩文汉字笔形 |

HarfBuzz 逐条量过：`骨` 默认是 `s_uni9AA8`，`zh-tw` 与 `ss01` 落到 `t_uni9AA8`，`ja` 与 `ss02` 落到 `r_45132`，`ko` 与 `ss03` 落到韩文那一副。`次` 的日韩笔形并不相同，所以 `ss02` 与 `ss03` 不是同一个开关换了个名字。

JP 与 KR 两个分支省掉了这些弯弯绕：把 `cmap` 默认直接指向地域字形，一开门就是日文或韩文，给不认语言特性的软件用。

## 技术规格

| 项目 | 数值 |
| :--- | :--- |
| 字体格式 | TrueType，静态单字重 |
| 字重 | Regular 400 |
| `unitsPerEm` | 2000 |
| 主字体字形总数 | 42,573 |
| 主字体字符映射数 | 29,278 |
| Pan 合并版字形总数 | 63,860 |
| Pan 合并版字符映射数 | 41,208 |
| 简繁差异替换 | 13,097 |
| 日韩地域差异 | 日文 8,816 码位 / 韩文 8,832 码位 |
| `GSUB` lookup 数 | 主字体 24 / Pan 版 26 |
| 汉字全角步进 | 1988 单位 |
| 垂直度量 | ascent 2018 / descent -704 |
| 主字体大小 | 15,501,120 字节 |

`unitsPerEm` 可以理解为「一个 em 被切成多少格」。原 Anthropic Sans 是 2000 格，OPPO Sans 与 Noto Sans CJK 都是 1000 格，所以中文轮廓整体乘了 2 才搬过来；Noto 那一路再按 1.988 对齐到 1988 的全角步进。垂直度量也一并按汉字的实际上下边界重算过，避免行高把字切掉。

## 它认识多少字

| 范围 | 收录数 |
| :--- | :--- |
| CJK 统一汉字 U+4E00–U+9FFF | 20,976 |
| 扩展 A 区 U+3400–U+4DBF | 6,582 |
| 非基本平面（扩展 B 及以后） | 202 |
| 中文标点 U+3000–U+303F | 24（主字体）· 64（Pan 版） |
| 注音符号 U+3100–U+312F | 37 |
| 全角与半角形式 U+FF00–U+FFEF | 100（主字体）· 163（Pan 版） |
| 兼容汉字 U+F900–U+FAFF | 14 |
| 基本拉丁 U+0020–U+007E | 95 |
| 拉丁补充 U+0080–U+00FF | 96 |
| 平假名 U+3040–U+309F | 93（Pan 版起） |
| 片假名 U+30A0–U+30FF | 96（Pan 版起） |
| 半角片假名 U+FF61–U+FF9F | 63（Pan 版起） |
| Hangul 音节 U+AC00–U+D7A3 | 11,172（Pan 版起） |
| Hangul Jamo U+1100–U+11FF | 256（Pan 版起） |

`cmap` 一共写了四张子表：两张 format 4 管基本平面，两张 format 12 管全部码位，因此扩展区的字也能被找出来。四个子表指向同一个字形集合，不存在「浏览器认得、办公室软件不认得」的分叉。

原先那两款并不含假名与韩文，上表里标着「Pan 版起」的几行是 1.1.0 才搬进来的。这事值得说清：名字里的 CJK 指的是统一汉字区，不是「中日韩文字全包」的许诺。

## 九枚字体的分工

| 文件 | 默认字形 | 适合谁 |
| :--- | :--- | :--- |
| `AnthropicSans-Regular-CJK.ttf` | 简体 | 支持语言或字体特性的环境，可切繁体 |
| `AnthropicSans-Regular-CJK-TC.ttf` | 繁体 | 只读默认字形的软件，或就是想一直看繁体 |
| `AnthropicSans-Regular-CJK-Pan.ttf` | 简体 | 一份走天下，简繁日韩按语言自动翻页 |
| `AnthropicSans-Regular-CJK-JP.ttf` | 日文汉字 + 假名 | 不认特性的软件，或只想一直用日文 |
| `AnthropicSans-Regular-CJK-KR.ttf` | 韩文汉字 + Hangul | 不认特性的软件，或只想一直用韩文 |
| `AnthropicSans-Regular-CJK-Fangsong.ttf` | 简体，仿宋笔意 | 想要清雅瘦削的中文，日常排版与标题 |
| `AnthropicSans-Regular-CJK-Kai.ttf` | 简体，楷体笔意 | 想要带手写温度的中文，或者只是喜欢糯楷 |
| `AnthropicSans-Regular-CJK-Fangsong-Full.ttf` | 简体，仿宋中西文同源 | 想要清雅到底，连拉丁也带笔锋 |
| `AnthropicSans-Regular-CJK-Kai-Full.ttf` | 简体，楷体中西文同源 | 想要手写温度从汉字一直牵到字母 |

前五枚的字符覆盖、字形总数、度量完全一致，差别只在 `cmap` 默认指向哪一套汉字、以及要不要保留 `locl` 与 `ssXX` 开关。第六、七枚是风格分支：换的只有汉字轮廓，西文仍是 Anthropic Sans。第八、九枚是全风格版：在风格分支上把西文也换成同源拉丁，中文轮廓逐点未动。九枚在系统里各叫各的名字，一起装也不打架。

## 有几件小事想先说清楚

- **扩展 B 区是随源字体来的。** 非基本平面只收录了上游 OPPO Sans 4.0 已有的 202 个字，例如 U+20000 本身并不在里面。遇到极生僻的人名地名，仍可能显示豆腐块，这不是合并出了错，是原材料里就没有。
- **字重是固定的。** 上游 OPPO Sans 是可变字体，本仓库按 `wght = 400` 做了静态实例化，取的是 Regular 一档。
- **西文一个点没动。** 拉丁字形、原有的 `aalt`、`case`、`liga`、`frac`、`tnum` 等特性都保留着；主字体只多了 `ss01` 与 `locl`，Pan 版再添 `ss02`、`ss03`。
- **汉字不是全套换血。** 日韩分支只把与简中笔形有差异的码位换成 Noto 的地域字形，其余汉字仍沿用 OPPO 简体骨架。TrueType 的字形数上限是 65,535，Pan 版落在 63,860，留了 1,675 个余量，这是上限下的取舍，不是漏做。
- **日韩多数汉字长得一样。** Noto 内部有 8,282 个差异字形是 JP 与 KR 共用的同一个 cid，约 500 个字才真正分家。这是上游字体的设计，不是两枚字体复制粘贴。
- **提示指令清掉了。** 中文轮廓缩放后，原本为 1000 格写的 hinting 不再适用，已替换为空指令，改由渲染引擎自行处理，免得笔画被拉歪。
- **名字是新的。** 字体内部叫 `Anthropic Sans CJK`、`Anthropic Sans CJK TC`、`Pan`、`JP`、`KR`、`Anthropic Sans CJK Fangsong`、`Anthropic Sans CJK Kai`，没有碰 Noto、Source 与各路 OFL 保留名，也不会和系统里已有的 OPPO Sans 或 Anthropic Sans 抢名字。
- **风格分支的简繁开关不再翻页。** `ss01` 与 `locl` 的 lookup 仍在，13,097 对映射照旧执行，但两路风格源只有 SC 一套地区笔形，简繁两侧共轮廓；要看台标笔形请用前五枚。
- **仿宋的覆盖有缺口。** 朱雀仿宋是技术预览版，只换了 11,195 个基底码位（常用字、假名、CJK 标点都齐），扩展 A 与生僻字大多沿用 OPPO 黑体骨架；楷体源覆盖 27,776 个，几乎满格。中途试过拿剔骨仿宋补缺，两路仿宋笔意打架，撤了，宁可留一处说明白的缺口。
- **全风格版的西文覆盖也随源。** 仿宋全风格把 1,043 / 1,438 个非 CJK 码位换成同源拉丁，基本拉丁、希腊、西里尔大体齐；楷体全风格只换到 326 个，英文字母、数字与 ASCII 标点都在，但重音字母、希腊、西里尔仍沿用原本骨架。是上游糯楷没带那些字，不是漏做。
- **Full 不是字变多了。** 九枚的码位集合、字形总数、步进与度量都一样；全风格版只把西文轮廓换成同一支笔，`cmap`、`GSUB`、行宽与换行位置逐项不动。

字形来源、构建方法与授权逐项写在 [`FONT-NOTICES.md`](./FONT-NOTICES.md)，可复现的构建脚本在 [`scripts/build_pancjk.py`](./scripts/build_pancjk.py)。

## 仓库里都有什么

全部用相对链接写成，clone 下来也能点得动。

- [`AnthropicSans-Regular-CJK.ttf`](./AnthropicSans-Regular-CJK.ttf) —— 主字体，简体默认，可切换繁体
- [`AnthropicSans-Regular-CJK-TC.ttf`](./AnthropicSans-Regular-CJK-TC.ttf) —— 繁体默认版
- [`AnthropicSans-Regular-CJK-Pan.ttf`](./AnthropicSans-Regular-CJK-Pan.ttf) —— 合并版，简繁日韩一份走天下
- [`AnthropicSans-Regular-CJK-JP.ttf`](./AnthropicSans-Regular-CJK-JP.ttf) —— 日文分支
- [`AnthropicSans-Regular-CJK-KR.ttf`](./AnthropicSans-Regular-CJK-KR.ttf) —— 韩文分支
- [`AnthropicSans-Regular-CJK-Fangsong.ttf`](./AnthropicSans-Regular-CJK-Fangsong.ttf) —— 仿宋风格分支
- [`AnthropicSans-Regular-CJK-Kai.ttf`](./AnthropicSans-Regular-CJK-Kai.ttf) —— 楷体风格分支
- [`AnthropicSans-Regular-CJK-Fangsong-Full.ttf`](./AnthropicSans-Regular-CJK-Fangsong-Full.ttf) —— 仿宋全风格版
- [`AnthropicSans-Regular-CJK-Kai-Full.ttf`](./AnthropicSans-Regular-CJK-Kai-Full.ttf) —— 楷体全风格版
- [`STYLE-BRANCHES.md`](./STYLE-BRANCHES.md) —— 两枚风格分支的来路、覆盖与授权边界
- [`FULLSTYLE.md`](./FULLSTYLE.md) —— 全风格版补西文的倍率、覆盖与验收
- [`AnthropicSans-CJK-FullStyle-compare.png`](./AnthropicSans-CJK-FullStyle-compare.png) —— 西文端头四行对照
- [`AnthropicSans-CJK-Fangsong-Full-preview.png`](./AnthropicSans-CJK-Fangsong-Full-preview.png) / [`AnthropicSans-CJK-Kai-Full-preview.png`](./AnthropicSans-CJK-Kai-Full-preview.png) —— 两枚全风格版样张
- [`build_fullstyle_branches_report.json`](./build_fullstyle_branches_report.json) / [`verify_fullstyle_branches_report.json`](./verify_fullstyle_branches_report.json) —— 构建台账与 50 项验收
- [`AnthropicSans-CJK-styles-compare.png`](./AnthropicSans-CJK-styles-compare.png) —— 三种中文脾气对照
- [`AnthropicSans-CJK-Fangsong-preview.png`](./AnthropicSans-CJK-Fangsong-preview.png) / [`AnthropicSans-CJK-Kai-preview.png`](./AnthropicSans-CJK-Kai-preview.png) —— 两枚风格分支样张
- [`build_style_branches_report.json`](./build_style_branches_report.json) / [`verify_style_branches_report.json`](./verify_style_branches_report.json) —— 构建台账与 50 项验收
- [`AnthropicSans-CJK-preview.png`](./AnthropicSans-CJK-preview.png) —— 简繁对照样张
- [`specimen-light.png`](./specimen-light.png) / [`specimen-dark.png`](./specimen-dark.png) —— 纸样风浅底与深底样张
- [`specimens/`](./specimens/) —— JP 与 KR 分支的同版式样张，各一对
- [`SPECIMEN-README.md`](./SPECIMEN-README.md) —— 样张的画布、区块、标注与自检记录
- [`FONT-NOTICES.md`](./FONT-NOTICES.md) —— 字形来源、覆盖数字与授权说明
- [`OFL-1.1-NOTO.txt`](./OFL-1.1-NOTO.txt) —— 日韩字形随字体分发的 SIL OFL 1.1 全文
- [`OFL-1.1.txt`](./OFL-1.1.txt) / [`OFL-NUOKAI.txt`](./OFL-NUOKAI.txt) —— 仿宋与楷体两路风格源的许可全文
- [`scripts/`](./scripts/) —— 字体合并、终检与样张渲染脚本
- [`README.md`](./README.md) —— 你正在读的这一篇
- [`.gitattributes`](./.gitattributes) —— 告诉 Git 哪些文件别当文本看

GitHub 会从二级以上标题自动生成大纲，点开文件右上角的 Outline 就能跳章节，所以这里没有再手抄一份容易过期的目录。每个标题也都自带锚点，可以直接把 `#技术规格` 这样的链接发给别人。

## 遇到问题去哪找人

- 字形缺字、切换不生效、某款软件里显示异常：请到 [Issues](https://github.com/Euphrosina/AnthropicSans-CJK-Extension/issues) 说一声。附上软件名、系统版本和一句能复现的文字，会比一句「不显示」好用得多。
- 想聊聊排版、想晒晒用它排出来的页面：[Discussions](https://github.com/Euphrosina/AnthropicSans-CJK-Extension/discussions) 常开门。
- 关于凭证的安全问题请不要在公开 Issue 里贴任何密钥，私信维护者更合适。

## 想帮它变得更好

欢迎 PR，也欢迎只提一个错别字。几个最用得上的方向：

- [ ] 补齐扩展 B 以后的生僻字
- [ ] 增加 400 以外的静态字重
- [ ] 在更多编辑器里实测 `ss02` 与 `ss03` 的表现，把结论补进上表
- [ ] 给日文与韩文各做一张更长的段落样张
- [x] 做一张按规范排的纸样风样张，浅底深底各一版
- [x] 单独做仿宋与楷体两枚风格分支，不动原先五枚
- [x] 给两枚风格分支补上同源西文，让中西文同一支笔

改动前请先开个 Issue 说一句打算做什么，免得两个人同时给同一个字补笔画，那场面会有点可爱但很浪费。

## 许可与授权

本仓库只分发字体构建产物与说明文档，**不重新授权上游字体**。这一版一共五路来源，请分开看；两枚全风格版新补的西文与它们各自的中文同出一源，没有引入第三方：

- **西文字形**来自 Anthropic Sans，**简体与繁体汉字**来自 OPPO Sans 4.0 与 OPPO Sans 4.0 TC，各自的权利归各自的权利人。能否使用、能否再分发、能否商用，请以那两套字体的原始许可条款为准，使用前自行核对。
- **假名、Hangul 与日韩地域汉字**来自 Noto Sans CJK / Source Han Sans，采用 [SIL Open Font License 1.1](./OFL-1.1-NOTO.txt)。许可全文与原始版权声明已随仓库附带，字体内 `name` 表也写入了 Adobe 署名。
- **仿宋风格骨架**来自朱雀仿宋（技术预览），Copyright 2023 JadeFoci，采用 [SIL Open Font License 1.1](./OFL-1.1.txt)。
- **楷体风格骨架**来自糯楷 Nuokai（基于霞鹜文楷、Klee One 与 Gaegu），Copyright 2021-2026 LXGW 及各上游作者，采用 [SIL Open Font License 1.1](./OFL-NUOKAI.txt)，保留名详见该文件。
- 按 OFL 的要求，含这些字形的文件属于衍生字体：分发时须附上许可文本与版权声明，不得使用 `Noto`、`Source` 与各路保留名作为字体名，且衍生字体本身须以 OFL 1.1 授权，不能单独声明成 MIT 或闭源。

因此这一版的授权是「三路明确的 OFL 1.1，加两路以上游条款为准」，没有替任何一路擅自点头。全风格版的西文兜底轮廓仍是 Anthropic Sans 与 OPPO Sans 的骨架，同样按各自原条款。README、样张、脚本与 `.gitattributes` 由本仓库维护，可随仓库一起引用。

## 参考

写这一篇时，结构按 GitHub 官方文档对 README 的建议来安排：先讲项目做什么与为什么有用，再给可复制的上手步骤、最小示例与预期结果，最后交代求助渠道、贡献方式与授权；仓库内文件一律用相对链接，图片写有实际信息量的替代文本，长说明留在本文而不塞进 Wiki。

- [About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
- [Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
- [Adding a workflow status badge](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/adding-a-workflow-status-badge)
- [shields.io](https://shields.io/) —— 顶部徽章的静态与动态写法
- [SIL Open Font License 1.1](https://openfontlicense.org/) —— 第三路字形的授权全文

<details>
<summary>给维护者的一小段：想再推一份时</summary>

以下操作在你自己的电脑上做，用 `gh auth login` 或 Git Credential Manager 完成登录。不要把任何访问令牌写进命令、远程地址或配置文件，也不要把它贴进对话里。

```bash
cd AnthropicSans-CJK-Extension
# 仓库已存在，不必再 git init；用户名 Euphrosina 也早写进 README

git add -A
git commit -m "Add matching-Latin full style branches"
git push origin main
```

发新的发布包时，把九枚字体、八张主样张与许可文本收进整包，重算 `SHA256SUMS.txt`，再到 Releases 里建一个新 tag、挂上资产。GitHub 自动附带的 Source code 压缩包是仓库快照，别和整包拿混。

推完回到仓库首页，看一眼样张与徽章有没有好好待着，顺手就好。

</details>
