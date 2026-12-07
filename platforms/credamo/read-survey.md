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
| `data.surveyStatus` | int | 问卷状态，同一样卷开放时为 `2`，暂停后为 `1` |
| `data.questions` | object[] | 题目列表 |
| `data.blocks[].blockElements` | object[] | 按块组织的题目，元素可直接为题目或包含 `question`、`qst`、`surveyQuestion` |
| `data.questions[].qstId` | int 或 string | 提交答卷时使用的题目 ID |
| `data.questions[].questionId` | int 或 string | 题目标识 |
| `data.questions[].qstNo` | int 或 string | 显示题号，可重复 |
| `data.questions[].qstTitle` | string | 题干 |
| `data.questions[].questionType` | int 或 string | 题型，例如 `2` 为选择题，`4` 为矩阵题 |
| `data.questions[].selector` | int 或 string | 选择方式，例如 `1` 为单选，`2` 为多选 |
| `data.questions[].choices` | object[] | 选项或矩阵行，包含 `choiceId` 和 `display` |
| `data.questions[].answers` | object[] | 矩阵列，包含 `answerId` 和 `display` |

暂停样卷仍返回 HTTP 200、`success: true` 和完整题块，`surveycore-py` 根据详情的 `data.surveyStatus: 1` 结束解析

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

### 题块内的逻辑规则

| 真实样卷中的字段 | 类型 | 说明 |
| --- | --- | --- |
| `data.surveyName` | string | 问卷名称 |
| `blockElements[].qstNo` | string | 显示题号，可重复 |
| `blockElements[].questionId` | string | 跳转和显隐规则引用的题目 ID |
| `blockElements[].qstId` | int | 提交时使用的题目 ID |
| `blockElements[].sortNo` | int | 块内作答顺序 |
| `blockElements[].questionText` / `qstTip` | string | 题干和题目说明，题干可能含 HTML 图片 |
| `blockElements[].setting.isForceResponse` | bool | 是否必答 |
| `choices[].choiceNo` / `display` | int / string | 题内选项编号和显示内容，显示内容可能含 HTML 图片 |
| `choices[].extend.isTextEntry` | bool | 是否有选项附填 |
| `skipLogic[].choiceLocator` / `condition` | string / int | 选择题选项编号与比较方式，1 为选中，2 为未选中 |
| `skipLogic[].skipToDestination` | string | 目标 `questionId` 或结束标记，`ENDOFERROR` 表示拒收结束 |
| `displayLogic[].sourceQuestionId` / `choiceLocator` / `operator` | string / string / int | 来源题 ID、来源选项编号和判定方式，1 为选中，2 为未选中 |
| `displayLogic[].conjuction` | int | 多条条件在前端的连接方式，1 为且，其余为或 |

响应节选保留真实字段结构，示例 ID 已替换，前端到达显示条件时使用已作答的数据，尚未作答的来源题不会触发上述选项显隐条件


```json
{
  "success": true,
  "data": {
    "surveyName": "见数样卷",
    "surveyStatus": 2,
    "blocks": [
      {
        "blockElements": [
          {
            "qstId": 101,
            "questionId": "first000",
            "qstNo": "Q1",
            "sortNo": 1,
            "questionText": "示例<img src=\"https://example.com/title.png\">",
            "qstTip": "请选择一项",
            "questionType": 2,
            "selector": 1,
            "setting": {
              "isForceResponse": true
            },
            "choices": [
              {
                "choiceId": 11,
                "choiceNo": 1,
                "display": "A<img src=\"https://example.com/option.png\">"
              },
              {
                "choiceId": 12,
                "choiceNo": 2,
                "display": "其他",
                "extend": {
                  "isTextEntry": true,
                  "isForceResponse": true,
                  "setting": {
                    "isChoiceForce": true
                  }
                }
              }
            ],
            "skipLogic": [
              {
                "questionId": "first000",
                "condition": 1,
                "choiceLocator": "2",
                "skipToDestination": "last0000",
                "locator": "",
                "inputValue": "",
                "skipEndUrl": ""
              }
            ]
          },
          {
            "qstId": 102,
            "questionId": "show0000",
            "qstNo": "Q11",
            "sortNo": 2,
            "questionText": "条件显示的文本题",
            "questionType": 1,
            "displayLogic": [
              {
                "sourceQuestionId": "first000",
                "type": 1,
                "logicType": 1,
                "conjuction": 1,
                "operator": 1,
                "choiceLocator": "1",
                "questionIsInLoop": 0,
                "leftOperand": "",
                "rightOperand": ""
              }
            ]
          },
          {
            "qstId": 106,
            "questionId": "last0000",
            "qstNo": "Q11",
            "sortNo": 3,
            "questionText": "矩阵题",
            "questionType": 4,
            "choices": [
              {
                "choiceId": 61,
                "choiceNo": 1,
                "display": "行 1"
              }
            ],
            "answers": [
              {
                "answerId": 71,
                "display": "满意"
              }
            ]
          }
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
