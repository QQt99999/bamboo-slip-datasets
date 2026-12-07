# 简牍数据集归档（马王堆 / 天回 / 武威 / 张家山）

本仓库按**数据集版本**归档 Bamboo-slip（简牍）OCR 相关数据集。每个版本对应一个
**Release**，其中的附件即该版本的全部文件；文件名在 GitHub 上以英文/拼音命名，原始中文名见下表。

> 数据来源：百度 AI Studio（Bamboo-slip-datasets 各版本）。
> 说明：V1、V2 在 AI Studio 上当前**未公开**（私有），暂未归档；本仓库先收录 **V3** 与 **V3_split**。

## 版本一览

| 版本 | Release 下载页 | 文件数 |
| --- | --- | --- |
| V3 | [Releases/tag/V3](https://github.com/QQt99999/bamboo-slip-datasets/releases/tag/V3) | 12 |
| V3_split | [Releases/tag/V3_split](https://github.com/QQt99999/bamboo-slip-datasets/releases/tag/V3_split) | 6 |

## V3

| 内容 | 下载文件 | 原始文件名 | 大小 |
| --- | --- | --- | --- |
| 马王堆 单字 | [mawangdui_danzi_V3_1.7z](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3/mawangdui_danzi_V3_1.7z) | 马王堆-单字_V3_1.7z | 99.5 MB |
| 马王堆 整片爬取 | [mawangdui_zhengpian_V3_1.7z](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3/mawangdui_zhengpian_V3_1.7z) | 马王堆-整片爬取_V3_1.7z | 218.1 MB |
| 天回 单字 | [tianhui_danzi_V3_1.7z](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3/tianhui_danzi_V3_1.7z) | 天回-单字_V3_1.7z | 116.6 MB |
| 天回 整片爬取 | [tianhui_zhengpian_V3_1.7z](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3/tianhui_zhengpian_V3_1.7z) | 天回-整片爬取_V3_1.7z | 279.7 MB |
| 武威 单字 | [wuwei_danzi_V3_1.7z](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3/wuwei_danzi_V3_1.7z) | 武威_单字_V3_1.7z | 16.5 MB |
| 武威 整片 | [wuwei_zhengpian_V3_1.7z](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3/wuwei_zhengpian_V3_1.7z) | 武威_整片_V3_1.7z | 25.1 MB |
| 张家山 单字 | [zhangjiashan_danzi_V3_1.7z](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3/zhangjiashan_danzi_V3_1.7z) | 张家山_单字_V3_1.7z | 33.9 MB |
| 张家山 整片 | [zhangjiashan_zhengpian_V3_1.7z](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3/zhangjiashan_zhengpian_V3_1.7z) | 张家山-整片_V3_1.7z | 73.2 MB |
| 元数据 | [README.md](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3/README.md) | README.md | 约 1 KB |
| 元数据 | [ChangeLog.txt](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3/ChangeLog.txt) | Change Log.txt | <1 KB |
| 元数据 | [dataset_infos.json](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3/dataset_infos.json) | dataset_infos.json | <1 KB |
| 元数据 | [gitattributes.txt](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3/gitattributes.txt) | .gitattributes | 约 3.6 KB |

## V3_split

| 内容 | 下载文件 | 原始文件名 | 大小 |
| --- | --- | --- | --- |
| 训练集 | [train.zip](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3_split/train.zip) | train.zip | 272.9 MB |
| 验证集 | [val.zip](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3_split/val.zip) | val.zip | 36.8 MB |
| 测试集 | [test.zip](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3_split/test.zip) | test.zip | 61.4 MB |
| 划分索引 | [dataset_split.json](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3_split/dataset_split.json) | dataset_split.json | 4.0 MB |
| 划分报告 | [split_report.txt](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3_split/split_report.txt) | split_report.txt | 约 6 KB |
| 划分说明 | [shuoming.txt](https://github.com/QQt99999/bamboo-slip-datasets/releases/download/V3_split/shuoming.txt) | 数据集划分说明.txt | 约 2 KB |

## 解压说明

- **V3**：分主体打包为 `.7z`。使用 7-Zip / Bandizip / `py7zr` 解压，例如：
  ```bash
  pip install py7zr
  python -c "import py7zr; py7zr.SevenZipFile('mawangdui_danzi_V3_1.7z').extractall('mawangdui_danzi')"
  ```
- **V3_split**：`train.zip` / `val.zip` / `test.zip` 为标准 zip，直接解压即可；`dataset_split.json` 为每条样本的划分索引，`split_report.txt` 与《数据集划分说明.txt》为划分统计与说明。

## 来源链接

- V1：https://aistudio.baidu.com/dataset/detail/394570/intro （未公开）
- V2：https://aistudio.baidu.com/dataset/detail/399801/intro （未公开）
- V3：https://aistudio.baidu.com/dataset/detail/403871/file
- V3_split：https://aistudio.baidu.com/dataset/detail/405114/file
