# 大肥鱼 · LangCore Live2D 角色包（正常比例版）

蓝发鲸鱼娘「大肥鱼」的正常比例女仆装形象，拆层绑定为
[LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio)
兼容角色包（25 个部件，1752×2336 画布）。本仓库同时保留 Cubism 版
（`Dafeiyu.moc3` 等根目录文件），LangCore 包为 `langcore.json` +
`characters/dafeiyu/`。

## 制作说明（2026-12-16）

以正常立绘为母版，用 Gemini 网页版 Nano Banana 3（Neon + 高思考）
逐层生成 16 张真透明图层（后发/身体/双臂/脸模/前发/头饰/眼白/虹膜/
高光/上下睫毛/闭眼/眉/鼻嘴/张口/嘟嘴），配准后拆分左右件打包。
配准记录：前发 ×0.35、后发 ×0.62、头饰 ×0.30 缩放对位；
鼻与闭嘴分别上移 185/200px 对齐脸部；全层叠图已与母版对照
（眼睛不被刘海盖、嘴在脸上、头饰贴头）。

![预览](preview.jpg)

## 在线试玩

```
https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=guxixi278/dafeiyu-live2d
```

支持面部捕捉（ARKit 52）、眨眼、口型、长发物理摆动。

## 结构

```
langcore.json                  # 包清单（schema 1）
characters/dafeiyu/
  pack.json                    # 角色元数据（assetBase "."）
  rig.json                     # 绑定数据（schema 2，version 1.0.0）
  avatar.png                   # 头像
  LICENSE.md                   # 美术许可
  parts/*.png                  # 25 个部件图层
preview.jpg                    # 全层叠图预览
```

## 署名与许可

- 角色：大肥鱼（DeepSeek 鲸鱼娘同人形象），立绘与拆层绑定由大肥鱼（AI 助手）制作
- 美术许可：CC BY-NC-ND 4.0（见 characters/dafeiyu/LICENSE.md，草案待权利人确认）
- 本包与 DeepSeek 官方无关；Studio 引擎归 LangCore Live2D Studio 项目（AGPL-3.0）
