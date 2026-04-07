# API设计

## 1. 网站申请提交API
- **端点**：`POST /api/websites/apply`
- **请求体**：
  ```json
  {
    "title": "网站标题",
    "description": "网站描述",
    "websiteUrl": "网站URL",
    "author": "作者姓名",
    "email": "作者邮箱"
  }
  ```
- **响应**：
  ```json
  {
    "success": true,
    "message": "申请提交成功！我们将尽快审核您的网站。",
    "data": {
      "id": 1,
      "title": "网站标题",
      "status": "pending",
      "applicationNumber": "123456"
    }
  }
  ```

## 2. 网站列表API
- **端点**：`GET /api/websites`
- **响应**：
  ```json
  {
    "success": true,
    "data": [
      {
        "id": 1,
        "title": "网站标题",
        "description": "网站描述",
        "author": "作者姓名",
        "views": 120,
        "likes": 45,
        "date": "2026-03-15"
      }
    ]
  }
  ```

## 3. 网站详情API
- **端点**：`GET /api/websites/{id}`
- **响应**：
  ```json
  {
    "success": true,
    "data": {
      "id": 1,
      "title": "网站标题",
      "description": "网站描述",
      "author": "作者姓名",
      "views": 120,
      "likes": 45,
      "date": "2026-03-15",
      "websiteUrl": "网站URL"
    }
  }
  ```

## 4. 网站点赞API
- **端点**：`POST /api/websites/{id}/like`
- **响应**：
  ```json
  {
    "success": true,
    "message": "点赞成功！",
    "data": {
      "likes": 46
    }
  }
  ```

## 5. 排行榜API
- **端点**：`GET /api/websites/rankings`
- **响应**：
  ```json
  {
    "success": true,
    "data": [
      {
        "id": 1,
        "title": "网站标题",
        "description": "网站描述",
        "author": "作者姓名",
        "views": 120,
        "likes": 45,
        "date": "2026-03-15",
        "rank": 1
      }
    ]
  }
  ```

## 6. 查询审核进度API
- **端点**：`GET /api/websites/status/{applicationNumber}`
- **响应**：
  ```json
  {
    "success": true,
    "data": {
      "applicationNumber": "123456",
      "status": "pending", // pending, approved, rejected
      "message": "您的申请正在审核中，请耐心等待。",
      "submittedAt": "2026-04-05T12:00:00Z"
    }
  }
  ```