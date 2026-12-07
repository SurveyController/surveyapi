# 问卷星

## `GET /vm/{shortid}.aspx`

获取问卷页面，包含题目信息和必要的表单数据

### 路径参数

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `shortid` | string | 问卷短编号 |

### 请求头

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `User-Agent` | string | 浏览器标识 |
| `Accept` | string | 接受的内容类型 |
| `Accept-Language` | string | 语言偏好 |

```http
GET /vm/ei3sVrE.aspx HTTP/1.1
Host: v.wjx.cn
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/121.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
Connection: keep-alive
```

### 响应

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `Content-Type` | string | 响应类型，固定为 text/html; charset=utf-8 |
| `Set-Cookie` | string | 会话 Cookie，包含 ASPXANONYMOUS、jac{activityid} 等 |
| `Body` | HTML | 问卷页面 HTML，包含题目信息、sceneId 等 |

```json
{
  "status": 200,
  "content_type": "text/html; charset=utf-8",
  "content_length": 40665,
  "cookies": {
    "acw_tc": "2f61f27a17957083817405226ef32f316aa59000756f9a50f66145566c0ae3",
    ".ASPXANONYMOUS": "qUgYDlC03QEkAAAAY2VhYzgxN2UtYTdkNi00ZjkxLTgxNjgtNWFmYmIyNTEwODU5oS9Fu_FQ7_hAi2ULEEV4AoXz_FU1",
    "jac366296538": "22036452",
    "SERVERID": "c4b399ae928d1f610f814996e4778c43|1795708381|1795708381"
  }
}
```

### 作答渠道限制

HTML 内嵌脚本中的 `allowWeiXin=1` 表示该页面仅允许在微信中作答。实测非微信浏览器访问此类样卷仍返回 HTTP 200，响应体包含题目 HTML

见[微信专属样卷的响应片段](payloads.md#微信专属样卷的响应片段)

### 发放状态与预计开放时间

同一份样卷在正常发放、停止发放和等待定时开放时都返回 HTTP 200、`text/html; charset=utf-8`

| 响应字段 | 类型 | 实测含义 |
| --- | --- | --- |
| 内联脚本 `isRunning` | integer | 停止发放时为 0，正常发放及等待定时开放时为 1 |
| `divstarttime` 的 `left` 属性 | integer string | 定时开放响应中的剩余秒数，两次样本均为正整数 |
| 内联脚本 `nowTime` | string | 服务端生成响应时的北京时间，格式为 `YYYY-MM-DD HH:mm:ss` |

定时开放状态使用正数 `left` 识别。预计开放时间为 `nowTime + left 秒`。剩余时间以整秒给出，样卷计算得北京时间 2026-12-09 22:51:59，页面按分钟显示 22:52

见[发放状态响应样例](payloads.md#发放状态的响应片段)

### 样卷的题型与逻辑属性

| HTML 属性 | 含义 |
| --- | --- |
| `topic="2" relation="1,1"` | 第 1 题选择选项 1 时显示第 2 题，题号取 `topic`，选项值从 1 开始 |
| `hasjump="1"` 和选项上的 `jumpto="1"` | 选择该选项后跳至提交，后续题按题型写入跳过值 |
| `type="9" gapfill="1"` | 多项填空，样卷用三个 `input` 保存答案，各有一个可编辑的 `.textCont` |
| `type="2"` | 简答题，使用单个 `textarea` |
| `type="1"` 和 `input[verify="姓名"]` | 姓名题，使用单个文本输入，中文页面校验 2 到 15 个汉字或间隔号 |

见[样卷的 HTML 和本地提交载荷](payloads.md#题目关联与跳至提交样例)

### curl 示例

```bash
curl -v \
  -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36" \
  -H "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8" \
  -H "Accept-Language: zh-CN,zh;q=0.9,en;q=0.8" \
  "https://v.wjx.cn/vm/ei3sVrE.aspx"
```

## `GET /joinnew/setmenuselnew.aspx`

设置菜单选择，用于多题协联处理

### 查询参数

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `activityid` | string | 活动/问卷 ID |
| `ct` | integer | 类型码 |
| `pos` | integer | 位置参数 |

### 请求头

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `Referer` | string | 请求来源，应为问卷页面 URL |
| `Cookie` | string | 会话 Cookie |

```http
GET /joinnew/setmenuselnew.aspx?activityid=366296538&ct=5&pos=12 HTTP/1.1
Host: v.wjx.cn
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
Referer: https://v.wjx.cn/vm/ei3sVrE.aspx
Cookie: acw_tc=2f61f27a...; .ASPXANONYMOUS=qUgYD...; jac366296538=22036452
```

### 响应

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `status_code` | integer | HTTP 状态码 |
| `content_type` | string | 响应类型，通常为 text/html |

```json
{
  "status": 200,
  "content_type": "text/html; charset=utf-8",
  "content_length": 1124
}
```

### curl 示例

```bash
curl -v \
  -H "Referer: https://v.wjx.cn/vm/ei3sVrE.aspx" \
  -b "acw_tc=2f61f27a...;jac366296538=22036452" \
  "https://v.wjx.cn/joinnew/setmenuselnew.aspx?activityid=366296538&ct=5&pos=12"
```

## `POST /joinnew/processjq.ashx`

提交问卷响应

### 查询参数

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `shortid` | string | 问卷短编号 |
| `starttime` | string | 作答开始时间，不能早于问卷所有者最后一次编辑问卷的时间，格式为 `年/月/日 时:分:秒` |
| `cst` | integer | 与 `starttime` 对应的 Unix 毫秒时间戳 |
| `source` | string | 访问来源，直链访问、微信、手机访问 |
| `submittype` | integer | 提交类型，固定为 1 |
| `ktimes` | integer | 答题耗时（秒） |
| `rn` | number | 随机数 |
| `jcn` | string | 问卷短编号冗余 |
| `nw` | integer | 网络类型，固定为 1 |
| `jwt` | integer | JWT 标志 |
| `jpm` | integer | 性能指标 |
| `capt` | integer | 验证码标志 |
| `t` | integer | 时间戳（毫秒） |
| `jqnonce` | string | 随机数 UUID |
| `jqsign` | string | 签名，由 jqnonce 和 ktimes XOR 计算 |

### 请求头

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `Content-Type` | string | 固定为 application/x-www-form-urlencoded; charset=UTF-8 |
| `X-Requested-With` | string | 固定为 XMLHttpRequest |
| `Origin` | string | 请求来源 |
| `Referer` | string | 请求来源页面 |

### 请求体

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `submitdata` | string | 表单编码的答案串，格式为 `num$answer}num$answer}...`，跳至提交时仍包含后续题的跳过值 |
| `sceneId` | string | 场景 ID，从问卷页面提取 |

```http
POST /joinnew/processjq.ashx?shortid=ei3sVrE&starttime=2026%2F11%2F26+23%3A51%3A36&cst=1795708296000&source=%E7%9B%B4%E9%93%BE%E8%AE%BF%E9%97%AE&submittype=1&ktimes=83&rn=2026155724.5731237&jcn=ei3sVrE&nw=1&jwt=4&jpm=62&capt=2&t=1795708379935&jqnonce=80e19362-bfe6-4524-b530-3c3cdc4ea224&jqsign=%3B3f2%3A051.aef5.7617.a603.0%600%60g%607fb117 HTTP/1.1
Host: v.wjx.cn
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
X-Requested-With: XMLHttpRequest
Origin: https://v.wjx.cn
Referer: https://v.wjx.cn/vm/ei3sVrE.aspx
Cookie: acw_tc=2f61f27a...; SERVERID=c4b399ae...

submitdata=1%242%7D2%24-3%2C-3%2C-3%2C-3%2C-3%7D3%24-3%7D4%24%28%E8%B7%B3%E8%BF%87%29%7D5%241%7D6%241%211%2C2%212%7D7%242%7D8%242%7D9%241%7D10%241%7D11%24%7D12%24%E5%8D%8E%E5%8D%97%E5%9C%B0%E5%8C%BA%E2%80%90%E6%B9%96%E5%8D%97%E7%9C%81%E2%80%90%E6%A0%AA%E6%B4%B2%E5%B8%82%E2%80%90%E8%8A%A6%E6%B7%9E%E5%8C%BA&sceneId=q0hcfsca
```

### 答案数据格式

答案数据格式为 `num$answer}num$answer}...`，使用 URL 编码后作为 POST 请求体的一部分

题型对应的答案和跳过值见 [`submitdata` 编码](submit-response.md#submitdata-编码)

### 响应

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| `status_code` | integer | HTTP 状态码，业务结果由响应体给出 |
| `body` | string | 文本业务回执，完成页样例与前端验证分支见 [提交响应](submit-response.md#响应) |

```json
{
  "status": 200,
  "content_type": "text/plain; charset=utf-8",
  "body": "success"
}
```

### curl 示例

```bash
curl -X POST \
  -H "Content-Type: application/x-www-form-urlencoded; charset=UTF-8" \
  -H "X-Requested-With: XMLHttpRequest" \
  -H "Origin: https://v.wjx.cn" \
  -H "Referer: https://v.wjx.cn/vm/ei3sVrE.aspx" \
  -b "acw_tc=2f61f27a...;SERVERID=c4b399ae..." \
  -d "submitdata=1%242%7D2%24-3%2C-3%2C-3%2C-3%2C-3%7D3%24-3&sceneId=q0hcfsca" \
  "https://v.wjx.cn/joinnew/processjq.ashx?shortid=ei3sVrE&starttime=2026%2F11%2F26+23%3A51%3A36&cst=1795708296000&source=%E7%9B%B4%E9%93%BE%E8%AE%BF%E9%97%AE&submittype=1&ktimes=83&t=1795708379935&jqnonce=80e19362-bfe6-4524-b530-3c3cdc4ea224&jqsign=%3B3f2%3A051.aef5.7617.a603.0%600%60g%607fb117"
```
