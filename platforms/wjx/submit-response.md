# 问卷星 · 提交答卷

## `POST /joinnew/processjq.ashx`

提交表单答卷。普通问卷使用 v.wjx.cn，考试链接使用 ks.wjx.com

### 查询参数

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `shortid` | string | 问卷短码 |
| `starttime` | string | 本地作答开始时间，格式为 `年/月/日 时:分:秒` |
| `cst` | int | 与 `starttime` 对应的 Unix 毫秒时间戳 |
| `source` | string | 访问来源，例如直链访问 |
| `submittype` | int | 固定为 1 |
| `ktimes` | int | 作答时长，单位为整数秒 |
| `rn` | number | 随请求变化的数值 |
| `jcn` | string | 问卷短码，示例与 `shortid` 相同 |
| `nw` | int | 固定为 1 |
| `jwt` | int | 固定为 4 |
| `jpm` | int | 固定为 62 |
| `capt` | int | 固定为 2 |
| `t` | int | 提交时间戳，毫秒 |
| `jqnonce` | string | 请求随机串 |
| `jqsign` | string | 本次请求签名 |
| `wxfs` | int | 微信访问字段 |
| `access_token` | string | 微信访问字段 |
| `openid` | string | 微信访问字段 |
| `unionId` | string | 微信访问字段 |
| `wxappid` | string | 微信应用 ID |
| `iwx` | int | 微信访问标记 |

```text
starttime=2024%2F3%2F10%200%3A0%3A0&cst=1710000000000&ktimes=70&t=1710000070000
```

示例的 `starttime` 采用 UTC+08:00，与 `cst` 表示同一时刻，距 `t` 为 70 秒

### 请求头

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `User-Agent` | string | 浏览器 User-Agent 字符串 |
| `Accept` | string | 接受文本回执 |
| `Accept-Language` | string | 首选语言 |
| `Content-Type` | string | URL 编码表单 |
| `Origin` | string | 提交接口的源地址 |
| `Referer` | string | 原问卷链接 |
| `X-Requested-With` | string | 固定为 XMLHttpRequest |

```http
Accept: text/plain, */*; q=0.01
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Origin: https://v.wjx.cn
Referer: https://v.wjx.cn/vm/sample.aspx
X-Requested-With: XMLHttpRequest
User-Agent: Mozilla/5.0
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
```

### 请求体

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `submitdata` | string | 答案串，题号和答案用 `$` 分隔，题目项之间用 `}` 分隔 |
| `sceneId` | string | 问卷页面的场景 ID |

```text
submitdata=1%241%7D2%24%E6%BB%A1%E6%84%8F&sceneId=q0hcfsca
```

### `submitdata` 编码

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `选择 / 下拉` | string | 序号从 1 开始，多项用 `\|` 分隔，附填文本示例 `2^其他` |
| `填空` | string | 多空用 `^` 分隔，多级下拉使用选项路径值，例如 `华南地区‐湖南省` |
| `矩阵` | string | 行列从 1 开始，格式如 `1!2,2!1` |
| `排序 / 滑块` | string | 排序按作答顺序拼接序号，例如 `3,1,2`，滑块直接写数值 |
| `跳题占位` | string | 普通选择题用 `-3`，文本类用 `(跳过)`，矩阵和排序保留行数或选项数，例如 `1!-3,2!-3` 或 `-3,-3` |
| `空答案` | string | 保留题号和分隔符，例如 `2$` |
| `文本保留字符` | string | 依次将 `$ } ^ \| ! <` 替换为 `ξ ｝ ˆ ¦ ！ ＜` |

### 跳题请求示例

第 1、5 题作答，第 2 题排序、第 3 题量表、第 4 题填空被跳过，第 6 题保留空值

```text
submitdata=1%242%7D2%24-3%2C-3%2C-3%7D3%24-3%7D4%24%28%E8%B7%B3%E8%BF%87%29%7D5%241%7C2%7D6%24&sceneId=q0hcfsca
```

### 响应

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `响应体` | string | 文本回执，下方依次为完成页、安全校验、按题号返回的拒绝示例 |

```text
10〒/wjx/join/complete.aspx
```

```text
需要安全校验，请重新提交
```

```text
false〒2〒第 2 题不能为空
```

### curl 示例

```bash
curl --request POST "https://${WJX_HOST:-v.wjx.cn}/joinnew/processjq.ashx" \
  -H "User-Agent: ${USER_AGENT:-Mozilla/5.0}" \
  -H 'Accept-Language: zh-CN,zh;q=0.9,en;q=0.8' \
  --url-query "shortid=${SHORTID}" \
  --url-query "starttime=${START_TIME}" \
  --url-query "cst=${START_MS}" \
  --url-query 'source=直链访问' \
  --url-query 'submittype=1' \
  --url-query "ktimes=${DURATION}" \
  --url-query "rn=${RN}" \
  --url-query "jcn=${SHORTID}" \
  --url-query 'nw=1' --url-query 'jwt=4' --url-query 'jpm=62' --url-query 'capt=2' \
  --url-query "t=${SUBMIT_MS}" \
  --url-query "jqnonce=${JQNONCE}" \
  --url-query "jqsign=${JQSIGN}" \
  -H "Origin: https://${WJX_HOST:-v.wjx.cn}" \
  -H "Referer: ${SURVEY_URL}" \
  -H 'X-Requested-With: XMLHttpRequest' \
  -H 'Accept: text/plain, */*; q=0.01' \
  -H 'Content-Type: application/x-www-form-urlencoded; charset=UTF-8' \
  --data-urlencode "submitdata=${SUBMIT_DATA}" \
  --data-urlencode "sceneId=${SCENE_ID}"
```
