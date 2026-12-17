# 拾存 · 致谢与第三方软件声明

[返回拾存主页](README.md) · [下载第三方许可和版本清单](third-party-notices.zip)

下方包内路径以解压后的目录为准。资料对应 Windows 版拾存 1.0（2026.12.17.3）。

感谢为拾存提供基础代码、工具和研究资料的作者、维护者与贡献者。下文区分了直接使用的组件、上游引用和设计参考。各项目保留其版权和适用的许可条款，项目名称用于说明来源。

## 基础代码

- **[wechatauto-replica](https://github.com/fanyuantaier/wechatauto-replica/tree/v1.2.7.0)**。拾存基于该项目的部分模块开发，修改了本地收录和媒体处理等相关代码，并在发行时转换了部分文件。对照版本为 [1.2.7.0](https://pypi.org/project/wechatauto-replica/1.2.7.0/)。参见 Apache License 2.0（包内 `third-party/Apache-2.0.txt`） 和 文件变更说明（包内 `UPSTREAM-CHANGES.md`）。
- **[Agent WeChat](https://github.com/thisnick/agent-wechat)**。原生组件使用 wechat-protocol、wechat-media 和 wechat-platform 2.2.0，其中 wechat-protocol 采用本地修改版。Copyright (c) 2026 Nick Yu and contributors. 详见 MIT 许可及原生依赖原文（包内 `third-party/Rust-dependencies.txt`） 和 上游 NOTICE（包内 `third-party/wechat-protocol/NOTICE`）。

## 上游引用与语音处理

- [Citizen Lab](https://github.com/citizenlab/wechat-security-report) 的测试资料由 wechat-protocol 的 NOTICE 列明。Copyright (c) 2025 Mona Wang. MIT 许可（包内 `third-party/wechat-protocol/fixtures/LICENSE-CITIZENLAB`）。
- 同一份 NOTICE 说明上游采用了 [kn007/silk-v3-decoder](https://github.com/kn007/silk-v3-decoder/tree/507be6bca8ce1fb977a061481f1d79e8c610e309) 中的 SILK SDK。感谢 Karl Chen 和 Skype Limited。请分别参阅 项目 MIT 许可（包内 `third-party/wechat-protocol/vendor/silk/LICENSE-MIT`） 和 SDK 版权与免责声明（包内 `third-party/wechat-protocol/vendor/silk/LICENSE-SDK`）。
- [pysilk-mod](https://github.com/DCZYewen/Python-Silk-Module) 随附的许可（包内 `third-party/pysilk-mod/LICENSE`）还列出了 DCZYewen、Pybind Development Team、[ploverlake/silk](https://github.com/ploverlake/silk) 的 Russell、[KonataDev/libSilkCodec](https://github.com/KonataDev/libSilkCodec) 的 Konata Project。

## 运行环境与媒体处理

感谢 [Python](https://www.python.org/)、[PyWinRT](https://github.com/pywinrt/pywinrt)、[OpenSSL](https://openssl-library.org/)、[SQLite](https://sqlite.org/)、[NumPy](https://numpy.org/)、[Pillow](https://python-pillow.org/)、[pi-heif / Pillow-Heif](https://github.com/bigcat88/pillow_heif)、[OpenCV](https://opencv.org/)、[FFmpeg](https://ffmpeg.org/)、[imageio-ffmpeg](https://github.com/imageio/imageio-ffmpeg)、[Zstandard](https://github.com/meta/zstd) 和其他依赖的贡献者。

This software is based in part on the work of the Independent JPEG Group.

This software is based in part on the work of the [FreeType Team](https://freetype.org/). See the FreeType License and copyright notices（包内 `third-party/pillow/licenses/LICENSE`）.

This software includes code from [XZ Utils](https://tukaani.org/xz/).

许可包中的 DEPENDENCIES.md 列出依赖版本和许可，MEDIA-SOURCES.md 说明媒体库与替换方式。RUST-SUPPLEMENT.md 补充 19 项依赖的上游声明，含其他平台和构建依赖。

## 设计与开发参考

界面设计与交互评审参考了 [Interface Design](https://github.com/Dammyjay93/interface-design)、[Impeccable](https://github.com/pbakaus/impeccable)、[UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) 和 [Web Design Guidelines](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines)。感谢这些工具的作者和贡献者。
