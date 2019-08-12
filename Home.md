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

```json
{
    "startTime" : "2019-05-01",
    "endTime" : "2020-04-01 "
}
### 返回参数

{
    "code":200,
    "data":{
        "list":[
            {
                "equipCountFore":155000, 
                "equipCountPro":9000, 
                "equipCountTotal":164000, 
                "equipSon":[
                    {
                        "equipCountFore":130200, //成本性需求数量
                        "equipCountPro":7000, //工程专项数量
                        "equipCountTotal":137200, // 总数量
                        "equipTypeCn":"单相电能表",  // 设备类别中文名称
                        "equipTypeEn":"A",  //设备类别英文名称
                        "mainFlag":"sub" //设备类别所属大类小类标识，mst设备大类，sub设备小类
                    },
                    {
                        "equipCountFore":24800,
                        "equipCountPro":2000,
                        "equipCountTotal":26800,
                        "equipTypeCn":"三相电能表", 
                        "equipTypeEn":"B",
                        "mainFlag":"sub"
                    }
                ],
                "equipTypeCn":"电能表",
                "equipTypeEn":"AA",
                "mainFlag":"mst"
            },
            {
                "equipCountFore":0,
                "equipCountPro":0,
                "equipCountTotal":0,
                "equipSon":[
                    {
                        "equipCountFore":0,
                        "equipCountPro":0,
                        "equipCountTotal":0,
                        "equipTypeCn":"互感器（国网）",
                        "equipTypeEn":"H",
                        "mainFlag":"sub"
                    },
                    {
                        "equipCountFore":0,
                        "equipCountPro":0,
                        "equipCountTotal":0,
                        "equipTypeCn":"互感器（北网）",
                        "equipTypeEn":"I",
                        "mainFlag":"sub"
                    }
                ],
                "equipTypeCn":"互感器",
                "equipTypeEn":"CC",
                "mainFlag":"mst"
            },
            {
                "equipCountFore":0,
                "equipCountPro":10000,
                "equipCountTotal":10000,
                "equipSon":[
                    {
                        "equipCountFore":0,
                        "equipCountPro":0,
                        "equipCountTotal":0,
                        "equipTypeCn":"||型采集器",
                        "equipTypeEn":"C",
                        "mainFlag":"sub"
                    },
                    {
                        "equipCountFore":0,
                        "equipCountPro":0,
                        "equipCountTotal":0,
                        "equipTypeCn":"集中器",
                        "equipTypeEn":"D",
                        "mainFlag":"sub"
                    },
                    {
                        "equipCountFore":0,
                        "equipCountPro":5000,
                        "equipCountTotal":5000,
                        "equipTypeCn":"专变采集终端",
                        "equipTypeEn":"E",
                        "mainFlag":"sub"
                    },
                    {
                        "equipCountFore":0,
                        "equipCountPro":5000,
                        "equipCountTotal":5000,
                        "equipTypeCn":"单相模块",
                        "equipTypeEn":"F",
                        "mainFlag":"sub"
                    },
                    {
                        "equipCountFore":0,
                        "equipCountPro":0,
                        "equipCountTotal":0,
                        "equipTypeCn":"三相模块",
                        "equipTypeEn":"G",
                        "mainFlag":"sub"
                    }
                ],
                "equipTypeCn":"采集设备",
                "equipTypeEn":"BB",
                "mainFlag":"mst"
            },
            {
                "equipCountFore":0,
                "equipCountPro":0,
                "equipCountTotal":0,
                "equipSon":[
                    {
                        "equipCountFore":0,
                        "equipCountPro":0,
                        "equipCountTotal":0,
                        "equipTypeCn":"单相计量箱",
                        "equipTypeEn":"L",
                        "mainFlag":"sub"
                    },
                    {
                        "equipCountFore":0,
                        "equipCountPro":0,
                        "equipCountTotal":0,
                        "equipTypeCn":"三相计量箱",
                        "equipTypeEn":"M",
                        "mainFlag":"sub"
                    }
                ],
                "equipTypeCn":"计量箱",
                "equipTypeEn":"EE",
                "mainFlag":"mst"
            },
            {
                "equipCountFore":0,
                "equipCountPro":0,
                "equipCountTotal":0,
                "equipSon":[
                    {
                        "equipCountFore":0,
                        "equipCountPro":0,
                        "equipCountTotal":0,
                        "equipTypeCn":"单相开关断路器",
                        "equipTypeEn":"J",
                        "mainFlag":"sub"
                    },
                    {
                        "equipCountFore":0,
                        "equipCountPro":0,
                        "equipCountTotal":0,
                        "equipTypeCn":"三相开关断路器",
                        "equipTypeEn":"K",
                        "mainFlag":"sub"
                    }
                ],
                "equipTypeCn":"开关断路器",
                "equipTypeEn":"DD",
                "mainFlag":"mst"
            },
            {
                "equipCountFore":0,
                "equipCountPro":0,
                "equipCountTotal":0,
                "equipSon":[
                    {
                        "equipCountFore":0,
                        "equipCountPro":0,
                        "equipCountTotal":0,
                        "equipTypeCn":"箱封",
                        "equipTypeEn":"O",
                        "mainFlag":"sub"
                    },
                    {
                        "equipCountFore":0,
                        "equipCountPro":0,
                        "equipCountTotal":0,
                        "equipTypeCn":"表封",
                        "equipTypeEn":"N",
                        "mainFlag":"sub"
                    }
                ],
                "equipTypeCn":"封印",
                "equipTypeEn":"FF",
                "mainFlag":"mst"
            }
        ]
    },
    "message":"OK"
}


