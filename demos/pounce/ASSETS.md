# Pounce 品牌与角色美术

自 v0.5.1 起，Pounce 自有程序代码与相应技术文档采用 [MIT + No Claude 1.0](LICENSE)（LicenseRef-MITNC-1.0）。Pounce 品牌标识、标志和各个角色的具体美术形象保留权利，不属于代码许可的授权范围。代码许可不表示项目对衍生产品的认可。

## 如何使用

- 可以运行和测试 Pounce，并在应用和本地示例中按原有用途查看角色。需要在其他产品、网站或宣传物中使用 Pounce 的标志、角色形象或相关美术时，请先取得权利人的许可。也可以在代码许可范围内制作自己的角色和视觉素材。
- 源代码和算法包括动作求解、骨架插值、毛皮渲染、交互逻辑与网页组件。代码许可覆盖这些实现，包括 `fur.cpp` 中的程序实现。保留的美术权利针对具体视觉形象。编译为 WebAssembly 不会改变代码的许可。
- 授权范围按内容区分。应用名和项目名可以用于如实介绍项目。再发布代码时请保留版权、许可声明及第 2 节的限制。v0.5.0 及更早版本的代码保留其原有 MIT 许可。

## 随附文件

| 内容 | 桌面、网站及嵌入包中的位置 |
| --- | --- |
| 品牌标志、图标与角色美术 | `assets/`，由此生成的应用图标，`docs/images/` 的角色演示图和动画，`media/pounce*.svg`、`media/kit-*.png`、`media/poster-*.png`，网页角色头像、造型与渲染画面 |
| 程序与导出数据 | 绘制器 `media/pounce.wasm` 和 `media/yarn.wasm` 可从 `web/native/` 重建。骨架采样 `media/motion.bin` 由桌面动作求解器导出 |
| 配套资源 | `foley/` 的声音、毛线球、光标、纸胶带和逗猫棒由本项目单独制作。程序许可不单独授予这些非代码素材的再分发权 |
| 第三方组件 | 字体、库及运行时遵循各自许可。完整仓库见 `THIRD_PARTY.md`。独立包见随附的 `fonts/`、`notices/` 或 `licenses/` |

网站源码的资源在 `web/public/` 下，独立组件在 `pounce/` 下。独立 ZIP 没有桌面源码目录。

## English summary

The project's own software and associated technical documentation are licensed under MIT + No Claude 1.0 (LicenseRef-MITNC-1.0) starting with v0.5.1. Earlier versions retain their original MIT terms. Rights in the Pounce branding, logo and specific character artwork are reserved. The code license does not grant rights to reuse the brand or character art in other products, websites or promotional materials. Use your own artwork or obtain permission. Third-party components retain their respective licenses.

## 非官方非商业二创 / Unofficial fan work

网页中的小黑及嘿咻源自木头创作的《罗小黑战记》。角色与原作权利归原权利人，Pounce 的代码许可不授予这些角色的美术使用权。本项目与原作方无官方合作关系。互动灵感来自 Bitan Paul 的 Cat Cursor（https://www.catcursor.space/）。

Xiaohei and Heyxi are an unofficial, noncommercial fan interpretation of characters from The Legend of Hei by MTJJ. Rights to the original characters remain with their respective owners and are excluded from the software license. Interaction inspired by Bitan Paul’s Cat Cursor.
