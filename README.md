# LibreTV 双源合集

订阅里有 41 个点播接口和 2 个直播播放列表。

## 固定订阅地址

```text
https://raw.githubusercontent.com/haojun19980728-prog/libretv-source-list/main/libretv-sources.json
```

在 LibreTV 的「设置 → 数据源 → 数据源订阅」中粘贴上述地址，点击「添加并同步」。看到「41 个点播源、2 个直播源」即表示配置导入完成。该文件为 LibreTV-SourceList 格式，不是「配置导入导出」中的整机备份文件。

这个链接指向同一个文件。后续更新仓库中的 `libretv-sources.json` 后，在 App 中重新同步即可，无需更换订阅地址。此仓库没有定时抓取上游的任务，不会自动跟随上游变化。

## 来源与版本

2026-12-01 新增优质、麒麟两个点播源，并更新了暴风和非凡备用接口。原始快照整理于 2026-10-15。

- [ljfbin2/tv-sources](https://github.com/ljfbin2/tv-sources)，提交 `747e102e5ef36726fc78ba33ccd73b1d4b21b97d`
- [ximishan/LibreTV-api-source](https://github.com/ximishan/LibreTV-api-source)，提交 `bc9d43b08da0b22e01c67264b323ebf1930a1b97`
- [erxuw196/libretv-sources](https://github.com/erxuw196/libretv-sources/blob/56a71739c1d844f17c3987fa75b8d8cce7817ee9/libretv-sources.json) 提供优质、麒麟和暴风的新地址。
- [smallmain/moontv-aggr-config](https://github.com/smallmain/moontv-aggr-config/blob/328553c0bb12390cd6f9901e410cc670ba564f3e/full.json) 提供非凡备用地址。

四个更新的接口均已抽查搜片、详情和首个视频分片。其余地址沿用原订阅，部分接口可能暂时无法访问。

本仓库保存接口地址配置，不存储媒体文件。第三方服务及内容的权利归其权利人所有；公开接口或开源配置不代表取得内容使用授权。请仅使用获得许可的服务与内容。
