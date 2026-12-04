# rvc-mobile 上游源码（19becc0）

本仓库收录 [riorgord/rvc-mobile](https://github.com/riorgord/rvc-mobile) 在提交
`19becc0c3a94c790721fdbb723efd8f7d52ce89e`（2026-09-28）时的源代码文件，
原样存放在 `rvc-mobile/` 目录下，未做任何修改。

上游项目包含来自 [GlassMic](https://github.com/Xposed-Modules-Repo/io.mo.glassmic) 的代码。
原有的版权声明与许可文件均保留：

- `rvc-mobile/LICENSE`：GPL-3.0（根目录 `LICENSE` 为其副本）
- `rvc-mobile/NOTICE`：GlassMic 版权声明
- `rvc-mobile/THIRD_PARTY_NOTICES.md`、`rvc-mobile/model-builder/LICENSES/`：第三方许可

## 不能直接构建运行

本仓库只包含上游源代码，不含模型和二进制，不能直接构建运行。以下上游文件未收录：

- `android/app/src/main/jniLibs/`：预编译的 .so 库（onnxruntime、QNN、libgsv_qnn 等）
- `android/app/src/main/assets/`：`rvc_module.zip`（含 `rvc_relay` 二进制）和 `testdata/` 数据文件
- `android/gradle/wrapper/gradle-wrapper.jar`

## 许可

GPL-3.0，见 `LICENSE`。

## 联系 · Contact

问题和建议请提 [Issue](https://github.com/Link2theWorld/rvc-mobile-upstream/issues)，也欢迎 Pull Request；其他事情请发邮件到 [i@fand.dev](mailto:i@fand.dev)。

Questions and suggestions: open an [issue](https://github.com/Link2theWorld/rvc-mobile-upstream/issues); pull requests are welcome. Anything else: [i@fand.dev](mailto:i@fand.dev).
