Spring Cloud是基于REST的框架，能比较好的符合流量特征治理的匹配语义，apiPath和headers分别对应HTTP协议的概念：
servicecomb:
  matchGroup:
    userLoginAction: |
      matches:
        - apiPath:
            exact: "/user/login"
          method:
            - POST
        - headers
          Authentication: 
            prefix: Basic


Dubbo是一个RPC框架，需要定义operation和apiPath的映射关系，比如，服务端限流、熔断、隔离仓场景：com.huaweicloud.it.order.OrderGovernanceService.hello；客户端重试场景：com.huaweicloud.it.order.OrderGovernanceService.retry。headers使用Attachments，需要包含在Attachments里面的头才会参与匹配。
servicecomb:
  matchGroup:
    userLoginAction: |
      matches:
        - apiPath:
            exact: "com.huaweicloud.it.order.OrderGovernanceService.hello"
          method:
            - POST
        - headers
          Authentication: 
            prefix: Basic