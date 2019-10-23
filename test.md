## 风控EngineAPI
项目采用Swagger做API文档管理，进行测试前请确认模型已经进行过   **构建模型  模型激活**   
URL: [engine api](http://localhost:9090/swagger-ui.html) http://localhost:9090/swagger-ui.html
![API DOC](https://github.com/wfh45678/radar/blob/master/resources/images/09.png)
 
提交事件获取风险打分，通过POST + JSON 的方式提交数据，注意参数说明  
modelGuid : model guid 可以通过管理控制台界面查看  
reqId ： 请求流水号  
jsonInfo： 事件具体json信息  
![事件提交](https://github.com/wfh45678/radar/blob/master/resources/images/10.png)

数据样例： 
`
{"eventId":"100002", "mobile":"18516249909", "userId":"18516249908","eventTime":1564352893946, "userIP":"180.175.166.148", "deviceId": "SDKSKDSLD-ASDFA-32348235", "os":"ios","amount":500.0,"channel":"alipay"}    
` 
 
响应样例：
```
{
    "success": true,
    "msg": "",
    "code": "100",
    "data": {},
    "abstractions": { 
        "tran_did_1_day_qty": 1, // 特征 指标的计算结果，方便大家调试和核对
        "tran_did_ip_1_day_qty": 0,
        "tran_uid_ip_1_day_qty": 1,
        "tran_uid_1_hour_amt": 500.0,
        "tran_ip_1_hour_qty": 1,
        "tran_ip_1_day_amt": 500.0,
        "tran_ip_10_min_amt": 500.0,
        "tran_ip_1_hour_amt": 500.0,
        "tran_uid_1_day_amt": 500.0,
        "tran_did_10_min_qty": 1,
        "tran_did_1_hour_qty": 1,
        "tran_ip_1_day_qty": 1,
        "tran_ip_10_min_qty": 1,
        "tran_uid_10_min_amt": 500.0
    },
    "adaptations": null,
    "activations": {
        "transaction_exception": {
            "risk": "pass", // 风险级别：pass 通过， reject 拒绝， review 人工审核
            "score": 0      //风险积分
        }
    },
    "hitsDetail": {
        "transaction_exception": [] // 具体命中的规则项
    },
    "respTimes": { // 各模块耗时情况
        "adaptations": 0,
        "activations": 0,
        "abstractions": 31
    }
}
```