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
