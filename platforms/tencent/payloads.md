# 请求/响应载荷示例

以下示例根据本地 provider 请求与测试数据整理

## 读取答卷会话 (GET /api/v2/respondent/surveys/{survey_id}/session)

### 请求

```http
GET /api/v2/respondent/surveys/123/session?hash=hash&_=1710000000000 HTTP/1.1
Host: wj.qq.com
Accept: application/json, text/plain, */*
Origin: https://wj.qq.com
Referer: https://wj.qq.com/s2/123/hash/
User-Agent: Mozilla/5.0
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
```

### 响应头

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

### 响应体

```json
{
  "code": "OK",
  "data": {
    "answer_session_id": "sess"
  }
}
```

### 提交后复查请求

```http
GET /api/v2/respondent/surveys/123/session?hash=hash&_=1710000481000 HTTP/1.1
Host: wj.qq.com
Accept: application/json, text/plain, */*
Origin: https://wj.qq.com
Referer: https://wj.qq.com/s2/123/hash/
User-Agent: Mozilla/5.0
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
X-Answer-Session: sess
```

### 提交后复查响应体

```json
{
  "code": "OK",
  "data": {
    "answer_session_id": "sess",
    "answer_session": {
      "last_submitted_at": 11,
      "last_answer_id": 2
    }
  }
}
```

## 获取问卷元数据 (GET /api/v2/respondent/surveys/{survey_id}/meta)

### 请求

```http
GET /api/v2/respondent/surveys/123/meta?hash=hash&_=1710000000000&locale=zhs HTTP/1.1
Host: wj.qq.com
Accept: application/json, text/plain, */*
Origin: https://wj.qq.com
Referer: https://wj.qq.com/s2/123/hash/
User-Agent: Mozilla/5.0
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
```

### 响应头

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

### 响应体

3.0 版规则出现在元数据 `data.rule` 中，样例的题目和选项响应同时返回空的 `goto`、`refer` 和 `display`

| 字段 | 作用 |
| --- | --- |
| `model[].condition[].condition.subjects[]` | `题目ID::选项ID`，两个 ID 分别对照题目响应的 `id` 和 `options[].id` |
| `model[].condition[].condition.action` | 已观察到 `selectOn`，表示选中指定选项 |
| `model[].expects[]` | `BranchToAction` 的 `from` 和 `to` 为起止题目 ID，`ShowAction` 的 `objects` 为显示目标题 ID 列表 |

```json
{
  "code": "OK",
  "data": {
    "title": "腾讯问卷标题 - 腾讯问卷",
    "rule": "{\"model\":[{\"condition\":[{\"condition\":{\"subjects\":[\"q-1::o-2\"],\"action\":\"selectOn\",\"operator\":\"&&\"},\"operator\":\"&&\"}],\"expects\":[{\"action\":\"BranchToAction\",\"objects\":[],\"from\":\"q-1\",\"to\":\"q-4\"}],\"type\":\"ConditionStatement\"},{\"condition\":[{\"condition\":{\"subjects\":[\"q-2::o-1\"],\"action\":\"selectOn\",\"operator\":\"&&\"},\"operator\":\"&&\"}],\"expects\":[{\"action\":\"ShowAction\",\"objects\":[\"q-3\"]}],\"type\":\"ConditionStatement\"}],\"version\":\"3.0\"}"
  }
}
```

## 获取问卷题目 (GET /api/v2/respondent/surveys/{survey_id}/questions)

### 请求

```http
GET /api/v2/respondent/surveys/123/questions?hash=hash&_=1710000000000&locale=zhs HTTP/1.1
Host: wj.qq.com
Accept: application/json, text/plain, */*
Origin: https://wj.qq.com
Referer: https://wj.qq.com/s2/123/hash/
X-Answer-Session: sess
User-Agent: Mozilla/5.0
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
```

### 响应头

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

### 响应体

```json
{
  "code": "OK",
  "data": {
    "questions": [
      {
        "id": "q1",
        "page_id": "p1",
        "page": 1,
        "type": "radio",
        "title": "题目1",
        "required": true,
        "options": [
          {
            "id": "o1",
            "text": "A"
          },
          {
            "id": "o2",
            "text": "其他 {fillblank-1}"
          }
        ]
      },
      {
        "id": "q2",
        "page_id": "p1",
        "page": 1,
        "type": "matrix_radio",
        "title": "矩阵题",
        "options": [
          {
            "id": "o1",
            "text": "满意"
          },
          {
            "id": "o2",
            "text": "不满意"
          }
        ],
        "sub_titles": [
          {
            "id": "r1",
            "text": "行 1"
          },
          {
            "id": "r2",
            "text": "行 2"
          }
        ]
      },
      {
        "id": "q3",
        "page_id": "p1",
        "page": 1,
        "type": "chained_selects",
        "title": "联动题",
        "levels": ["一级", "二级"],
        "groups": [["l1", "甲", [["l11", "一"]]], ["l2", "乙", [["l21", "二"]]]]
      }
    ]
  }
}
```

### 带显示条件与跳题的响应体

```json
{
  "code": "OK",
  "data": {
    "questions": [
      {
        "id": "q-1",
        "type": "radio",
        "title": "分支选择",
        "page_id": "p-1",
        "options": [
          {
            "id": "o1",
            "text": "显示后续题",
            "display": {
              "targets": [
                "q-2"
              ]
            }
          },
          {
            "id": "o2",
            "text": "跳到第二页",
            "goto": {
              "page": "p-2"
            }
          }
        ]
      },
      {
        "id": "q-2",
        "type": "text",
        "title": "补充说明",
        "page_id": "p-1",
        "hidden": true,
        "refer": {
          "source": "q-1"
        }
      },
      {
        "id": "q-3",
        "type": "text",
        "title": "第二页问题",
        "page_id": "p-2"
      }
    ]
  }
}
```

## 提交答卷 (POST /api/v2/respondent/surveys/{survey_id}/answers)

### 请求

```http
POST /api/v2/respondent/surveys/123/answers?hash=hash&_=1710000480000&pv_uid=1f613b14-5f0b-4ae4-9f31-15962a871648 HTTP/1.1
Host: wj.qq.com
Accept: application/json, text/plain, */*
Origin: https://wj.qq.com
Referer: https://wj.qq.com/s2/123/hash/
Content-Type: application/json;charset=UTF-8
User-Agent: Mozilla/5.0
X-Answer-Session: sess
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8

{
  "survey_id": 123,
  "hash": "hash",
  "answer_survey": {
    "duration": 480,
    "ua": "Mozilla/5.0",
    "referrer": "",
    "uid": "063e867e-d7a2-49e3-8306-bfba9185b241",
    "sid": "2ea60519-d4cc-463e-8eb6-b6a2a2730263",
    "openid": "",
    "latitude": null,
    "longitude": null,
    "is_update": false,
    "locale": "zhs",
    "pages": [
      {
        "id": "p1",
        "questions": [
          {
            "id": "q1",
            "type": "radio",
            "blanks": [
              {
                "id": "fillblank-1",
                "value": "补充信息"
              }
            ],
            "options": [
              {
                "id": "o2",
                "text": "其他 {fillblank-1}",
                "checked": 1
              }
            ]
          },
          {
            "id": "q2",
            "type": "matrix_radio",
            "groups": [
              {"id": "r1", "options": [{"id": "o2", "text": "不满意", "checked": 1}]},
              {"id": "r2", "options": [{"id": "o1", "text": "满意", "checked": 1}]}
            ]
          },
          {"id": "q3", "type": "chained_selects", "id_list": ["l2", "l21"], "text_list": ["乙", "二"]},
          {"id": "q4", "type": "nps", "text": "0"},
          {"id": "q5", "type": "matrix_star", "groups": [{"id": "r1", "text": "5"}]}
        ]
      }
    ]
  }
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
  "code": "OK",
  "data": {
    "answer_hash": "hash-ok"
  }
}
```
