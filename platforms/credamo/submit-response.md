# Credamo 见数 · 提交答卷

## `GET /v1/survey/answer/noauth/init/{shortUrl}`

初始化免登录答卷并获取保存所需的令牌

### 请求参数

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `shortUrl` | string | 路径参数，免登录问卷短码，短链接末尾的下划线换成 ano |
| `timeCode` | string | 本次答卷初始化和保存共用的标识 |
| `accountCode` | string | 固定为 CDM |
| `resolution` | string | 分辨率，例如 1920px*1080px |

### 请求头

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `Accept` | string | 接受 JSON |
| `Accept-Language` | string | 首选语言 |
| `User-Agent` | string | 浏览器 User-Agent 字符串 |
| `Referer` | string | 答题页地址 |
| `unionId` | string | 请求中的客户端标识 |
| `nonce` | string | 请求随机串 |
| `timestamp` | int | 本次 HTTP 请求的 Unix 毫秒时间戳 |
| `signature` | string | 初始化请求的签名头 |

```http
Accept: application/json, text/plain, */*
Accept-Language: zh-CN,zh;q=0.9
Referer: https://www.credamo.com/answer.html#/s/demoano
unionId: ${UNION_ID}
nonce: ${NONCE}
timestamp: ${NOW_MS}
signature: ${SIGNATURE}
User-Agent: Mozilla/5.0
```

### 响应

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `success` | bool | false 表示失败 |
| `code` | string | 业务错误码，暂停样卷的初始化请求返回 `"2010"` |
| `message` | string | 业务错误说明 |
| `data` | object | 初始化对象，也可直接出现在响应顶层 |
| `data.answerToken` | string | 保存答卷时使用的令牌 |
| `data.timestamp` | int 或 string | 初始化响应中的 Unix 毫秒时间戳 |

```json
{
  "success": true,
  "data": {
    "answerToken": "abc%2Bdef%2Fghi%3D",
    "timestamp": 1710000000000
  }
}
```

暂停样卷的初始化请求仍返回 HTTP 200

```json
{
  "success": false,
  "message": "亲，该问卷已暂停，请退出作答",
  "code": "2010"
}
```

### curl 示例

```bash
curl --get "${SURVEY_ORIGIN:-https://www.credamo.com}/v1/survey/answer/noauth/init/${SHORT_URL}" \
  -H "User-Agent: ${USER_AGENT:-Mozilla/5.0}" \
  --data-urlencode "timeCode=${TIME_CODE}" \
  --data-urlencode 'accountCode=CDM' --data-urlencode 'resolution=1920px*1080px' \
  -H 'Accept: application/json, text/plain, */*' -H 'Accept-Language: zh-CN,zh;q=0.9' \
  -H "Referer: ${SURVEY_ORIGIN:-https://www.credamo.com}/answer.html#/s/${SHORT_URL}" \
  -H "unionId: ${UNION_ID}" -H "nonce: ${NONCE}" \
  -H "timestamp: ${NOW_MS}" -H "signature: ${SIGNATURE}"
```

## `POST /v1/survey/answer/noauth/save`

使用本次初始化返回的令牌保存答卷

### 查询参数

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `timeCode` | string | 初始化请求中的 `timeCode` |
| `answerToken` | string | 初始化返回的令牌，保留原有百分号编码 |

### 请求头

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `Accept` | string | 接受 JSON |
| `Accept-Language` | string | 首选语言 |
| `User-Agent` | string | 浏览器 User-Agent 字符串 |
| `Referer` | string | 答题页地址 |
| `unionId` | string | 请求中的客户端标识 |
| `nonce` | string | 请求随机串 |
| `timestamp` | int | 本次 HTTP 请求的 Unix 毫秒时间戳 |
| `signature` | string | 与当前保存请求及本次初始化返回的 `answerToken` 对应 |
| `Origin` | string | 问卷站点源 |
| `Content-Type` | string | application/json |

```http
Accept: application/json, text/plain, */*
Accept-Language: zh-CN,zh;q=0.9
Referer: https://www.credamo.com/answer.html#/s/demoano
unionId: ${UNION_ID}
nonce: ${NONCE}
timestamp: ${NOW_MS}
signature: ${SIGNATURE}
Origin: https://www.credamo.com
Content-Type: application/json
User-Agent: Mozilla/5.0
```

### 请求体

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `shortUrl` | string | 免登录问卷短码 |
| `answerStartTime` | int | 作答开始日期及时间，Unix 毫秒时间戳 |
| `answerEndTime` | int | 作答结束日期及时间，Unix 毫秒时间戳，与 `answerStartTime` 的差为总作答时长 |
| `status` | int | 提交状态，固定为 1 |
| `resolution` | string | 分辨率 |
| `sourceDetail` | int | 答卷来源，示例值为 `1` |
| `answerQstList` | object[] | 题目答案列表，客户端只编码逻辑路径中实际作答的题目 |
| `answerQstList[].qstId` | int 或 string | 详情响应中的 `qstId`，跳转和显隐规则通过 `questionId` 关联 |
| `answerQstList[].answerTime` | int | 该题作答时长，单位为整数毫秒 |
| `answerQstList[].answerContent` | string | 填空内容 |
| `answerQstList[].questionType / answerQstList[].subSelector` | int | 部分选择题附带的题型与子类型 |
| `answerQstList[].answerQstChoice` | object | 单选或量表答案，每项含 choiceId 和 choiceContent |
| `answerQstList[].answerQstChoice.choiceId` | int 或 string | 选项 ID |
| `answerQstList[].answerQstChoice.choiceContent` | string | 选项附填文本 |
| `answerQstList[].answerQstChoiceList` | object[] | 多选答案或矩阵行答案 |
| `answerQstList[].answerQstChoiceList[].choiceId` | int 或 string | 选项或矩阵行 ID |
| `answerQstList[].answerQstChoiceList[].choiceContent` | string | 多选项附填文本 |
| `answerQstList[].answerQstChoiceList[].choiceAnswerList` | object[] | 当前矩阵行选中的列 |
| `answerQstList[].answerQstChoiceList[].choiceAnswerList[].answerId` | int 或 string | 矩阵列 ID |
| `answerQstList[].answerChoiceContent` | object[] | 排序结果 |
| `answerQstList[].answerChoiceContent[].choiceId` | int 或 string | 排序选项 ID |
| `answerQstList[].answerChoiceContent[].choiceContent` | int | 从 1 开始的名次 |

```json
{
  "answerStartTime": 1710000000000,
  "answerEndTime": 1710000070000,
  "status": 1,
  "shortUrl": "demoano",
  "resolution": "1920px*1080px",
  "sourceDetail": 1,
  "answerQstList": [
    {
      "qstId": 101,
      "answerTime": 70000,
      "answerContent": "",
      "answerQstChoice": {
        "choiceId": 11,
        "choiceContent": ""
      }
    }
  ]
}
```

上面的请求体示例对应 UTC+08:00 的 `2024-03-10 00:00:00` 至 `2024-03-10 00:01:10`，作答 70 秒。保存请求头 `timestamp` 表示 HTTP 请求时间

### 题型请求示例

请求体中的 `answerQstList` 字段，依次为单选附填、多选附填和矩阵答案

```json
{
  "answerQstList": [
    {
      "qstId": 101,
      "answerTime": 20000,
      "answerContent": "",
      "answerQstChoice": {"choiceId": 12, "choiceContent": "补充"}
    },
    {
      "qstId": 102,
      "answerTime": 20000,
      "answerContent": "",
      "answerQstChoiceList": [
        {"choiceId": 21, "choiceContent": ""},
        {"choiceId": 22, "choiceContent": "其他"}
      ]
    },
    {
      "qstId": 106,
      "answerTime": 30000,
      "answerContent": "",
      "answerQstChoiceList": [
        {"choiceId": 61, "choiceAnswerList": [{"answerId": 71}]},
        {"choiceId": 62, "choiceAnswerList": [{"answerId": 72}]}
      ]
    }
  ]
}
```

### 响应

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `success` | bool | false 表示失败 |
| `data.answerId` | int | 保存响应中的答卷 ID，见下方示例 |
| `message / msg` | string | 失败说明 |

```json
{
  "success": true,
  "data": {
    "answerId": 1
  }
}
```

### curl 示例

```bash
curl --request POST "${SURVEY_ORIGIN:-https://www.credamo.com}/v1/survey/answer/noauth/save" \
  -H "User-Agent: ${USER_AGENT:-Mozilla/5.0}" \
  --url-query "timeCode=${TIME_CODE}" \
  --url-query "+answerToken=${ANSWER_TOKEN}" \
  -H 'Accept: application/json, text/plain, */*' -H 'Accept-Language: zh-CN,zh;q=0.9' \
  -H "Referer: ${SURVEY_ORIGIN:-https://www.credamo.com}/answer.html#/s/${SHORT_URL}" \
  -H "unionId: ${UNION_ID}" -H "nonce: ${NONCE}" \
  -H "timestamp: ${NOW_MS}" -H "signature: ${SIGNATURE}" \
  -H "Origin: ${SURVEY_ORIGIN:-https://www.credamo.com}" -H 'Content-Type: application/json' \
  --data-binary @- <<JSON
{
  "answerStartTime": ${START_MS},
  "answerEndTime": ${END_MS},
  "status": 1,
  "shortUrl": "${SHORT_URL}",
  "resolution": "1920px*1080px",
  "sourceDetail": 1,
  "answerQstList": [
    {
      "qstId": "${QUESTION_ID}",
      "answerTime": ${DURATION_MS},
      "answerContent": "",
      "answerQstChoice": {
        "choiceId": "${CHOICE_ID}",
        "choiceContent": ""
      }
    }
  ]
}
JSON
```
