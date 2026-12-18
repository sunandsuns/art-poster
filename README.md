# art-poster

**从主题构图到分层精修的中文海报设计技能。** A Chinese-first Codex skill for art direction, poster composition and layered retouching.

适合从一组参考图开始设计、调整画风不统一的局部、保留旧版构图修改素材，也适用于有明确传播要求的活动海报。它提供工作方法。实际生成图片、编辑 PSD 和安装字体的能力取决于运行环境。

## 安装

在 Codex 中发送以下请求。

> 请用 skill-installer 从 https://github.com/sunandsuns/art-poster 安装仓库根目录的技能，名称为 art-poster。

也可以将仓库克隆到个人技能目录。若目标目录已存在，先核对本地定制内容，避免覆盖。

```sh
git clone https://github.com/sunandsuns/art-poster.git ~/.codex/skills/art-poster
```

在新会话中使用 `$art-poster`，也可直接提出海报设计请求。自动选择已开启，具体触发由客户端决定。

## 试一试

| 请求 | 查看什么 |
| --- | --- |
| 为夜间舞蹈节做两版无字艺术海报，用同一组颜色 | 两版有不同的构图逻辑，画内没有自拟标题 |
| 保留原摄影，只把新加的三张照片融进纸面 | 保留媒介与识别细节，统一纸白、暗部和边缘 |
| 用第一版背景，保留第三版题字，只修枝条转折 | 原位置和文字可编辑性得到保留，接点没有折角或旧层重影 |
| 做一张周末讲座海报，必须带日期、地址和报名方式 | 手机尺寸下仍能识读关键信息，资料缺失时不编造 |

## 内容

- [技能入口](SKILL.md) · 需求、构图、制作与交付
- [八个海报案例](references/poster-studies.md) · 作品出处、形式观察及可复用的练习
- [精修与验收](references/finishing.md) · 风格匹配、局部回退和导出检查
- [纸雕与本草](references/shanhe.md) · 一个中文文化题材的应用示例

## License

[MIT](LICENSE) applies to the original files in this repository. 参考作品、商标、字体和外链内容归各自权利人所有。仓库不包含第三方海报原图、字体或用户工程文件。
