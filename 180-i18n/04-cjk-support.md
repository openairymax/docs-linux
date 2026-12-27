Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# agent-linux（AirymaxOS）CJK 支持详细设计
> **文档定位**：agent-linux（AirymaxOS，极境智能体操作系统）中文/日文/韩文（CJK）显示与输入支持详细设计\
> **文档版本**：v1.0.3\
> **最后更新**： 2026-12-16\
> **上级文档**：[agent-linux 设计文档](README.md)\
> **理论根基**：Linux 6.6 内核基线工程思想 + seL4 微内核设计思想 + Airymax 体系并行论\
> **SPDX-License-Identifier**：AGPL-3.0-or-later OR Apache-2.0

---

## 1. 设计目标与范围

### 1.1 设计目标

agent-linux（AirymaxOS）CJK 支持设计旨在为中文、日文、韩文用户提供完整的显示与输入能力。本设计聚焦三大目标：

1. **CJK 字符宽度正确计算**：终端、TUI、日志输出中 CJK 全角字符占 2 列宽度，半角字符占 1 列
2. **CJK 字体管理统一**：中日韩字体统一打包与管理（目标态：思源黑体 SC/JP/KR；0.0.5 实装口径见 §3.1）
3. **CJK 输入法集成**：IBus 开箱即用（0.0.5 实装为 IBus + libpinyin 拼音；五笔、Anthy、Mozc、Hangul 为后续目标，见 §5.1）

### 1.2 适用范围

- Linux 6.6 内核基线终端子系统的 CJK 宽字符处理
- 用户态终端（tmux / screen / konsole / gnome-terminal）CJK 显示
- TUI 框架（ncurses / newt / ratatui）的 CJK 支持
- 字体管理器 fontconfig 的 CJK 字体配置
- IBus / Fcitx 输入法框架集成

### 1.3 术语规范

本设计严格遵守 agent-linux 术语规范：agentrt（用户态）称为**微核心**（micro-core），agent-linux（OS 发行版）称为**微内核**（micro-kernel）。所有外部 Linux 发行版统一表述为"主流 Linux 发行版"，禁止使用 主流 Linux 发行版/主流 Linux 发行版 字样。CJK 编码契约在 agentrt 与 agent-linux 之间属于 IRON-9 v3 [SC] 共享契约层。

### 1.4 CJK 字符范围矩阵

| 范围 | Unicode 码点区间 | 字符数 | 宽度 | 备注 |
|------|------------------|--------|------|------|
| CJK 统一表意文字（基本） | U+4E00 ~ U+9FFF | 20,992 | 2 | 中日韩共用 |
| CJK 扩展 A | U+3400 ~ U+4DBF | 6,592 | 2 | 罕见汉字 |
| CJK 扩展 B-F | U+20000 ~ U+2FA1F | ~42,000 | 2 | 古汉字 |
| 平假名 | U+3040 ~ U+309F | 96 | 2 | 日文 |
| 片假名 | U+30A0 ~ U+30FF | 96 | 2 | 日文 |
| 谚文音节 | U+AC00 ~ U+D7AF | 11,184 | 2 | 韩文 |
| 全角 ASCII | U+FF00 ~ U+FFEF | 240 | 2 | 全角符号 |
| 半角片假名 | U+FF65 ~ U+FFDC | 64 | 1 | 半角日文 |
| CJK 标点 | U+3000 ~ U+303F | 64 | 2 | 全角标点 |

---

## 2. CJK 字符宽度计算

### 2.1 Unicode East Asian Width 标准

CJK 字符宽度遵循 Unicode 标准 UAX #11（East Asian Width），分为六类：

| 类别 | 缩写 | 宽度 | 示例 |
|------|------|------|------|
| 全角 | F（Fullwidth） | 2 | 全角 ASCII、CJK 标点 |
| 半角 | H（Halfwidth） | 1 | 半角片假名、半角 ASCII |
| 宽 | W（Wide） | 2 | CJK 统一表意、平假名、片假名 |
| 窄 | Na（Narrow） | 1 | ASCII、拉丁字母 |
| 中立 | N（Neutral） | 1 | 不属于 CJK 上下文时为 1 |
| 歧义 | A（Ambiguous） | 1 或 2 | 取决于 locale |

歧义字符（A）在 CJK locale（zh/ja/ko）下按 2 处理，否则按 1。

### 2.2 内核态 CJK 宽度计算

```c
/* include/linux/airy_cjk.h —— 内核态 CJK 宽度计算（禁用 wchar_t） */
#ifndef AIRY_CJK_H
#define AIRY_CJK_H

#include <linux/types.h>
#include <airymax/airy_utf8.h>

/* 字符宽度枚举 */
enum airy_char_width {
	AIRY_WIDTH_INVALID = -1,
	AIRY_WIDTH_ZERO     = 0,    /* 控制字符 */
	AIRY_WIDTH_NARROW   = 1,    /* ASCII、半角 */
	AIRY_WIDTH_WIDE     = 2,    /* CJK、全角 */
};

/* 判断码点是否为宽字符（CJK） */
static inline bool airy_cjk_is_wide(airy_unicode_t cp)
{
	/* CJK 统一表意文字（基本） */
	if (cp >= 0x4E00 && cp <= 0x9FFF)
		return true;
	/* CJK 扩展 A */
	if (cp >= 0x3400 && cp <= 0x4DBF)
		return true;
	/* CJK 扩展 B-F */
	if (cp >= 0x20000 && cp <= 0x2FA1F)
		return true;
	/* 平假名 */
	if (cp >= 0x3040 && cp <= 0x309F)
		return true;
	/* 片假名 */
	if (cp >= 0x30A0 && cp <= 0x30FF)
		return true;
	/* 谚文音节 */
	if (cp >= 0xAC00 && cp <= 0xD7AF)
		return true;
	/* 谚文字母 */
	if (cp >= 0x1100 && cp <= 0x11FF)
		return true;
	/* 全角 ASCII */
	if (cp >= 0xFF01 && cp <= 0xFF60)
		return true;
	/* 全角符号 */
	if (cp >= 0xFFE0 && cp <= 0xFFE6)
		return true;
	/* CJK 标点 */
	if (cp >= 0x3000 && cp <= 0x303E)
		return true;
	/* 箭头、方块等 */
	if (cp >= 0x2E80 && cp <= 0x303F)
		return true;
	return false;
}

/* 判断码点是否为零宽字符（控制字符、组合字符） */
static inline bool airy_cjk_is_zero_width(airy_unicode_t cp)
{
	if (cp == 0)
		return true;                       /* NUL */
	if (cp < 0x20 || (cp >= 0x7F && cp < 0xA0))
		return true;                       /* 控制字符 */
	if (cp >= 0x0300 && cp <= 0x036F)
		return true;                       /* 组合附加符号 */
	if (cp >= 0x200B && cp <= 0x200F)
		return true;                       /* 零宽空格等 */
	return false;
}

/* 判断码点是否为歧义字符（CJK locale 下为宽） */
static inline bool airy_cjk_is_ambiguous(airy_unicode_t cp)
{
	/* 常见歧义字符：希腊字母、西里尔字母、方块元素等 */
	if (cp >= 0x0391 && cp <= 0x03A9)        /* 希腊大写 */
		return true;
	if (cp >= 0x03B1 && cp <= 0x03C9)        /* 希腊小写 */
		return true;
	if (cp >= 0x0400 && cp <= 0x04FF)        /* 西里尔 */
		return true;
	if (cp >= 0x2500 && cp <= 0x257F)        /* 制表符 */
		return true;
	if (cp >= 0x25A0 && cp <= 0x25FF)        /* 几何形状 */
		return true;
	if (cp >= 0x2600 && cp <= 0x26FF)        /* 杂项符号 */
		return true;
	return false;
}

/* 计算单字符显示宽度（基于 locale） */
static inline int airy_cjk_char_width(airy_unicode_t cp, bool cjk_locale)
{
	int w;

	if (airy_cjk_is_zero_width(cp))
		return AIRY_WIDTH_ZERO;
	if (airy_cjk_is_wide(cp))
		return AIRY_WIDTH_WIDE;
	if (airy_cjk_is_ambiguous(cp))
		return cjk_locale ? AIRY_WIDTH_WIDE : AIRY_WIDTH_NARROW;
	return AIRY_WIDTH_NARROW;
}

/* 计算字符串显示宽度（按 UTF-8 字节序列） */
static inline int airy_cjk_str_width(const char *s, size_t len,
				       bool cjk_locale)
{
	struct airy_utf8_iter it;
	airy_unicode_t cp;
	int width = 0;
	int n;

	airy_utf8_iter_init(&it, s, len);
	while ((n = airy_utf8_next(&it, &cp)) > 0) {
		int w = airy_cjk_char_width(cp, cjk_locale);
		if (w < 0)
			return w;
		width += w;
	}
	return width;
}

#endif /* AIRY_CJK_H */
```

### 2.3 用户态 CJK 宽度计算

用户态 daemon 使用 mk_wcwidth（与内核态算法一致，但通过 `wcwidth()` 接口）：

```c
/* 用户态：CJK 宽度计算 */
#include <wchar.h>
#include <locale.h>
#include <airymax/airy_utf8.h>
#include <airymax/airy_cjk.h>

/* 计算字符串显示宽度（用户态版本） */
int airy_user_str_width(const char *s, size_t len, bool cjk_locale)
{
	const char *p = s;
	const char *end = s + len;
	int total = 0;

	while (p < end) {
		airy_unicode_t cp;
		int n = airy_utf8_decode((const unsigned char *)p,
					   end - p, &cp);
		if (n < 0)
			return -1;
		total += airy_cjk_char_width(cp, cjk_locale);
		p += n;
	}
	return total;
}
```

### 2.4 完整使用示例

```c
#include <stdio.h>
#include <string.h>
#include <airymax/airy_utf8.h>   /* 规划态：见 02-encoding-spec.md §2.3，[SC] 暂无此头 */
#include <airymax/airy_cjk.h>    /* 规划态：airy_cjk 原语库待 [IND] 实现 */

int main(void)
{
	const char *zh = "你好，世界！";      /* 中文 */
	const char *ja = "こんにちは世界";     /* 日文 */
	const char *ko = "안녕하세요 세계";    /* 韩文 */
	const char *mix = "Hello 世界! 안녕!"; /* 混合 */

	printf("zh width = %d (expected %zu*1 + %zu*2)\n",
		airy_cjk_str_width(zh, strlen(zh), true),
		(size_t)0, strlen(zh));
	printf("ja width = %d\n",
		airy_cjk_str_width(ja, strlen(ja), true));
	printf("ko width = %d\n",
		airy_cjk_str_width(ko, strlen(ko), true));
	printf("mix width (CJK locale) = %d\n",
		airy_cjk_str_width(mix, strlen(mix), true));
	printf("mix width (non-CJK locale) = %d\n",
		airy_cjk_str_width(mix, strlen(mix), false));

	/* 输出示例：
	 * zh width = 12 (6 个全角字符 × 2 = 12，含 2 个全角标点「，」「！」)
	 * ja width = 14 (7 字符，5 假名 × 2 + 2 汉字 × 2)
	 * ko width = 12 (6 字符 × 2)
	 * mix width (CJK locale) = 19
	 * mix width (non-CJK locale) = 17
	 */
	return 0;
}
```

---

## 3. CJK 字体管理

### 3.1 字体包结构

agent-linux 打包以下 CJK 字体作为发行版默认字体：

```bash
# /etc/agentrt/fonts.conf —— 字体配置
# 系统默认 CJK 字体：思源黑体（Source Han Sans）

# 字体 RPM 包结构
airymaxos-fonts-cjk-zh-cn-1.0.1-1.noarch.rpm    # 简体中文
airymaxos-fonts-cjk-zh-tw-1.0.1-1.noarch.rpm    # 繁体中文
airymaxos-fonts-cjk-ja-1.0.1-1.noarch.rpm        # 日文
airymaxos-fonts-cjk-ko-1.0.1-1.noarch.rpm        # 韩文
airymaxos-fonts-cjk-common-1.0.1-1.noarch.rpm    # 通用 CJK（共享字形）

# 字体安装路径
/usr/share/fonts/airymaxos/
├── SourceHanSansCN-Regular.otf       # 简体中文常规
├── SourceHanSansCN-Bold.otf          # 简体中文粗体
├── SourceHanSansTW-Regular.otf       # 繁体中文常规
├── SourceHanSansJP-Regular.otf       # 日文常规
├── SourceHanSansJP-Bold.otf          # 日文粗体
├── SourceHanSansKR-Regular.otf       # 韩文常规
└── SourceHanSansKR-Bold.otf          # 韩文粗体

# 等宽字体（终端用）
/usr/share/fonts/airymaxos/
├── SarasaMonoSC-Regular.ttf          # 简体等宽
├── SarasaMonoSC-Bold.ttf
├── SarasaMonoJP-Regular.ttf          # 日文等宽
└── SarasaMonoKR-Regular.ttf          # 韩文等宽
```

> **0.0.5 实装口径（2026-12-26）**：上面的 `airymaxos-fonts-cjk-*` 五子包与
> Sarasa Mono 是设计目标，0.0.5 尚未实装。0.0.5 直接消费 openEuler
> 24.03 LTS-SP3 仓库的字体包：正文中文由
> `google-noto-sans-cjk-ttc-fonts`（`Noto Sans CJK SC`，主）与
> `wqy-microhei-fonts`／`wqy-zenhei-fonts`（兜底）承担，等宽 CJK 由
> `google-noto-sans-mono-cjk-sc-fonts`（`Noto Sans Mono CJK SC`）承担，
> 西文由 `dejavu-fonts`／`liberation-fonts` 承担，均为 noarch、
> 三架构同包。`99-airymaxos-default.gschema.override` 与
> `65-airymaxos-sans.conf` 的正文族声明依赖 Noto Sans CJK SC 常规族存在；
> 该包此前不在 comps 桌面组，ISO 内只有 Mono 子包，正文字体族缺失时
> fontconfig 静默回退、GTK 与 UKUI 仍分属两套度量，2026-12-26 补入
> mandatory，文泉驿保留为回退。
>
> 等宽族是终端字距的关键：镜像此前没有任何等宽 CJK 族，mate-terminal 取
> `org.mate.interface monospace-font-name` 默认值 `Monospace 10` 时被解析成
> DejaVu Sans Mono，汉字回退到非等宽的文泉驿，汉字步进与相邻西文对不齐。
> Noto Sans Mono CJK SC 按「西文半角、汉字全角」2:1 设计（`unitsPerEm=1000`，
> `M/i/W/0` 宽 500，汉字与全角标点宽 1000），中英混排严格对齐。
> `99-airymaxos-default.gschema.override` 把该键设为
> `'Noto Sans Mono CJK SC 12'`，comps 桌面组
> 同批把字体包列为必备，两者缺一都会回落到 DejaVu。
>
> **0.0.5 实装口径（2026-12-16）**：mate-terminal 一类终端自持 GSettings
> profile，`gschema` 的 `monospace-font-name` 管不到它，它按通用族名
> `Monospace` 查 fontconfig。0.0.5 随 `airymaxos-release` 安装
> `/etc/fonts/conf.d/66-airymaxos-monospace.conf`，把
> `Noto Sans Mono CJK SC` prepend 到 `monospace` 族；缺这条规则时
> `fc-match monospace` 仍落到 DejaVu Sans Mono，汉字逐字回退而非 2:1 步进。
> 285H 现场 `fc-match monospace` 已解析到 `NotoSansCJK-Regular.ttc`
> （family `Noto Sans Mono CJK SC`），桌面测试
> `test_monospace_alias_prefers_noto_cjk` 守住该规则。
>
> **正文族与字号对齐（2026-12-25）**：`org.mate.interface` 的 schema
> 默认是 `Sans 10`，fontconfig 解析成 DejaVu Sans，汉字逐字回退到 CJK
> 字体；同一桌面上 GTK 窗口比 UKUI 的 Qt 窗口（`org.ukui.style`
> `system-font=Noto Sans CJK SC`、`system-font-size=11`）小一号，且西文
> 与汉字分属两套字宽与行高度量。0.0.5 在
> `99-airymaxos-default.gschema.override` 里把 GTK 的 `font-name` 与
> `document-font-name` 都钉成 `Noto Sans CJK SC 11`，并把
> `org.ukui.style` 的字体族与字号显式写入同一份 override；同时随
> `airymaxos-release` 安装
> `/etc/fonts/conf.d/65-airymaxos-sans.conf`，把
> `Noto Sans CJK SC` prepend 到 `sans-serif` 族，使浏览器与显式写通用
> 族名的控件也落到同一套度量。285H 上以临时 fontconfig 配置实测
> `sans-serif` 与 `Sans` 均解析为该族（此前为 DejaVu Sans），桌面测试
> `test_sans_alias_prefers_noto_cjk` 与
> `test_schema_override_minimal` 守住字体声明。

### 3.2 fontconfig 配置

```xml
<!-- /etc/fonts/conf.d/99-airymaxos-cjk.conf -->
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "fonts.dtd">
<fontconfig>

  <!-- 默认中文字体（简体） -->
  <match target="pattern">
    <test name="lang"><string>zh-CN</string></test>
    <test name="family"><string>sans-serif</string></test>
    <edit name="family" mode="prepend" binding="strong">
      <string>Source Han Sans CN</string>
    </edit>
  </match>

  <!-- 默认中文字体（繁体） -->
  <match target="pattern">
    <test name="lang"><string>zh-TW</string></test>
    <test name="family"><string>sans-serif</string></test>
    <edit name="family" mode="prepend" binding="strong">
      <string>Source Han Sans TW</string>
    </edit>
  </match>

  <!-- 默认日文字体 -->
  <match target="pattern">
    <test name="lang"><string>ja</string></test>
    <test name="family"><string>sans-serif</string></test>
    <edit name="family" mode="prepend" binding="strong">
      <string>Source Han Sans JP</string>
    </edit>
  </match>

  <!-- 默认韩文字体 -->
  <match target="pattern">
    <test name="lang"><string>ko</string></test>
    <test name="family"><string>sans-serif</string></test>
    <edit name="family" mode="prepend" binding="strong">
      <string>Source Han Sans KR</string>
    </edit>
  </match>

  <!-- 终端等宽字体 -->
  <match target="pattern">
    <test name="family"><string>monospace</string></test>
    <test name="lang"><string>zh-CN</string></test>
    <edit name="family" mode="prepend" binding="strong">
      <string>Sarasa Mono SC</string>
    </edit>
  </match>

</fontconfig>
```

### 3.3 字体回退策略

CJK 字体回退顺序（按 locale 优先级）：

```bash
# /etc/agentrt/font-fallback.conf —— 字体回退
zh_CN.UTF-8:
  primary:    Source Han Sans CN
  fallback1:  Noto Sans CJK SC
  fallback2:  WenQuanYi Micro Hei
  fallback3:  Source Han Sans JP

ja_JP.UTF-8:
  primary:    Source Han Sans JP
  fallback1:  Noto Sans CJK JP
  fallback2:  IPAGothic
  fallback3:  Source Han Sans CN

ko_KR.UTF-8:
  primary:    Source Han Sans KR
  fallback1:  Noto Sans CJK KR
  fallback2:  Nanum Gothic
  fallback3:  Source Han Sans CN
```

---

## 4. 终端宽字符处理

### 4.1 终端 CJK 显示原理

终端显示 CJK 字符需要满足三个条件：

1. **终端宽度计算正确**：每个 CJK 字符占 2 列，光标移动按列计算
2. **字体支持 CJK**：终端字体配置正确（如 Sarasa Mono SC）
3. **终端类型支持宽字符**：TERM=xterm-256color 或更高级别

### 4.2 ncurses CJK 集成

```c
/* TUI 程序使用 ncurses 显示 CJK 字符 */
#include <ncurses.h>
#include <locale.h>
#include <string.h>
#include <airymax/airy_utf8.h>
#include <airymax/airy_cjk.h>

int main(void)
{
	const char *zh_msg = "agent-linux（AirymaxOS）启动中...";
	const char *ja_msg = "エージェントを起動中...";
	int row, col;

	/* 设置 locale（必须，使 ncurses 处理 UTF-8） */
	setlocale(LC_ALL, "");

	/* 初始化 ncurses */
	initscr();
	cbreak();
	noecho();
	keypad(stdscr, TRUE);

	/* 启用颜色 */
	if (has_colors() == FALSE) {
		endwin();
		return 1;
	}
	start_color();
	init_pair(1, COLOR_GREEN, COLOR_BLACK);
	init_pair(2, COLOR_YELLOW, COLOR_BLACK);

	getmaxyx(stdscr, row, col);

	/* 显示中文（按宽度对齐） */
	int zh_w = airy_cjk_str_width(zh_msg, strlen(zh_msg), true);
	mvprintw(row / 2 - 1, (col - zh_w) / 2, "%s", zh_msg);
	attron(COLOR_PAIR(1));
	attroff(COLOR_PAIR(1));

	/* 显示日文 */
	int ja_w = airy_cjk_str_width(ja_msg, strlen(ja_msg), true);
	mvprintw(row / 2 + 1, (col - ja_w) / 2, "%s", ja_msg);

	refresh();
	getch();
	endwin();
	return 0;
}
```

### 4.3 终端宽度自适应

CJK 字符在终端中占 2 列，因此 TUI 布局必须按显示宽度计算：

```c
/* 终端 CJK 字符串居中对齐 */
int airy_terminal_center_print(WINDOW *win, int row, int max_col,
				  const char *msg)
{
	int width;
	int col;

	width = airy_cjk_str_width(msg, strlen(msg), true);
	if (width < 0)
		return width;

	col = (max_col - width) / 2;
	if (col < 0)
		col = 0;

	mvwprintw(win, row, col, "%s", msg);
	return 0;
}
```

### 4.4 控制台 VT 与开机 TUI 字体

桌面终端之外，还有两处文本面跑在 Linux 控制台（VT）上、没有自带字形：
登录前的控制台与 boot TUI（0.0.5 起在可用帧缓冲时改为 `/dev/fb0` 直写并
自带字形的全 Rust 程序；无帧缓冲时退回向 tty1 写 ANSI，该回退文案保持
ASCII）。控制台侧的可读性由 kbd 控制台点阵字体决定，boot TUI 帧缓冲路径
的字形由下方内嵌图集提供。

0.0.5 之前用 `latarcyrheb-sun32`（16x32），它只是 8x16 的整倍放大：笔画固定
4px、`H` 墨迹占满 14/16 字宽，中英混排又粗又挤。0.0.5 随 `airymaxos-release`
携带 Terminus 4.49.1 的 `ter-132n`（PSF2，16x32，SIL OFL 1.1，安装到
`/usr/lib/kbd/consolefonts/`）：同为 180x56 的版面，但按 16x32 原生绘制，
笔画 2px、字形 13/16，字距与笔画比例回到可读区间。

控制台字体由 `desktop/console-font.sh` 只定义一次（默认值、路径与日志），
`%post` 与 kickstart 各调用一次；`%check` 断言文件存在、gzip 完整与 PSF2
魔数 `72b5`。

**boot TUI 中文显示（0.0.5 实装口径 2026-12-16）**：Linux VT 的字形表上限
512 且不支持真双宽，纯 VT 输出无法解决汉字方块，故 boot TUI 改为帧缓冲
直写：打开 `/dev/fb0`（`SupplementaryGroups=video` 提供权限）并
`KDSETMODE(KD_GRAPHICS)` 接管终端，按 32x32 像素网格直接绘字；字形来自
编译期嵌入的 Noto Sans Mono CJK SC 位图图集
（`crates/boot-tui/data/cjk-glyphs.bin`，`AGLY0001` 格式，21876 个字形、
2,887,644 字节，OFL 1.1 许可见同目录 `LICENSE-noto-cjk`，登记于
`system/tui/assets.ledger` 的 `cjk-glyph-atlas`），不依赖根文件系统上的
字体文件。帧缓冲不可用、控制台字号异常或回退到 VT 时，仍走 ANSI 输出并
保留可读性。`boot-tui.service` 必须保持 `TTYReset=no`：systemd 的
`TTYReset=yes` 会在 boot-tui 设置 `KD_GRAPHICS` 后把终端复位回 `KD_TEXT`，
fbcon 重绘随即清空帧缓冲，标题栏与顶部初始行永久缺失；终端恢复由 boot-tui
自己负责（退出恢复 termios 与 `KD_TEXT`），退出后 `getty@tty1` 自带复位再
清理一次。F5 重绘走强制整屏路径，不受逐行比对优化影响。285H 实机帧缓冲
抓帧确认标题栏、初始行、中文正文与 footer 完整、无方块，F5 注入后顶部
8 行由全零恢复为完整亮区（76227 非零字节）。

---

## 5. CJK 输入法集成

### 5.1 IBus 输入法框架

agent-linux 默认使用 IBus 输入法框架，开箱即用：

```bash
# 安装 IBus + CJK 输入法
dnf install ibus ibus-libpinyin ibus-anthy ibus-hangul

# 设置环境变量
export GTK_IM_MODULE=ibus
export QT_IM_MODULE=ibus
export XMODIFIERS=@im=ibus

# 启动 IBus daemon
ibus-daemon -drx

# 配置输入法列表（拼音 + Anthy + Hangul）；首位即登录后的默认引擎
# 发行版默认值由 99-airymaxos-default.gschema.override 给出，此处为同一契约
gsettings set org.freedesktop.ibus.general preload-engines \
    "['libpinyin', 'xkb:us::eng', 'anthy', 'hangul']"

# 切换输入法快捷键（Super + Space）
gsettings set org.freedesktop.ibus.general.hotkey triggers \
    "['<Super>space']"
```

> **0.0.5 实装口径（2026-12-10）**：0.0.5 只交付 **IBus + `ibus-libpinyin`**
> 中文拼音引擎；`ibus-anthy`（日文）与 `ibus-hangul`（韩文）未进镜像，上面的
> 安装与 `preload-engines` 示例中的后两者属设计目标。镜像实际值为
> `preload-engines=['libpinyin','xkb:us::eng']`、`engines-order` 同步，
> 由 `99-airymaxos-default.gschema.override` 给出；`GTK_IM_MODULE`／
> `QT_IM_MODULE`／`XMODIFIERS` 由 `xinitrc.d/70-airymax-im.sh` 导出，
> autostart 的 `Exec` 调 `/usr/lib/airymaxos/desktop/im_start.sh`：
> 该包装脚本只在守护进程缺席时拉起 `ibus-daemon -dx`，随后按墙钟等待
> 全局引擎（默认 420 秒，每 60 秒写一条 `status=waiting elapsed=...`），
> 仍为空时按 `preload-engines` 首项显式设置并在 15 秒内确认生效；只在
> 为空时兜底、不覆盖用户已选引擎，也不替换正在运行的守护进程；仅当守护
> 进程确实退出才重拉一次，失败结论行带 `daemon=up/down`。结论行统一写
> `AIRYMAX-IM status=...` 到 journal（`journalctl -t airymax-im`）。
> 验收轮 52044159474 的 aarch64 USB 腿与 52070992524 的 aarch64 CD-ROM
> 腿都出现过守护进程已在跑而全局引擎落位晚于旧窗口的首启，后者还因旧
> 脚本误报 `failed` 并重复执行 `-r` 而留下相反结论。微信输入法没有
> Linux 版，无法内置。

拼音引擎的开箱参数同样落在 override 的
`[com.github.libpinyin.ibus-libpinyin.libpinyin]` 段（键名与类型取自包内
gschema，非推断值）：

```ini
lookup-table-page-size=7      ; 一页 7 个候选，横向候选窗少翻页
comma-period-page=true        ; 逗号/句号翻页
suggestion-candidate=true     ; 联想候选
fuzzy-pinyin=true             ; 只开平翘舌 z-zh / c-ch / s-sh
fuzzy-pinyin-an-ang=false     ; 显式关闭上游默认开启的噪声子键
fuzzy-pinyin-en-eng=false
fuzzy-pinyin-in-ing=false
fuzzy-pinyin-f-h=false
fuzzy-pinyin-l-n=false
```

### 5.2 输入法配置文件

```ini
# /etc/agentrt/ibus/config.ini —— IBus 默认配置
[general]
preload-engines = ["libpinyin", "xkb:us::eng", "anthy", "hangul"]
hotkey-triggers = ["<Super>space"]
use-system-keyboard-layout = true

[engine/libpinyin]
main-font = "Sarasa Mono SC 14"
input-mode = "pinyin"
shuangpin-type = "ms"
correct-pinyin = true
fuzzy-pinyin = true

[engine/anthy]
main-font = "Sarasa Mono JP 14"
input-mode = "hiragana"
typing-method = "kana"
period-style = "ja"
comma-style = "ja"

[engine/hangul]
main-font = "Sarasa Mono KR 14"
keyboard = "2-set"
auto-reorder = true
word-commit = false
```

> **0.0.5 实装口径（2026-12-10）**：`/etc/agentrt/ibus/config.ini` 未落地。
> 0.0.5 的输入法默认值**单一事实源**是 `99-airymaxos-default.gschema.override`
> （经 `glib-compile-schemas` 编入 `/usr/share/glib-2.0/schemas/`），避免
> 文件与 gsettings 两套默认值互相覆盖。上例中的 anthy／hangul 段随引擎未进
> 镜像而暂不生效。

### 5.3 字体配置示例

```bash
# /etc/agentrt/ibus/font.conf —— IBus 字体配置
# 根据当前输入法自动切换字体
[font-default]
font = "Sarasa Mono SC 14"
locale = "zh_CN.UTF-8"

[font-ja]
font = "Sarasa Mono JP 14"
locale = "ja_JP.UTF-8"
trigger-engine = "anthy"

[font-ko]
font = "Sarasa Mono KR 14"
locale = "ko_KR.UTF-8"
trigger-engine = "hangul"
```

---

## 6. 国密 CJK 合规

在 zh_CN.UTF-8 locale 下，CJK 字符与国密算法（SM2/SM3/SM4）配合使用：

```c
/* 国密 SM3 哈希计算（输入为 CJK UTF-8 字符串） */
#include <openssl/evp.h>
#include <airymax/airy_utf8.h>
#include <airymax/airy_cjk.h>

int airy_sm3_hash_cjk(const char *input, size_t input_len,
			unsigned char *out, size_t *out_len)
{
	EVP_MD_CTX *ctx;
	int ret;

	/* 1. 校验 UTF-8 合法性 */
	if (airy_utf8_validate(input, input_len) < 0)
		return -EILSEQ;

	/* 2. SM3 哈希 */
	ctx = EVP_MD_CTX_new();
	if (!ctx)
		return -ENOMEM;

	ret = EVP_DigestInit_ex(ctx, EVP_sm3(), NULL);
	if (ret != 1) {
		ret = -EIO;
		goto out_free_ctx;
	}

	ret = EVP_DigestUpdate(ctx, input, input_len);
	if (ret != 1) {
		ret = -EIO;
		goto out_free_ctx;
	}

	ret = EVP_DigestFinal_ex(ctx, out, out_len);
	if (ret != 1)
		ret = -EIO;
	else
		ret = 0;

out_free_ctx:
	EVP_MD_CTX_free(ctx);
	return ret;
}
```

---

## 7. 性能考量

### 7.1 CJK 宽度计算开销

| 操作 | 开销（ns） | 备注 |
|------|-----------|------|
| 单字符宽度判断 | 5-15 | if-else 链 |
| 1KB CJK 字符串宽度 | 200-500 | 线性扫描 |
| 4KB CJK 字符串宽度 | 800-2000 | 线性扫描 |
| fontconfig 查找字体 | 10,000-50,000 | 首次查询 |
| 字体回退查询 | 50,000-200,000 | 多次查找 |

### 7.2 优化策略

1. **宽度表预计算**：常用 CJK 范围（U+4E00 ~ U+9FFF）预计算 20992 个查找表项
2. **字体缓存**：fontconfig 查询结果缓存到 `/var/cache/fontconfig/`
3. **批量处理**：TUI 渲染时一次性计算所有字符宽度，避免重复

---

## 8. 错误码体系对接

CJK 子系统错误码纳入 agent-linux 统一错误码体系：

| 错误码 | 数值 | 含义 |
|--------|------|------|
| AIRY_E_CJK_INVALID_CP | -911 | 无效 CJK 码点 |
| AIRY_E_CJK_FONT_MISSING | -912 | CJK 字体缺失 |
| AIRY_E_CJK_WIDTH_AMBIGUOUS | -913 | 字符宽度歧义 |
| AIRY_E_CJK_INPUT_METHOD | -914 | 输入法错误 |
| AIRY_E_CJK_TERMINAL | -915 | 终端 CJK 支持错误 |

---

## 9. 五维原则映射

| 原则 | 在本设计的体现 |
|------|---------------|
| **A-3 人文关怀** | CJK 用户获得与英文用户对等的显示与输入体验 |
| **E-4 跨平台一致性** | CJK 字符宽度按 Unicode 标准统一计算 |
| **E-5 命名语义化** | `airy_cjk_*` 函数名即语义 |
| **E-6 错误可追溯** | 详细错误码（-911 ~ -915）覆盖 CJK 处理错误 |
| **E-7 文档即代码** | CJK 字体配置以代码形式管理 |
| **A-2 极致细节** | 歧义字符按 locale 精细处理 |

---

## 10. IRON-9 v3 同源映射

| 组件 | agent-linux（[SC]） | agentrt（[SC]） | 共享 |
|------|------------------------|------------------|------|
| CJK 宽度计算 | 内核 + 用户态 | 用户态 | `airy_cjk.h` 完全共享 |
| Unicode 范围表 | 编译期常量 | 编译期常量 | 范围定义 |
| 错误码 | AIRY_E_CJK_* | AIRY_E_CJK_* | `error.h` |

---

## 11. 相关文档

- `180-i18n/README.md`（国际化主索引）
- `180-i18n/01-locale-design.md`（Locale 设计）
- `180-i18n/02-encoding-spec.md`（编码规范）
- `50-engineering-standards/01-coding-standards.md`（编码规范）
- `140-application-development/README.md`（多语言 SDK）

---

## 12. 参考材料

- Unicode UAX #11（East Asian Width）
- Unicode UAX #38（CJK 统一表意文字）
- Linux 6.6 `lib/charset.c`
- fontconfig 文档
- IBus 项目文档
- 思源黑体（Source Han Sans）字体规范
- 国密算法标准（GM/T 0004 SM3、GM/T 0002 SM4）

---

> **文档结束** | agent-linux（AirymaxOS）CJK 支持详细设计 
