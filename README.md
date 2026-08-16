# floatocr-assets（资产仓库）

本仓库只存放 FloatOcr 的发布资产清单（components.json）与版本说明；大体积 zip 作为 Release 附件托管，不进 git。

## 安全说明

- 私人令牌保存在本地 `.tokens.local`（已 git 忽略），**严禁提交或推送**。
- GitHub 仓库为公开仓库，任何入库的令牌都会泄露并失效。

## 资源包版本表（Release v1.0）

| 附件 | 内容 | 大小 |
|---|---|---|
| ocr_deps-v1.0.zip | OCR 依赖（rapidocr 1.4.4 + onnxruntime-directml 1.19.2 cp312 + opencv-headless 等） | 约 114MB |
| translate_deps-v1.0.zip | 翻译依赖（ctranslate2 4.5.0、sentencepiece 0.2.0、numpy、pyyaml） | 以打包为准 |
| lang-ja-v1.0.zip 等 ×6 | 日/韩/繁/拉丁/西里尔/阿识别包 | 各约 7–10MB |
| translate-*-fp16-v1.0.zip ×12 | 常规直接语对 Marian fp16 模型 | 各约 140MB |
| translate-m2m100-fp16-v1.0.zip | en-ja / en-ko 共用 M2M-100 418M fp16（Helsinki 对应小模型质量差） | 约 852MB |

嵌入式 Python 3.12.10 embed 直接引用 python.org 官方地址，不占用附件。

## components.json

本仓库根目录的 `components.json` 是组件下载清单的权威源（URL + SHA-256 + size + installPath，GitHub 主源 + Gitee 镜像）。主程序发版时复制回主仓库。
