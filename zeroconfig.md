Java Chassis是基于Open API的REST/RPC框架，在模型上和单纯的REST框架存在差异。Java Chassis提供两种模式匹配规则，第一种是基于REST的，第二种是基于RPC的。可以通过配置项：servicecomb.governance.{operation}.matchType 指定匹配规则，默认使用REST。比如：
servicecomb:
  governance:
    matchType: rest # 设置全局默认是rest匹配模式
    GovernanceEndpoint.helloRpc:
      matchType: rpc # 设置服务端的接口helloRpc采用RPC匹配模式

在REST匹配模式下， apiPath使用url， 比如：
servicecomb:
  matchGroup:
    userLoginAction: |
      matches:
        - apiPath:
            exact: "/user/login"
在RPC匹配模式下, apiPath使用operation, 比如：
servicecomb:
  matchGroup:
    userLoginAction: |
      matches:
        - apiPath:
            exact: "UserSchema.login"对于服务端治理，比如限流，REST模式下从HTTP取header；对于客户端治理，比如重试，REST模式下从InvocationContext取header。