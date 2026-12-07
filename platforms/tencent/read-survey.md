# 腾讯问卷 · 读取问卷

## `GET /api/v2/respondent/surveys/{survey_id}/session`

读取初始会话，或在提交后查询同一会话的最近一次答卷

### 请求参数

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `survey_id` | int | 路径参数，问卷 ID |
| `hash` | string | 链接中的问卷标识 |
| `_` | int | 请求时间戳，毫秒 |

### 请求头

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `Accept` | string | 接受 JSON |
| `Accept-Language` | string | 首选语言 |
| `User-Agent` | string | 客户端标识 |
| `Origin` | string | 腾讯问卷源地址 |
| `Referer` | string | 由问卷 ID 和链接标识组成的问卷页地址 |
| `X-Answer-Session` | string | 首次读取时省略，提交后复查时带入首次响应的 `data.answer_session_id` |

```http
Accept: application/json, text/plain, */*
Origin: https://wj.qq.com
Referer: https://wj.qq.com/s2/123/hash/
X-Answer-Session: sess
User-Agent: Mozilla/5.0
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
```

### 响应

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `code` | string | 业务状态码，成功响应示例为 `OK` |
| `data.answer_session_id` | string | 可缺省，存在时用于后续题目读取、提交和状态复查 |
| `data.answer_session.last_submitted_at` | int | 最近一次提交时间，复查时与提交前的值比较 |
| `data.answer_session.last_answer_id` | int | 最近一次答卷 ID，复查时与提交前的值比较 |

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

### curl 示例

```bash
curl --get "https://wj.qq.com/api/v2/respondent/surveys/${SURVEY_ID}/session" \
  -H "User-Agent: ${USER_AGENT:-Mozilla/5.0}" \
  -H 'Accept-Language: zh-CN,zh;q=0.9,en;q=0.8' \
  --data-urlencode "hash=${SURVEY_HASH}" \
  --data-urlencode "_=${NOW_MS}" \
  -H 'Accept: application/json, text/plain, */*' -H 'Origin: https://wj.qq.com' \
  -H "Referer: https://wj.qq.com/s2/${SURVEY_ID}/${SURVEY_HASH}/" \
  -H "X-Answer-Session: ${ANSWER_SESSION_ID:-}"
```

## `GET /api/v2/respondent/surveys/{survey_id}/meta`

获取问卷元数据

### 请求参数

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `survey_id` | int | 路径参数，问卷 ID |
| `hash` | string | 链接中的问卷标识 |
| `_` | int | 请求时间戳，毫秒 |
| `locale` | string | 语言代码，例如 zhs、zht、zh 或 en |

### 请求头

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `Accept` | string | 接受 JSON |
| `Accept-Language` | string | 首选语言 |
| `User-Agent` | string | 客户端标识 |
| `Origin` | string | 腾讯问卷源地址 |
| `Referer` | string | 由问卷 ID 和链接标识组成的问卷页地址 |

```http
Accept: application/json, text/plain, */*
Origin: https://wj.qq.com
Referer: https://wj.qq.com/s2/123/hash/
User-Agent: Mozilla/5.0
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
```

### 响应

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `code` | string | 业务状态码，成功响应示例为 `OK` |
| `data.title` | string | 问卷标题 |
| `data.rule` | string | 问卷逻辑的 JSON 字符串 |
| `data.status` | int | 问卷状态，同一样卷开放和定时未开放时均为 `2`，停止收集后为 `3` |
| `data.started_on` | int | 开始时间，Unix 秒时间戳 |
| `data.finished_on` | int | 结束时间，Unix 秒时间戳，未设置结束时间的样卷返回 `0` |
| `data.answer_by_schedule` | bool | 定时未开放的样卷返回 `false` |

停止收集的样卷仍返回 HTTP 200 和外层 `code: "OK"`，`surveycore-py` 根据元数据的 `data.status: 3` 结束解析

定时未开放由题目接口的 `data.code: 20001` 标识，开放时间取自元数据的 `data.started_on`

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
    "status": 2,
    "title": "腾讯问卷标题 - 腾讯问卷",
    "rule": "{\"model\":[{\"condition\":[{\"condition\":{\"subjects\":[\"q-1::o-2\"],\"action\":\"selectOn\",\"operator\":\"&&\"},\"operator\":\"&&\"}],\"expects\":[{\"action\":\"BranchToAction\",\"objects\":[],\"from\":\"q-1\",\"to\":\"q-4\"}],\"type\":\"ConditionStatement\"},{\"condition\":[{\"condition\":{\"subjects\":[\"q-2::o-1\"],\"action\":\"selectOn\",\"operator\":\"&&\"},\"operator\":\"&&\"}],\"expects\":[{\"action\":\"ShowAction\",\"objects\":[\"q-3\"]}],\"type\":\"ConditionStatement\"}],\"version\":\"3.0\"}"
  }
}
```

### curl 示例

```bash
curl --get "https://wj.qq.com/api/v2/respondent/surveys/${SURVEY_ID}/meta" \
  -H "User-Agent: ${USER_AGENT:-Mozilla/5.0}" \
  -H 'Accept-Language: zh-CN,zh;q=0.9,en;q=0.8' \
  --data-urlencode "hash=${SURVEY_HASH}" \
  --data-urlencode "_=${NOW_MS}" \
  --data-urlencode "locale=${LOCALE:-zhs}" \
  -H 'Accept: application/json, text/plain, */*' -H 'Origin: https://wj.qq.com' \
  -H "Referer: https://wj.qq.com/s2/${SURVEY_ID}/${SURVEY_HASH}/"
```

## `GET /api/v2/respondent/surveys/{survey_id}/questions`

获取问卷题目及其选项标识

### 请求参数

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `survey_id` | int | 路径参数，问卷 ID |
| `hash` | string | 链接中的问卷标识 |
| `_` | int | 请求时间戳，毫秒 |
| `locale` | string | 语言代码，例如 zhs、zht、zh 或 en |

### 请求头

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `Accept` | string | 接受 JSON |
| `Accept-Language` | string | 首选语言 |
| `User-Agent` | string | 客户端标识 |
| `Origin` | string | 腾讯问卷源地址 |
| `Referer` | string | 由问卷 ID 和链接标识组成的问卷页地址 |
| `X-Answer-Session` | string | 已有答卷会话的 ID |

```http
Accept: application/json, text/plain, */*
Origin: https://wj.qq.com
Referer: https://wj.qq.com/s2/123/hash/
X-Answer-Session: sess
User-Agent: Mozilla/5.0
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
```

### 响应

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `code` | string | 业务状态码，成功响应示例为 `OK` |
| `data.code` | int | 题目读取状态，同一样卷开放时为 `0`，定时未开放时为 `20001`，停止收集后为 `4` |
| `data.questions` | object[] | 题目列表，定时未开放和停止收集的样卷均返回空数组 |
| `data.questions[].id` | string | 题目 ID |
| `data.questions[].page_id` | string | 页面 ID |
| `data.questions[].page` | int | 页码 |
| `data.questions[].type` | string | 题型，例如 radio、checkbox、text 或 matrix_radio |
| `data.questions[].title` | string | 题干 |
| `data.questions[].description` | string | 题目说明 |
| `data.questions[].required` | bool | 是否必答 |
| `data.questions[].options` | object[] | 选项，每项可含 id 和 text |
| `data.questions[].sub_titles` | object[] | 矩阵行，每项可含 id 和 text |
| `data.questions[].star_begin_num` | int | 评分起始值 |
| `data.questions[].star_num` | int | 评分档数 |
| `data.questions[].revert_sort` | bool | 是否反向显示评分档位 |
| `data.questions[].levels` | string[] | 联动题各级标题 |
| `data.questions[].groups` | array[] | 联动题选项树，节点形如 `[选项ID, 选项文本]` 或 `[选项ID, 选项文本, 子节点数组]` |
| `data.questions[].min_length` | int | 多选下限 |
| `data.questions[].max_length` | int | 多选上限 |
| `data.questions[].goto` | string / int / object | 题目的跳转目标 |
| `data.questions[].options[].goto` | string / int / object | 选中该选项后的跳转目标 |
| `data.questions[].options[].display` | string / array / object | 选中该选项后显示的题目 |
| `data.questions[].refer` | string / array / object | 显示条件引用的题目 |
| `data.questions[].hidden` | bool / string / int | 题目显示依赖标记 |

```json
{
  "code": "OK",
  "data": {
    "code": 0,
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
          {"id": "o1", "text": "满意"},
          {"id": "o2", "text": "不满意"}
        ],
        "sub_titles": [
          {"id": "r1", "text": "行 1"},
          {"id": "r2", "text": "行 2"}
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

### curl 示例

```bash
curl --get "https://wj.qq.com/api/v2/respondent/surveys/${SURVEY_ID}/questions" \
  -H "User-Agent: ${USER_AGENT:-Mozilla/5.0}" \
  -H 'Accept-Language: zh-CN,zh;q=0.9,en;q=0.8' \
  --data-urlencode "hash=${SURVEY_HASH}" \
  --data-urlencode "_=${NOW_MS}" \
  --data-urlencode "locale=${LOCALE:-zhs}" \
  -H 'Accept: application/json, text/plain, */*' -H 'Origin: https://wj.qq.com' \
  -H "Referer: https://wj.qq.com/s2/${SURVEY_ID}/${SURVEY_HASH}/" \
  -H "X-Answer-Session: ${ANSWER_SESSION_ID:-}"
```
