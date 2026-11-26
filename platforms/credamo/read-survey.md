# Credamo 见数 · 读取问卷

## `GET /v1/survey/noauth/detail/get/{shortUrl}`

获取免登录问卷详情及题目结构

### 路径参数

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `shortUrl` | string | 免登录问卷短码，链接末尾为下划线时换成 `ano` |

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
| `signature` | string | 详情请求的签名头 |

```http
Accept: application/json, text/plain, */*
Accept-Language: zh-CN,zh;q=0.9
User-Agent: Mozilla/5.0
Referer: https://www.credamo.com/answer.html#/s/demoano
unionId: ${UNION_ID}
nonce: ${NONCE}
timestamp: ${NOW_MS}
signature: ${SIGNATURE}
```

### 响应

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `success` | bool | false 表示失败 |
| `message / msg` | string | 失败说明 |
| `data` | object | 问卷详情，也可直接出现在响应顶层 |
| `data.surveyTitle` | string | 问卷标题 |
| `data.questions` | object[] | 题目列表 |
| `data.blocks[].blockElements` | object[] | 按块组织的题目，元素可直接为题目或包含 `question`、`qst`、`surveyQuestion` |
| `data.questions[].qstId` | int 或 string | 提交答卷时使用的题目 ID |
| `data.questions[].questionId` | int 或 string | 题目标识 |
| `data.questions[].qstNo` | int 或 string | 题号 |
| `data.questions[].qstTitle` | string | 题干 |
| `data.questions[].questionType` | int 或 string | 题型，例如 `2` 为选择题，`4` 为矩阵题 |
| `data.questions[].selector` | int 或 string | 选择方式，例如 `1` 为单选，`2` 为多选 |
| `data.questions[].choices` | object[] | 选项或矩阵行，包含 `choiceId` 和 `display` |
| `data.questions[].answers` | object[] | 矩阵列，包含 `answerId` 和 `display` |

```json
{
  "success": true,
  "data": {
    "surveyTitle": "Credamo 标题",
    "questions": [
      {
        "qstId": 101,
        "questionId": "q1",
        "qstNo": "Q1",
        "qstTitle": "正式题目",
        "questionType": 2,
        "selector": 1,
        "choices": [
          {"choiceId": 11, "display": "A"},
          {"choiceId": 12, "display": "其他"}
        ]
      },
      {
        "qstId": 102,
        "questionId": "q2",
        "qstNo": "Q2",
        "qstTitle": "多选题",
        "questionType": 2,
        "selector": 2,
        "choices": [
          {"choiceId": 21, "display": "A"},
          {"choiceId": 22, "display": "其他"}
        ]
      },
      {
        "qstId": 106,
        "questionId": "q6",
        "qstNo": "Q6",
        "qstTitle": "矩阵题",
        "questionType": 4,
        "choices": [
          {"choiceId": 61, "display": "行 1"},
          {"choiceId": 62, "display": "行 2"}
        ],
        "answers": [
          {"answerId": 71, "display": "满意"},
          {"answerId": 72, "display": "不满意"}
        ]
      }
    ]
  }
}
```

### curl 示例

```bash
curl --get "${SURVEY_ORIGIN:-https://www.credamo.com}/v1/survey/noauth/detail/get/${SHORT_URL}" \
  -H 'Accept: application/json, text/plain, */*' -H 'Accept-Language: zh-CN,zh;q=0.9' \
  -H "User-Agent: ${USER_AGENT:-Mozilla/5.0}" \
  -H "Referer: ${SURVEY_ORIGIN:-https://www.credamo.com}/answer.html#/s/${SHORT_URL}" \
  -H "unionId: ${UNION_ID}" -H "nonce: ${NONCE}" \
  -H "timestamp: ${NOW_MS}" -H "signature: ${SIGNATURE}"
```
