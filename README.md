# 简牍（竹简）数据集 · 按版本归档

来源：百度飞桨 AI Studio（作者 `zhuyuting` / 昵称「别碰我的小熊」）。

大文件（`.7z` / `.zip`，单文件可达数百 MB）以 **GitHub Release 资产** 的形式按版本存放，规避单文件 100MB 的普通 Git 限制；每个版本对应一个 Release tag。

## 版本一览

| 版本 | 原始数据集链接 | 归档位置 |
|------|----------------|----------|
| **V3** | https://aistudio.baidu.com/dataset/detail/403871/file | [Release · V3](../../releases/tag/V3) |
| **V3_split** | https://aistudio.baidu.com/dataset/detail/405114/file | [Release · V3_split](../../releases/tag/V3_split) |
| V1 | https://aistudio.baidu.com/dataset/detail/394570/intro | 暂未归档（AI Studio 私密数据集，需所有者授权后下载） |
| V2 | https://aistudio.baidu.com/dataset/detail/399801/intro | 暂未归档（同上） |

## V3 内容（Release `V3`）

- 天回-单字_V3_1.7z
- 天回-整片爬取_V3_1.7z
- 张家山-整片_V3_1.7z
- 张家山_单字_V3_1.7z
- 武威_单字_V3_1.7z
- 武威_整片_V3_1.7z
- 马王堆-单字_V3_1.7z
- 马王堆-整片爬取_V3_1.7z
- README.md / Change Log.txt / dataset_infos.json / .gitattributes

## V3_split 内容（Release `V3_split`）

- train.zip / val.zip / test.zip
- dataset_split.json / split_report.txt / 数据集划分说明.txt
- README.md / dataset_infos.json / .gitattributes

## 下载示例

```bash
# 使用 GitHub CLI
gh release download V3 -R QQt99999/bamboo-slip-datasets -D ./V3
gh release download V3_split -R QQt99999/bamboo-slip-datasets -D ./V3_split
```