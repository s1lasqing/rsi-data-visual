# RSI Data Visual · SkillRet 画布构建

基于 [rsi-flow-visual](https://github.com/ymxiong/rsi-flow-visual) 的 `43b8f53`。供 [rsi-data-platform](https://github.com/s1lasqing/rsi-data-platform) 通过同级路径引用。改动集中在 `package.json` 和 `yarn.lock`，固定了 `deasync` 并更新了 Rollup 的 TypeScript 插件。实验画布沿用上游 `VisualDiagram`。

在 Node.js 24、Yarn 1.22.22 环境下执行：

```powershell
yarn install --frozen-lockfile
yarn build:lib
```

确认生成 `dist/index.js` 后，再到同级的 `rsi-data-platform` 安装依赖。 [完整复现步骤](https://github.com/s1lasqing/rsi-data-spring-boot)

阶段任务 4（part2）的 SkillRet 页面用 `VisualDiagram` 显示整题检索、按需求补查以及结果节点。画布中的拖动用于调整节点位置，节点执行顺序由后端流程 JSON 的 `routes` 指定。[实验页面仓库](https://github.com/s1lasqing/rsi-data-platform)

## 上游项目说明

# 本地引用打包产物（dist）

## 1. 构建本项目

在本项目根目录执行：

```bash
yarn install
yarn build
```

修改源码后动态调试可运行 `yarn build:lib --watch`，保持该命令运行即可持续更新 `dist`。

## 2. 在使用方项目添加本地依赖

在使用方项目的 `package.json` 中，将依赖路径设为**本项目根目录**（不是 `dist` 目录）：

```json
{
  "dependencies": {
    "@horsecoder/visual-core": "file:../rsi-flow-visual"
  }
}
```

相对路径从使用方项目目录解析，也可改为本机绝对路径；保存后在使用方项目运行 `yarn install`，代码通过 `import VisualDiagram from '@horsecoder/visual-core'` 引用。动态调试希望改动自动同步时，使用 `yarn link`（先在本项目运行 `yarn link`，再在使用方运行 `yarn link @horsecoder/visual-core`）；使用方还需监听链接包的变化，并确保共用同一份 React。
