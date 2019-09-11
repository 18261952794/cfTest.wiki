# 监控规则配置接口-报警等级配置接口
## 1.报警等级查询接口
### 链接：/client/demandPredict/demandOverviewWebc/queryOverviewEquipInfo.so
### 方法：POST
### 参数：

参数名|参数类型|释义|实例|是否必填|说明
-|-|-|-|-|-
startTime|String|起始时间||N|


***

### 传参实例

```
{
    "startTime" : "2019-05-01",
    "endTime" : "2020-04-01 "
}
### 返回参数

{
    "code": 200,
    "message": "OK",
    "data": [
        {
            "indexId": 8200000000000000,   #评价指标编号
            "indexName": "设备可靠性评价",      #评价指标名称
            "evalObject": "设备",       #评价对象
            "evalLevel": "功能级",      #评价层级
            "grade": "高",      #等级
            "remark": null      #备注
        },
        {
            "indexId": 8200000000000001,
            "indexName": "设备产能评价",
            "evalObject": "设备",
            "evalLevel": "线体级",
            "grade": "高",
            "remark": null
        },
        {
            "indexId": 8200000000000002,
            "indexName": "运维质量评价",
            "evalObject": "人",
            "evalLevel": "个人",
            "grade": "中",
            "remark": null
        },
        {
            "indexId": 8200000000000003,
            "indexName": "人员绩效评价",
            "evalObject": "人",
            "evalLevel": "个人",
            "grade": "中",
            "remark": null
        },
        {
            "indexId": 8200000000000004,
            "indexName": "数据质量评价",
            "evalObject": "数据",
            "evalLevel": "表",
            "grade": "中",
            "remark": null
        }
    ]
}