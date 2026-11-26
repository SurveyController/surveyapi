# 腾讯问卷 · 提交答卷

## `POST /api/v2/respondent/surveys/{survey_id}/answers`

提交答卷。题目按页面分组，标识取自提交前的 [题目响应](read-survey.md#get-apiv2respondentsurveyssurvey_idquestions)

### 请求参数

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `survey_id` | int | 路径参数，问卷 ID |
| `hash` | string | 链接中的问卷标识 |
| `_` | int | 请求时间戳，毫秒 |
| `pv_uid` | string | 本次请求的 UUID |

### 请求头

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `Accept` | string | 接受 JSON |
| `Accept-Language` | string | 首选语言 |
| `User-Agent` | string | 浏览器 User-Agent 字符串，示例与请求体 `answer_survey.ua` 一致 |
| `Origin` | string | 腾讯问卷源地址 |
| `Referer` | string | 由问卷 ID 和链接标识组成的问卷页地址 |
| `X-Answer-Session` | string | 从 `/session` 取得答卷会话 ID，响应缺省时省略 |
| `Content-Type` | string | JSON 请求体 |

```http
Accept: application/json, text/plain, */*
Origin: https://wj.qq.com
Referer: https://wj.qq.com/s2/123/hash/
Content-Type: application/json;charset=UTF-8
User-Agent: Mozilla/5.0
X-Answer-Session: sess
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
```

### 请求体

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `survey_id` | int | 问卷 ID |
| `hash` | string | 链接中的问卷标识 |
| `answer_survey` | object | 答卷 |
| `answer_survey.duration` | int | 作答时长，单位为整数秒 |
| `answer_survey.ua` | string | 浏览器 User-Agent 字符串，示例与 HTTP 请求头一致 |
| `answer_survey.referrer` | string | 来源地址，可为空 |
| `answer_survey.uid` | string | 用户标识，UUID |
| `answer_survey.sid` | string | 会话标识，UUID |
| `answer_survey.openid` | string | OpenID，可为空 |
| `answer_survey.latitude` | number 或 null | 纬度 |
| `answer_survey.longitude` | number 或 null | 经度 |
| `answer_survey.is_update` | bool | 是否更新答卷 |
| `answer_survey.locale` | string | 语言代码，例如 `zhs` |
| `answer_survey.pages` | object[] | 按页面组织的答案 |
| `answer_survey.pages[].id` | string | 页面 ID |
| `answer_survey.pages[].questions` | object[] | 该页的答案 |
| `answer_survey.pages[].questions[].id` | string | 题目 ID 或组合答案 ID，评分和矩阵的组成见下表 |
| `answer_survey.pages[].questions[].type` | string | 题型 |
| `answer_survey.pages[].questions[].text` | string | 填空内容 |
| `answer_survey.pages[].questions[].answer` | string | 评分值或矩阵行选中值 |
| `answer_survey.pages[].questions[].blanks` | object[] | 选项填空，每项含 id 和 text |
| `answer_survey.pages[].questions[].options` | object[] | 选择题选项，每项含 id、text 和 checked，checked 为 0 或 1 |

```json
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
            "blanks": [],
            "options": [
              {
                "id": "o1",
                "text": "A",
                "checked": 1
              }
            ]
          }
        ]
      }
    ]
  }
}
```

### 题型字段

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `填空` | object | 使用 `id`、`type` 和 `text`，多段文本用换行连接 |
| `选择` | object | 使用 `options` 保存各选项状态，选项附填放入 `blanks` |
| `评分` | object | 星级和 NPS 的 `id` 为 `{题目ID}-{分值}`，`answer` 为分值字符串 |
| `矩阵单选` | object[] | 逐行提交，`id` 为 `{题目ID}_{行ID}_{选项ID}`，缺少行 ID 时为 `{题目ID}_{选项ID}`，`answer` 为 `on` |
| `矩阵星级` | object[] | 逐行提交，`id` 为 `{题目ID}-{行ID}-{分值}`，缺少行 ID 时为 `{题目ID}-{分值}`，`answer` 为 `on` |

### 题型请求示例

请求体 `answer_survey.pages[]` 中的一页，单选附填使用 `fillblank-1`，矩阵单选的两行分别选择 `o2` 和 `o1`

```json
{
  "id": "p1",
  "questions": [
    {
      "id": "q1",
      "type": "radio",
      "blanks": [{"id": "fillblank-1", "text": "补充信息"}],
      "options": [
        {"id": "o1", "text": "A", "checked": 0},
        {"id": "o2", "text": "其他 {fillblank-1}", "checked": 1}
      ]
    },
    {"id": "q2_r1_o2", "type": "matrix_radio", "answer": "on"},
    {"id": "q2_r2_o1", "type": "matrix_radio", "answer": "on"}
  ]
}
```

### 响应

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `code` | string | 业务状态码，成功响应示例为 `OK` |
| `data.answer_hash` | string | 提交响应中的答卷标识 |
| `message / msg` | string | 失败说明 |

```json
{
  "code": "OK",
  "data": {
    "answer_hash": "hash-ok"
  }
}
```

提交后的答卷 ID 与最近一次提交时间可在 [会话响应](read-survey.md#get-apiv2respondentsurveyssurvey_idsession) 中读取

### curl 示例

```bash
curl --request POST "https://wj.qq.com/api/v2/respondent/surveys/${SURVEY_ID}/answers" \
  -H 'Accept-Language: zh-CN,zh;q=0.9,en;q=0.8' \
  --url-query "hash=${SURVEY_HASH}" \
  --url-query "_=${NOW_MS}" \
  --url-query "pv_uid=${PV_UID}" \
  -H 'Accept: application/json, text/plain, */*' -H 'Origin: https://wj.qq.com' \
  -H "Referer: https://wj.qq.com/s2/${SURVEY_ID}/${SURVEY_HASH}/" \
  -H "X-Answer-Session: ${ANSWER_SESSION_ID:-}" \
  -H "User-Agent: ${USER_AGENT:-Mozilla/5.0}" \
  -H 'Content-Type: application/json;charset=UTF-8' \
  --data-binary @- <<JSON
{
  "survey_id": ${SURVEY_ID},
  "hash": "${SURVEY_HASH}",
  "answer_survey": {
    "duration": ${DURATION},
    "ua": "${USER_AGENT:-Mozilla/5.0}",
    "referrer": "",
    "uid": "${UID_VALUE}",
    "sid": "${SID_VALUE}",
    "openid": "",
    "latitude": null,
    "longitude": null,
    "is_update": false,
    "locale": "zhs",
    "pages": [
      {
        "id": "${PAGE_ID}",
        "questions": [
          {
            "id": "${QUESTION_ID}",
            "type": "radio",
            "blanks": [],
            "options": [
              {
                "id": "${OPTION_ID}",
                "text": "A",
                "checked": 1
              }
            ]
          }
        ]
      }
    ]
  }
}
JSON
```
