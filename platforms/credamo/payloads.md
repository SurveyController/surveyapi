# 请求/响应载荷示例

以下示例根据本地 provider 请求与测试数据整理

## 获取问卷详情 (GET /v1/survey/noauth/detail/get/{shortUrl})

### 请求

```http
GET /v1/survey/noauth/detail/get/demoano HTTP/1.1
Host: www.credamo.com
Accept: application/json, text/plain, */*
Accept-Language: zh-CN,zh;q=0.9
User-Agent: Mozilla/5.0
Referer: https://www.credamo.com/answer.html#/s/demoano
unionId: ${UNION_ID}
nonce: ${NONCE}
timestamp: ${NOW_MS}
signature: ${SIGNATURE}
```

### 响应头

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

### 响应体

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
          {
            "choiceId": 11,
            "display": "A"
          },
          {
            "choiceId": 12,
            "display": "其他"
          }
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
          {
            "choiceId": 21,
            "display": "A"
          },
          {
            "choiceId": 22,
            "display": "其他"
          }
        ]
      },
      {
        "qstId": 106,
        "questionId": "q6",
        "qstNo": "Q6",
        "qstTitle": "矩阵题",
        "questionType": 4,
        "choices": [
          {
            "choiceId": 61,
            "display": "行 1"
          },
          {
            "choiceId": 62,
            "display": "行 2"
          }
        ],
        "answers": [
          {
            "answerId": 71,
            "display": "满意"
          },
          {
            "answerId": 72,
            "display": "不满意"
          }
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

### 样卷暂停后的详情响应

HTTP 200 响应节选，`success` 仍为 `true`，原响应保留题块和题目

```json
{
  "success": true,
  "data": {
    "surveyStatus": 1
  }
}
```

## 初始化答卷 (GET /v1/survey/answer/noauth/init/{shortUrl})

### 请求

```http
GET /v1/survey/answer/noauth/init/demoano?timeCode=a41d011c264c49ef9c8bb2d8eeb030f9&accountCode=CDM&resolution=1920px%2A1080px HTTP/1.1
Host: www.credamo.com
Accept: application/json, text/plain, */*
Accept-Language: zh-CN,zh;q=0.9
Referer: https://www.credamo.com/answer.html#/s/demoano
unionId: ${UNION_ID}
nonce: ${NONCE}
timestamp: ${NOW_MS}
signature: ${SIGNATURE}
User-Agent: Mozilla/5.0
```

### 响应头

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

### 响应体

```json
{
  "success": true,
  "data": {
    "answerToken": "abc%2Bdef%2Fghi%3D",
    "timestamp": 1710000000000
  }
}
```

### 样卷暂停后的初始化响应

HTTP 200 响应，业务失败码 `code` 是字符串

```json
{
  "success": false,
  "message": "亲，该问卷已暂停，请退出作答",
  "code": "2010"
}
```

## 保存答卷 (POST /v1/survey/answer/noauth/save)

### 请求

```http
POST /v1/survey/answer/noauth/save?timeCode=a41d011c264c49ef9c8bb2d8eeb030f9&answerToken=abc%2Bdef%2Fghi%3D HTTP/1.1
Host: www.credamo.com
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
      "answerTime": 20000,
      "answerContent": "",
      "answerQstChoice": {
        "choiceId": 12,
        "choiceContent": "补充"
      }
    },
    {
      "qstId": 102,
      "answerTime": 20000,
      "answerContent": "",
      "answerQstChoiceList": [
        {
          "choiceId": 21,
          "choiceContent": ""
        },
        {
          "choiceId": 22,
          "choiceContent": "其他"
        }
      ]
    },
    {
      "qstId": 106,
      "answerTime": 30000,
      "answerContent": "",
      "answerQstChoiceList": [
        {
          "choiceId": 61,
          "choiceAnswerList": [
            {
              "answerId": 71
            }
          ]
        },
        {
          "choiceId": 62,
          "choiceAnswerList": [
            {
              "answerId": 72
            }
          ]
        }
      ]
    }
  ]
}
```

### 响应头

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

### 响应体

```json
{
  "success": true,
  "data": {
    "answerId": 1
  }
}
```

### 时间与编码

- `answerStartTime` 和 `answerEndTime` 为 Unix 毫秒时间戳，示例对应 UTC+08:00 的 2024-03-10 00:00:00 至 00:01:10

- `answerToken` 保留初始化响应中的百分号编码
