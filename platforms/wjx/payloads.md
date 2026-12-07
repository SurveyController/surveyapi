# 真实请求/响应载荷

## 获取问卷页面 (GET /vm/{shortid}.aspx)

### 请求

```http
GET /vm/ei3sVrE.aspx HTTP/1.1
Host: v.wjx.cn
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/121.0.0.0 Safari/537.36
Accept-Encoding: gzip, deflate
Connection: keep-alive
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
```

### 响应头

```
HTTP/1.1 200 OK
Date: Thu, 26 Nov 2026 15:53:01 GMT
Content-Type: text/html; charset=utf-8
Content-Length: 40665
Connection: keep-alive
Set-Cookie: acw_tc=2f61f27a17957083817405226ef32f316aa59000756f9a50f66145566c0ae3;path=/;HttpOnly;Max-Age=1800
Set-Cookie: .ASPXANONYMOUS=qUgYDlC03QEkAAAAY2VhYzgxN2UtYTdkNi00ZjkxLTgxNjgtNWFmYmIyNTEwODU5oS9Fu_FQ7_hAi2ULEEV4AoXz_FU1; expires=Thu, 04-Feb-2027 02:33:01 GMT; path=/; HttpOnly
Set-Cookie: jac366296538=22036452; expires=Thu, 26-Nov-2026 17:53:01 GMT; path=/
Set-Cookie: SERVERID=c4b399ae928d1f610f814996e4778c43|1795708381|1795708381;Path=/
Cache-Control: private
Content-Encoding: gzip
Vary: Accept-Encoding
```

### 微信专属样卷的响应片段

另一份样卷的页面由非微信浏览器请求，返回 HTTP 200 和包含题目的 HTML。响应的内嵌脚本包含以下作答渠道标记

```js
var allowWeiXin=1;
```

此处的 1 表示该页面仅允许在微信中作答

### 发放状态的响应片段

相同的 `GET /vm/ei3sVrE.aspx` 在三种状态下均返回 HTTP 200，响应类型均为 `text/html; charset=utf-8`。以下片段只保留状态和时间字段

正常发放，2026-12-04 08:00:47 UTC

```html
<script>var isRunning=1;</script>
```

停止发放，2026-12-07 14:47:26 UTC

```html
<script>var isRunning=0;</script>
```

等待定时开放，2026-12-07 14:53:06 UTC

```html
<script>var nowTime = "2026-12-07 22:53:06";</script>
<div id='divstarttime' left='172733'></div>
<script>var isRunning=1;</script>
```

2026-12-07 14:54:03 UTC 再次采集得到 `nowTime="2026-12-07 22:54:03"` 和 `left="172676"`。两次相加均得到北京时间 2026-12-09 22:51:59，页面显示的开放时间为 22:52

## 设置菜单选择 (GET /joinnew/setmenuselnew.aspx)

### 请求

```http
GET /joinnew/setmenuselnew.aspx?activityid=366296538&ct=5&pos=12 HTTP/1.1
Host: v.wjx.cn
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
Accept-Encoding: gzip, deflate
Connection: keep-alive
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
Referer: https://v.wjx.cn/vm/ei3sVrE.aspx
Cookie: acw_tc=2f61f27a17957083817405226ef32f316aa59000756f9a50f66145566c0ae3; .ASPXANONYMOUS=qUgYDlC03QEkAAAAY2VhYzgxN2UtYTdkNi00ZjkxLTgxNjgtNWFmYmIyNTEwODU5oS9Fu_FQ7_hAi2ULEEV4AoXz_FU1; jac366296538=22036452; SERVERID=c4b399ae928d1f610f814996e4778c43|1795708381|1795708381
```

### 响应头

```
HTTP/1.1 200 OK
Date: Thu, 26 Nov 2026 15:53:01 GMT
Content-Type: text/html; charset=utf-8
Content-Length: 1124
Connection: keep-alive
Cache-Control: private
Content-Encoding: gzip
Vary: Accept-Encoding
Set-Cookie: SERVERID=c4b399ae928d1f610f814996e4778c43|1795708381|1795708381;Path=/
```

## 提交问卷 (POST /joinnew/processjq.ashx)

### 请求

```http
POST /joinnew/processjq.ashx?shortid=ei3sVrE&starttime=2026%2F11%2F26+23%3A51%3A36&cst=1795708296000&source=%E7%9B%B4%E9%93%BE%E8%AE%BF%E9%97%AE&submittype=1&ktimes=83&rn=2026155724.5731237&jcn=ei3sVrE&nw=1&jwt=4&jpm=62&capt=2&t=1795708379935&jqnonce=80e19362-bfe6-4524-b530-3c3cdc4ea224&jqsign=%3B3f2%3A051.aef5.7617.a603.0%600%60g%607fb117 HTTP/1.1
Host: v.wjx.cn
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
Accept-Encoding: gzip, deflate
Connection: keep-alive
Accept: text/plain, */*; q=0.01
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
Referer: https://v.wjx.cn/vm/ei3sVrE.aspx
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Origin: https://v.wjx.cn
X-Requested-With: XMLHttpRequest
Cookie: acw_tc=2f61f27a17957083817405226ef32f316aa59000756f9a50f66145566c0ae3; .ASPXANONYMOUS=qUgYDlC03QEkAAAAY2VhYzgxN2UtYTdkNi00ZjkxLTgxNjgtNWFmYmIyNTEwODU5oS9Fu_FQ7_hAi2ULEEV4AoXz_FU1; jac366296538=34659554; SERVERID=c4b399ae928d1f610f814996e4778c43|1795708382|1795708381
Content-Length: 323

submitdata=1%242%7D2%24-3%2C-3%2C-3%2C-3%2C-3%7D3%24-3%7D4%24%28%E8%B7%B3%E8%BF%87%29%7D5%241%7D6%241%211%2C2%212%7D7%242%7D8%242%7D9%241%7D10%241%7D11%24%7D12%24%E5%8D%8E%E5%8D%97%E5%9C%B0%E5%8C%BA%E2%80%90%E6%B9%96%E5%8D%97%E7%9C%81%E2%80%90%E6%A0%AA%E6%B4%B2%E5%B8%82%E2%80%90%E8%8A%A6%E6%B7%9E%E5%8C%BA&sceneId=q0hcfsca
```

### 请求体解析（URL 解码后）

```
submitdata=1$2}2$-3,-3,-3,-3,-3}3$-3}4$(跳过)}5$1}6$1!1,2!2}7$2}8$2}9$1}10$1}11$}12$华南地区-湖南省-株洲市-芦淞区
sceneId=q0hcfsca
```

#### 答案详解

| 题号 | 答案 | 说明 |
| --- | --- | --- |
| 1 | 2 | 单选，选项 2 |
| 2 | -3,-3,-3,-3,-3 | 多选，5 个选项全跳过 |
| 3 | -3 | 题型 3 跳过 |
| 4 | (跳过) | 文本题跳过标记 |
| 5 | 1 | 单选题，选项 1 |
| 6 | 1!1,2!2 | 矩阵题，行 1 选列 1，行 2 选列 2 |
| 7 | 2 | 单选题 |
| 8 | 2 | 单选题 |
| 9 | 1 | 单选题 |
| 10 | 1 | 单选题 |
| 11 | 空值 | 保留 `11$` |
| 12 | 华南地区-湖南省-株洲市-芦淞区 | 地区选择题（填充项） |

### 响应头

```
HTTP/1.1 200 OK
Date: Thu, 26 Nov 2026 15:53:02 GMT
Content-Type: text/plain; charset=utf-8
Content-Length: 270
Connection: keep-alive
Cache-Control: private
Content-Encoding: gzip
Vary: Accept-Encoding
Set-Cookie: LastActivityJoin=366296538,128385598333; expires=Thu, 26-Nov-2026 16:23:02 GMT; path=/
Set-Cookie: SERVERID=c4b399ae928d1f610f814996e4778c43|1795708382|1795708381;Path=/
```

### 响应体

```
success
```

### 实测验证回执

2026 年 12 月 4 日，CI 样卷 `ei3sVrE` 在同一客户端会话顺序提交，前 4 次返回代码 `10`，第 5 次返回代码 `7`

相关响应头

```http
HTTP/1.1 200 OK
Date: Fri, 04 Dec 2026 09:27:47 GMT
Content-Type: text/plain; charset=utf-8
Content-Encoding: gzip
Content-Length: 194
Cache-Control: private
Vary: Accept-Encoding
```

完整解压正文为 UTF-8，共 43 字节，末尾无换行

```text
7〒需要安全校验，请重新提交！
```

## 题目关联与跳至提交样例

2026 年 12 月 2 日从样卷 `ei3sVrE` 的读取响应中摘录相关属性

| 题号 | HTML 特征 |
| --- | --- |
| 2 | `relation="1,1"`，第二个选项有 `value="2" jumpto="1"` |
| 12 | `type="9" gapfill="1" relation="0"`，隐藏且无输入 |
| 14 | `type="9" gapfill="1"`，输入 `q14_1`、`q14_2`、`q14_3` |
| 15 | `type="2"`，输入为 `textarea#q15` |
| 16 | `type="1"`，输入为 `input#q16`，带 `verify="姓名"` |

### 选择第 2 题选项 2，跳至提交

加载上面的读取响应后，由 `SurveyClient` 通过 `httpx.MockTransport` 采集本地请求体，响应由测试返回

```text
submitdata=1%241%5E%E7%A4%BA%E4%BE%8B%7D2%242%7D3%24-3%2C-3%2C-3%2C-3%2C-3%7D4%24-3%7D5%24%28%E8%B7%B3%E8%BF%87%29%7D6%24-3%7D7%241%21-3%2C2%21-3%7D8%24-3%7D9%24-3%7D10%24-3%7D11%24-3%7D12%24%7D13%24%28%E8%B7%B3%E8%BF%87%29%7D14%24%28%E8%B7%B3%E8%BF%87%29%5E%28%E8%B7%B3%E8%BF%87%29%5E%28%E8%B7%B3%E8%BF%87%29%7D15%24%28%E8%B7%B3%E8%BF%87%29%7D16%24%28%E8%B7%B3%E8%BF%87%29&sceneId=q0hcfsca
```

表单解码后的 `submitdata`

```text
1$1^示例}2$2}3$-3,-3,-3,-3,-3}4$-3}5$(跳过)}6$-3}7$1!-3,2!-3}8$-3}9$-3}10$-3}11$-3}12$}13$(跳过)}14$(跳过)^(跳过)^(跳过)}15$(跳过)}16$(跳过)
```

### 选择第 2 题选项 1，继续作答

同一次本地验证中，第 14 到 16 题的 `submitdata` 片段

```text
14$张三^28^13800000000}15$简答内容}16$李四
```

第 1 题选择选项 2 时，第 2 题隐藏，其片段为 `2$-3`。第 12 题在三条路径中均为 `12$`

## 关键参数说明

### jqsign 签名生成

jqsign 由 jqnonce 和 ktimes 进行 XOR 运算生成：

```python
def _build_jqsign(jqnonce: str, ktimes: int) -> str:
    t_value = 1 if int(ktimes or 0) % 10 == 0 else int(ktimes or 0) % 10
    return "".join(chr(ord(ch) ^ t_value) for ch in jqnonce)
```

例，ktimes=83，83 % 10 = 3，所以 t_value = 3

### 时间戳说明

- `starttime`，作答开始时间，不能早于问卷所有者最后一次编辑问卷的时间
- `cst`，与 `starttime` 对应的 Unix 毫秒时间戳，surveycore-py 使用 UTC+08:00 将同一时刻格式化为 `年/月/日 时:分:秒`
- `t`，当前时间戳（毫秒）
- `ktimes`，答题耗时（秒）= (t - cst) / 1000

### Cookie 管理

| Cookie 名 | 说明 | 生命周期 |
| --- | --- | --- |
| `acw_tc` | 阿里云 WAF Cookie | 30 分钟 |
| `.ASPXANONYMOUS` | ASP.NET 匿名用户标识 | 会话 |
| `jac{activityid}` | 活动特定 Cookie | 2 小时 |
| `SERVERID` | 服务器负载均衡标识 | 会话 |
| `LastActivityJoin` | 最近参与活动记录 | 30 分钟 |
