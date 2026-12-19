# 用 color 给网页配色

[英文说明](./README.md) · [MIT 许可证](./LICENSE)

`color` 是一个 JavaScript 库，可以解析 CSS 颜色、转换颜色格式，也可以按比例混色。下面从一种蓝色出发，给网页上的提示框搭配文字、背景和边框颜色。

## 准备本地源码

本仓库是 `Qix-/color` 的一个分支（fork）。直接运行 `npm install color` 会安装 npm 上的发布版。要使用本分支的混色优化，请下载本仓库的源码。

示例需要 Node.js 18 或更高版本和 npm。先在本仓库首页选择 **Code → Download ZIP**。解压后，打开同时包含 `package.json` 和 `index.js` 的文件夹。

在这个文件夹里打开终端，检查 Node.js 版本并安装运行依赖。

```sh
node --version
npm install --omit=dev
```

## 给提示框配色

在 `index.js` 旁新建 `配色.mjs`，把下面的代码保存为 UTF-8。这个库使用 ES 模块，`.mjs` 文件可以直接使用 `import`。

```js
import Color from './index.js';

const 主色 = Color('#1E40AF');
const 背景 = 主色.mix(Color('#fff'), 0.9);
const 边框 = 主色.alpha(0.4);

console.log('文字', 主色.hex());
console.log('背景', 背景.hex());
console.log('边框', 边框.hexa());
```

在同一目录运行示例。

```sh
node 配色.mjs
```

终端会输出三行可以用在 CSS 里的色值。

```text
文字 #1E40AF
背景 #E9ECF7
边框 #1E40AF66
```

`主色.mix(另一种颜色, 权重)` 会返回新颜色，原来的主色保持不变。权重通常取 0 到 1，省略时为 0.5。示例中的两种颜色都不透明，所以 `0.9` 表示白色占 90%。想让背景更接近主色，可以把权重调低。

`.alpha(0.4)` 把边框的不透明度设为 40%。`.hex()` 只输出红、绿、蓝三个通道，`.hexa()` 会在末尾加上表示不透明度的两位十六进制数。

## 混合半透明颜色

把下面的代码保存为同一目录下的 `混色.mjs`。红色用 HSL 表示，蓝色用十六进制表示。

```js
import Color from './index.js';

const 红色 = Color.hsl(0, 100, 50).alpha(0.5);
const 蓝色 = Color('#00f');
const 混合色 = 红色.mix(蓝色);

console.log('通道值', 混合色.array().join(', '));
console.log('CSS', 混合色.string(0));
```

运行第二个示例。

```sh
node 混色.mjs
```

```text
通道值 63.75, 0, 191.25, 0.75
CSS rgba(64, 0, 191, 0.75)
```

这里的红色是半透明的，蓝色完全不透明。即使两种颜色的权重相同，结果也更偏蓝。

`.array()` 保留红、绿、蓝三个通道的小数。不透明度小于 1 时，数组的第四个数就是不透明度。`.string(0)` 会把 RGB 通道值取整。

### 本分支优化了什么

`mix()` 会先把两种颜色转成 RGB。以前每读取一个通道就要复制一次颜色对象。本分支直接读取转换后的通道值。用库内置的颜色对象混色时，每次可以少创建 6 个临时对象。权重和透明度的计算方式保持不变。

## 在已有项目中使用

先按上面的步骤安装源码依赖。把源码文件夹命名为 `color`，和你的应用文件夹放在同一级。在应用的 `package.json` 所在目录运行以下命令。

```sh
npm install ../color
```

把 `配色.mjs` 复制到应用目录，将第一行换成 `import Color from 'color';`。再运行 `node 配色.mjs`，输出应与第一个示例一致。项目引用的是本地目录，请保留旁边的 `color` 文件夹。

## 常见问题

| 遇到的情况 | 处理方法 |
| --- | --- |
| `Unable to parse color from string` | 中文可以用于变量名和输出标签。颜色值请用 `'#ff0000'` 或 `'red'`，库无法直接解析 `'红色'`。输入 `rgb(255, 0, 0)` 时要用半角括号和逗号。 |
| `Argument to "mix" was not a Color instance` | 先把颜色字符串转换为颜色对象，例如 `主色.mix(Color('#fff'), 0.9)`。 |
| `ERR_MODULE_NOT_FOUND` | 在源码目录运行时，检查示例和 `index.js` 是否在同一目录，并确认已安装依赖。在应用目录运行时，检查导入语句是否用了 `'color'`。 |
| Windows 找不到 `配色.mjs` | 确认终端所在目录包含这个文件，并检查文件名有没有多余的 `.txt` 后缀。 |
| PowerShell 无法运行 `npm.ps1` | 在命令提示符中运行安装命令，或在 PowerShell 中把 `npm` 换成 `npm.cmd`。 |
| 中文显示为乱码 | 将示例文件保存为 UTF-8，并使用支持 UTF-8 的终端。 |
