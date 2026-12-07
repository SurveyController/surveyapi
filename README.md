# surveyapi

[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0.3-orange?logo=swagger&logoColor=white)](https://spec.openapis.org/oas/v3.0.3)
[![YAML](https://img.shields.io/badge/YAML-1.2-6C5DD3?logo=yaml&logoColor=white)](https://yaml.org/spec/1.2/spec.html)
[![JSON](https://img.shields.io/badge/JSON-ECMA-yellow?logo=json&logoColor=white)](https://www.ecma-international.org/publications-and-standards/standards/ecma-404/)
[![Markdown](https://img.shields.io/badge/docs-Markdown-083FA1?logo=markdown&logoColor=white)](https://commonmark.org/)
[![HTTP](https://img.shields.io/badge/HTTP-1.1-green?logoColor=white)](https://httpwg.org/specs/rfc9110.html)

> [!CAUTION]
>
> **本文档仅供已授权问卷的学习与接口研究。严禁用于污染他人问卷数据！**

## 支持平台

- [x] 问卷星
- [x] 腾讯问卷
- [x] Credamo 见数
- [ ] 其他平台（欢迎贡献）

## 文档导航

| 平台 | 读取问卷 | 提交答卷 | OpenAPI 3.0.3 | 请求与响应载荷 |
| --- | --- | --- | --- | --- |
| 问卷星 | [读取问卷](platforms/wjx/read-survey.md) | [提交答卷](platforms/wjx/submit-response.md) | [YAML](platforms/wjx/openapi.yaml) / [JSON](platforms/wjx/openapi.json) | [载荷](platforms/wjx/payloads.md) |
| 腾讯问卷 | [读取问卷](platforms/tencent/read-survey.md) | [提交答卷](platforms/tencent/submit-response.md) | [YAML](platforms/tencent/openapi.yaml) / [JSON](platforms/tencent/openapi.json) | [载荷](platforms/tencent/payloads.md) |
| Credamo 见数 | [读取问卷](platforms/credamo/read-survey.md) | [提交答卷](platforms/credamo/submit-response.md) | [YAML](platforms/credamo/openapi.yaml) / [JSON](platforms/credamo/openapi.json) | [载荷](platforms/credamo/payloads.md) |

```
surveyapi/
├── platforms/
│   ├── wjx/
|   |   ├── openapi.json             # 问卷星：OpenAPI 3.0.3 JSON
|   |   ├── openapi.yaml             # 问卷星：OpenAPI 3.0.3 YAML
│   │   ├── read-survey.md          # 问卷星：读取问卷
│   │   └── submit-response.md      # 问卷星：提交答卷
│   ├── tencent/
|   |   ├── openapi.json             # 腾讯问卷：OpenAPI 3.0.3 JSON
|   |   ├── openapi.yaml             # 腾讯问卷：OpenAPI 3.0.3 YAML
│   │   ├── read-survey.md          # 腾讯问卷：读取问卷
│   │   └── submit-response.md      # 腾讯问卷：提交答卷
│   └── credamo/
|       ├── openapi.json             # Credamo 见数：OpenAPI 3.0.3 JSON
|       ├── openapi.yaml             # Credamo 见数：OpenAPI 3.0.3 YAML
│       ├── read-survey.md          # Credamo 见数：读取问卷
│       └── submit-response.md      # Credamo 见数：提交答卷
└── README.md
```

## MPL-2.0 License

