# LaTeX Template Commands Documentation

This document details the available LaTeX commands, environments, and styled boxes provided by this template.

## Table of Contents

1. [General Formatting and Utilities](#general-formatting-and-utilities)
2. [Mathematical Symbols and Operators](#mathematical-symbols-and-operators)
3. [Calculus and Analysis](#calculus-and-analysis)
4. [Theorems and Styled Boxes](#theorems-and-styled-boxes)
5. [Mathematical Letter Fonts](#mathematical-letter-fonts)

---

## General Formatting and Utilities

| Command | Usage | Description |
| --------- | ------- | ------------- |
| `\parinn` | `\parinn` | Sets paragraph indentation to 1cm. |
| `\parinf` | `\parinf` | Sets paragraph indentation to 0cm. |
| `\sol` | `\sol` | Starts a solution block with bold italic "Solution:". |
| `\solve{...}` | `\solve{Result}` | Inline solution block followed by a QED symbol. |
| `\Qed` | `\Qed` | Places a QED symbol flush right. |
| `\incfig{name}` | `\incfig{figure_name}` | Imports an Inkscape PDF+LaTeX figure from `./figures/`. |
| `\circled{char}` | `\circled{1}` | Wraps a character in a circle. |

---

## Mathematical Symbols and Operators

| Command | Usage | Description |
|---------|-------|-------------|
| `\eps` | `\eps` | Alias for `\epsilon`. |
| `\veps` | `\veps` | Alias for `\varepsilon`. |
| `\lt`,  `t` | `\lt( ...t)` | Shorthand for `\left` and `ight`. |
| `\bs{...}` | `\bs{x}` | Shorthand for `\boldsymbol`. |
| `\exs` | `\exs` | Alias for `\exists`. |
| `\st` | `\st` | Alias for `\strut`. |
| `\dps{...}` | `\dps{\sum}` | Shorthand for `\displaystyle`. |
| `\id` | `\id` | Identity operator (roman font). |
| `\abs{x}` | `\abs{x}` | Paired delimiter for absolute value $\|x\|$. |
| `orm{x}` | `orm{x}` | Paired delimiter for norm $\|x\|$. |
| `\ceil{x}` | `\ceil{x}` | Paired delimiter for ceiling $\lceil xceil$. |
| `\floor{x}` | `\floor{x}` | Paired delimiter for floor $\lfloor xfloor$. |
| `ound{x}` | `ound{x}` | Paired delimiter for rounding $\lfloor xceil$. |
| `\uin` | `\uin` | Vertically rotated $\in$ symbol. |
| `\usubset` | `\usubset` | Vertically rotated $\subset$ symbol. |
| `\Lap` | `\Lap` | Laplace transform operator $\mathcal{L}$. |
| `\Var` | `\Var` | Variance operator. |
| `\Cov` | `\Cov` | Covariance operator. |
| `\E` | `\E` | Expected value operator. |

---

## Calculus and Analysis

| Command | Usage | Description |
|---------|-------|-------------|
| `\del{u}{x}` | `\del{u}{x}` | Partial derivative $\frac{\partial u}{\partial x}$. |
| `\Del{n}{u}{x}` | `\Del{n}{u}{x}` | $n$-th order partial derivative $\frac{\partial^n u}{\partial^n x}$. |
| `\deld{u}{x}` | `\deld{u}{x}` | Display-style partial derivative. |
| `\Deld{n}{u}{x}` | `\Deld{n}{u}{x}` | Display-style $n$-th order partial derivative. |
| `\der{y}{x}` | `\der{y}{x}` | Ordinary derivative $\frac{\mathrm{d}y}{\mathrm{d}x}$. |
| `\dd[n]` | `\dd`, `\dd[2]` | Differential operator $d$ or $d^n$ (slanted roman). |
| `\dv[n]{y}{x}` | `\dv{y}{x}`, `\dv[2]{y}{x}` | Smart derivative command. |
| `\pdv[n]{u}{x}` | `\pdv{u}{x}`, `\pdv[2]{u}{x}` | Smart partial derivative command. |
| `\lub` | `\lub` | Least Upper Bound (roman). |

---

## Theorems and Styled Boxes

These boxes are implemented using `tcolorbox`. Most have two versions: one for sections and one for chapters (e.g., `Theorem` vs `theorem`).

| Environment | Command Shorthand | Description |
|-------------|-------------------|-------------|
| `Theorem` / `theorem` | `hm{Title}{Content}` | Blue-themed theorem box. |
| `Theoremcon` | `hmcon{Content}` | Continued theorem box. |
| `Corollary` / `corollary` | `\cor{Title}{Content}` | Purple-themed corollary box. |
| `Lemma` / `lemma` | `\mlemma{Title}{Content}` | Brown-themed lemma box. |
| `Prop` / `prop` | `\mprop{Title}{Content}` | Dark blue-themed proposition box. |
| `claim` | `\clm{Title}{Ref}{Content}` | Green-themed claim box. |
| `Example` / `example` | `\ex{Title}{Content}` | Teal-themed example box. |
| `Definition` / `definition` | `\dfn{Title}{Content}` | Red-themed definition box. |
| `Exercise` / `exercise` | `\mer{Title}{Content}` | Cyan-themed exercise box. |
| `question` | `\qs{Title}{Content}` | Boxed question environment. |
| `solution` | | Green-themed solution box. |
| `wconc` | `\wc{Title}{Content}` | Red-themed "Wrong Concept" box. |
| `note` | `t{Content}` | Grey-themed note box with a shadow. |
| `myproof` | `\pf{Title}{Content}` | Styled proof environment. |

---

## Mathematical Letter Fonts

### Number Sets

| Command | Output | Usage |
|---------|--------|-------|
| `\RR` | $\mathbb{R}$ | `\RR` or `\RR[n]` for $\mathbb{R}^n$. |
| `\NN` | $\mathbb{N}$ | `\NN` or `\NN[n]` for $\mathbb{N}^n$. |
| `\ZZ` | $\mathbb{Z}$ | `\ZZ` or `\ZZ[n]` for $\mathbb{Z}^n$. |
| `\QQ` | $\mathbb{Q}$ | `\QQ` or `\QQ[n]` for $\mathbb{Q}^n$. |
| `\CC` | $\mathbb{C}$ | `\CC` or `\CC[n]` for $\mathbb{C}^n$. |
| `\PP` | $\mathbb{P}$ | `\PP` or `\PP[n]` for $\mathbb{P}^n$. |
| `\HH` | $\mathbb{H}$ | `\HH` or `\HH[n]` for $\mathbb{H}^n$. |
| `\FF` | $\mathbb{F}$ | `\FF` or `\FF[n]` for $\mathbb{F}^n$. |
| `\EE` | $\mathbb{E}$ | Expected Value. |

### Letter Styles

| Prefix | Example | Style |
|--------|---------|-------|
| `bb` | `\bbA` | BlackBoard Bold ($\mathbb{A}$). |
| `mc` | `\mcA` | MathCal ($\mathcal{A}$). |
| `bm` | `\bmA`, `\bma` | Bold Math ($\boldsymbol{A}, \boldsymbol{a}$). |
| `s` | `\sA` | MathScr ($\mathscr{A}$). |
| `mf` | `\mfA`, `\mfa` | Math Fraktur ($\mathfrak{A}, \mathfrak{a}$). |
