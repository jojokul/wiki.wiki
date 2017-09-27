# 人人乐需求文档

<br>

![欢迎使用amWiki！](/jojokul/wiki.wiki/wiki/images/amWiki-logo.png "欢迎使用amWiki！")  


## 作者：王雪峰
![123](amWiki/images/数据字典.jpeg "123")  

测试  
文档
啊  
## 接口简介
实时查询客户各种操作(例如登录，拓客等)的流水日志  

## 接口详情

### 请求地址
/api/customer-flow

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| customer_id | number | 是 | 客户id | - | 132 |
| type | number | 否 | 客户类型，0所有、1扩展、2报备、3成交 | - | 1 |

### 返回正确JSON示例
```javascript
{
    "state": {
        "code": 10200,
        "msg": "ok"
    },
    "data": {
        "id": 307,  //流水id
        "real_name": "Tevin",  //用户名称
        "mobile": "暂无",  //用户手机
        "origin": "暂无",  //用户来源
        "created_at": "2016-04-04 20:00:00",  //加入时间
        "last_login": "2016-05-22 15:30:21",  //最后登录时间
        "log": []  //日志列表
    }
}
```
### 返回错误JSON示例
```javascript
{
    "state": {
        "code": 10500
        "msg": "服务器未知报错"
    }
}
```

### 备注说明
无


---
### 欢迎使用 amWiki 轻文库!
—— **amWiki 致力于让大家可以更简单、更便捷的建设个人和团队文库！**  

| Header01 | Header02 | Header03
| -------- | :------: | ---:
| 默认 | 居中 | 右



[ [amWiki 官网文档中心](https://amwiki.org/doc/) ]
