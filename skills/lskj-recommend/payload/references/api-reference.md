# 潜在项目推荐接口参考

接口基地址：`https://gate.gov-bid.com/outer-gateway`。全部接口使用 UTF-8 JSON `POST`，API Key 放在查询参数 `key` 中。

成功响应通常同时满足 HTTP 成功、`code=200`、`subCode=0000000000`。拟在建搜索还可能返回 `state=1`。列表一般位于 `data.data`，总数为 `data.total`，是否还有下一页为 `data.hasNext`。

## 招中标搜索

接口：`/bid/searchProjectApi`

最小请求：

```json
{
  "startDate": "2026-07-27 00:00:00",
  "endDate": "2026-08-26 23:59:59",
  "pageId": 1,
  "pageNumber": 50,
  "searchType": 3,
  "keyword": "数据中心|服务器|存储设备",
  "excludeKW": "维修|招聘",
  "inCludeKW": "",
  "projectClassID": "1,4,8,28,29,30",
  "searchMode": 1,
  "areaCode": {
    "proviceCodeList": ["0"],
    "cityCodeList": [],
    "countyCodeList": []
  },
  "industryCode": {
    "firstCodeList": [],
    "secondCodeList": [],
    "thirdCodeList": []
  },
  "purchaseTypeID": "-100",
  "fileFlag": -1,
  "orderByType": 2
}
```

重要可选参数：

| 参数 | 用途 |
| --- | --- |
| `projectClassID` | 信息分类，常用：1公开招标、4采购意向、8重新招标、28竞争性谈判、29竞争性磋商、30单一来源 |
| `purchaseTypeID` | `0`其他、`1`服务、`2`工程、`3`货物；`-100`为全部 |
| `areaCode` | 省市区编码；全国使用 `proviceCodeList=["0"]` |
| `projectMoneyMin/Max` | 人民币元，只在用户明确金额范围时使用 |
| `partAName` | 指定采购人或甲方 |
| `partBName` | 指定中标人或乙方 |
| `companyName` | 企业角色不确定时使用 |
| `fileFlag` | `-1`不限、`0`无附件、`1`有附件 |
| `orderByType` | `1`搜索得分倒序、`2`发布时间倒序 |

候选字段：`id`、`title`、`publishTime`、`content`、`proviceCode`、`cityCode`、`countyCode`、`hasFile`、`projectMoney`、`projectClassID`、`purchaseTypeID`、`partANameList`、`partBNameList`。标题和内容可能含 HTML 高亮标签，展示时清理标签。

`pageNumber` 最大 50，`pageNumber=0` 只查总数。需要项目明细时从 `pageId=1`、`pageNumber=50` 开始；若 `data.hasNext=true`，保持其他条件不变并递增 `pageId`，直到 `data.hasNext=false`。合并每页 `data.data` 后再按 `id + publishTime` 去重。

## 招中标结构化详情

接口：`/bid/getZTBStructreDetail`

```json
{"id": 332023653, "publishTime": "2026-06-08 14:30:30"}
```

重点字段：`projectName`、`projectNumber`、`budgetMoney`、`bidMoney`、`siginUpStopDate`、`bidStartDate`、`bidStartAddress`、`partyAInfo`、`partyBInfo`、`agencyInfo`、`bidCompany`、`collectUrl`。

## 招中标正文与附件

- `/bid/getZTBProjectDetail`：请求体为 `{"id": ..., "publishTime": "..."}`。
- `/bid/getZTBProjectFiles`：请求体为 `{"projectId": ..., "publishTime": "..."}`。

正文用于核验采购范围、资格、技术要求和关键日期；附件只展示接口实际返回的名称与地址。

## 招中标采集源网址

接口：`/bid/getCollectUrl`

```json
{"id": 332023653, "publishTime": "2026-06-08 14:30:30"}
```

采集源网址读取 `returnValue`；若为空或调用失败，明确标注，不得根据标题猜网址。

## 拟在建搜索

接口：`/bid/searchNZJProjectApi`

```json
{
  "startDate": "2026-05-29 00:00:00",
  "endDate": "2026-08-26 23:59:59",
  "pageId": 1,
  "pageNumber": 50,
  "searchType": 3,
  "keyword": "数据中心|算力中心|服务器",
  "excludeKW": "招聘|培训",
  "inCludeKW": "",
  "searchMode": 1,
  "areaCode": {
    "proviceCodeList": ["0"],
    "cityCodeList": [],
    "countyCodeList": []
  }
}
```

候选字段：`id`、`title`、`summary`、`publishTime`、地区编码、`hasFile`。`pageNumber` 最大 50。全量查询同样从 `pageId=1` 开始，按 `hasNext` 连续递增页码，直到 `hasNext=false`。

## 拟在建详情与附件

接口：`/bid/getNZJProjectDetail`

```json
{"id": 11748734, "publishtime": "2026-06-07 17:07:32"}
```

注意详情参数为小写 `publishtime`。重点字段：`title`、`content`、`constructionCompany`、地区名称、`publishTime`、`projectFiles`。

拟在建附件接口为 `/bid/getNZJProjectFileList`：

```json
{
  "projectId": 183474014,
  "projectTypeID": 2,
  "publishTime": "2026-06-08 09:04:35"
}
```

附件参数使用 `publishTime`，`projectTypeID` 固定为 `2`。当前接口文档没有拟在建项目采集源网址接口。
