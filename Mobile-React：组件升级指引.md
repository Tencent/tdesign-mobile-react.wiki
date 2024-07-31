## 目标
组件功能、DOM、视觉交互、组件示例对齐 Mobile Vue，与其共用一套样式文件、一套API文档。

## 相关仓库github地址
- [tdesign-mobile-react库](https://github.com/Tencent/tdesign-mobile-react)：主仓
- [tdesign-common库](https://github.com/Tencent/tdesign-common)：子仓库，包含组件样式、设计指南等
- [tdesign-api库](https://github.com/TDesignOteam/tdesign-api)：可辅助生成组件 API 文档

## 运行项目
```
// 初始化和更新子模块
git submodule init && git submodule update

// 安装依赖
npm i

// 运行 && 调试（官网的示例代码展示 && 交互是否符合预期）
npm run dev

// 单元测试部分（可跳过）
// Demo示例改动，需要先重新更新Demo快照，然后执行测试，测试通过后再提交PR
npm run test:demo
npm run test:snap-update

// 执行测试
npm run test
```

⚠️：分别 fork tdesign-mobile-react、tdesign-common 和 tdesign-api 等仓库，后期有修改需要分别提交 pr。

## 开发注意点
**请暂时避免使用develop提交PR，同名分支会无法触发 `pr-comment-ci`**
- **API文档更新**
>> 通过tdesign-api平台，将API内容同步到Mobile React框架，并更新到框架。API平台使用方式见仓库使用文档。
- **组件样式文件需改用新路径，旧路径移除（以 `Progress` 组件为例）。**
>> 当前 mobile vue 端的实现与小程序端有差异，切换后样式会失效，需要将组件 DOM 结构与 Mobile Vue 端保持一致
> <img width="1129" alt="企业微信截图_e0e1b897-1a86-4863-b293-94d8c1c16b3a" src="https://github.com/user-attachments/assets/9a0f059d-933a-4c83-a3e3-102286aa6f88">

- **组件 DEMO 与示例代码保持一致 && 对齐Mobile Vue端**
> <img width="1916" alt="企业微信截图_0fc157b4-7bf1-484d-82c1-36c524fb13ab" src="https://github.com/user-attachments/assets/5c97a9d5-820d-446c-9202-31921153753d">
<br/>

>> 左侧文字描述和示例代码在子仓库下修改，文件路径`src/_common/docs/mobile/api/progress.md`，修改方式如下图所示，修改后需要另外提 `pr` 到 `tdesign-common` 库
<br/>

> <img width="379" alt="企业微信截图_05222ee1-bcac-4ae3-b480-bcb07195660f" src="https://github.com/user-attachments/assets/45379878-9d37-4979-a055-fa4991b332bd">

## 【可选】单元测试

单元测试要求：可参考[单元测试指引](https://github.com/Tencent/tdesign-mobile-vue/wiki/mobile-vue%EF%BC%9A%E5%8D%95%E5%85%83%E6%B5%8B%E8%AF%95%E6%8C%87%E5%BC%95)

