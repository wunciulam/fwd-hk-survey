# 香港身份规划测评 H5

## 本地预览

```bash
python3 -m http.server 8787
```

打开：

```text
http://127.0.0.1:8787/h5/index.html
```

## 已复刻逻辑

- 基础路径：办理原因、年龄、学历、合资格大学、年薪。
- 高才 B/C：学历不是大专及以下，且本科院校命中合资格大学名单。
- 高才 A：年薪为 250 万及以上。
- 优才评估：按原页面 7 个维度计分，分数大于等于 6 进入优才路径。
- 香港硕士：优才分数低于 6，进入升学背景补充题。
- 结果页：展示适合方案、摘要、顾问介绍和微信二维码。

## 提交接口

当前 `index.html` 里 `CONFIG.submitEndpoint` 为空，提交会保存到浏览器 `localStorage`，方便前端预览。

部署时把它改成你的后端地址，例如：

```js
submitEndpoint: "https://your-domain.com/api/submit"
```

后端接口接收 JSON 后写入飞书 Base。不要把飞书 app secret 放进前端页面。
