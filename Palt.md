# Palt

1. 获取币种平均价格信息
    - 请求方式：GET
    - url: `https://{host}/api/pal/coin/`
    - 传入值

        参数 | 类型 | 是否必须 | 说明
        --- | --- | --- | ---
        coin_id | int | 是 | 币种ID
        st | int | 否 | 查询起始时间，传0即从当前时间开始查，默认：0
        count | int | 否 | 查询条数，默认10
        sd | int | 否 | 查询方向，1-升序（从st往后查）、2-降序（从st往前查），默认：1
        type | int | 是 | 要查询的周期计算类型：1-1min，5-1hour，6-1day，默认：6
    - 返回值：  
    
        参数 | 类型 | 说明
        --- | --- | ---
        ok | bool | 响应状态，成功：true; 失败：false
        code | int | 错误代码，成功时为1，失败时为对应的错误码
        msg | string | 错误原因，成功时为空`""`，失败时为错误原因
        data | {} | 如下
        - data信息
            
            字段名 | 数据类型 | 说明
            --- | --- | ---
            ts | int | 时间戳
            usdt_amout | sring | 该币种转化为USDT的总交易额
            volume | string | 交易数量

1. 提现
    - 请求方式：POST
    - url: `https://{host}/api/pal/coin/withdraw/`
    - 传入值

        参数 | 类型 | 是否必须 | 说明
        --- | --- | --- | ---
        coin_id | int | 是 | 币种ID
        volume | string | 是 | 提现数量
        addr_id | int | 是 | 提现地址ID
    - 返回值：  
    
        参数 | 类型 | 说明
        --- | --- | ---
        ok | bool | 响应状态，成功：true; 失败：false
        code | int | 错误代码，成功时为1，失败时为对应的错误码
        msg | string | 错误原因，成功时为空`""`，失败时为错误原因
        data | {} | 如下
        - data信息
            
            字段名 | 数据类型 | 说明
            --- | --- | ---
            withdraw_id | int | 提现订单ID
            uid | int | 用户ID
            coin_id | int | 币种ID
            addr_id | int | 提现地址id
            addr_name | string | 提现地址备注名称
            addr | string | 提现地址 
            volume | string | 提现数量 
            status | int | 提现状态：1-待审核、2-转账中、3-转账成功、4-转账失败、5-转账审核未通过
            
1. 获取充值列表
    - 请求方式：POST
    - url: `https://{host}/api/v1/coin/prepay/history/`
    - 传入值

        参数 | 类型 | 是否必须 | 说明
        --- | --- | --- | ---
        coin_id | int | 是 | 币种ID
        page_num | int | 否 | 分页页码，默认1
        page_size | int | 否 | 分页大小，默认10
    - 返回值：  
    
        参数 | 类型 | 说明
        --- | --- | ---
        ok | bool | 响应状态，成功：true; 失败：false
        code | int | 错误代码，成功时为1，失败时为对应的错误码
        msg | string | 错误原因，成功时为空`""`，失败时为错误原因
        data | {} | 如下
        - data信息
            
            字段名 | 数据类型 | 说明
            --- | --- | ---
            list | [] | 列表
            total | int | 总数
            - data信息
            
                字段名 | 数据类型 | 说明
                --- | --- | ---
                prepay_id | int | 充值订单ID
                uid | int | 用户ID
                coin_id | int | 币种ID
                addr | string | 充币地址
                tx_id | string | hash
                volume | string | 充币数量
                arrive_time | int | 充币时间
                status | int | 充币状态：1-待审核，2-转账中，3-充值成功，4-充值失败
                tag | string | 部分特殊币种需要的备注字段
            

1. 获取提现列表
    - 请求方式：POST
    - url: `https://{host}/api/v1/coin/withdraw/history/`
    - 传入值

        参数 | 类型 | 是否必须 | 说明
        --- | --- | --- | ---
        coin_id | int | 是 | 币种ID
        page_num | int | 否 | 分页页码，默认1
        page_size | int | 否 | 分页大小，默认10
    - 返回值：  
    
        参数 | 类型 | 说明
        --- | --- | ---
        ok | bool | 响应状态，成功：true; 失败：false
        code | int | 错误代码，成功时为1，失败时为对应的错误码
        msg | string | 错误原因，成功时为空`""`，失败时为错误原因
        data | {} | 如下
        - data信息
            
            字段名 | 数据类型 | 说明
            --- | --- | ---
            list | [] | 列表
            total | int | 总数
            - data信息
            
                字段名 | 数据类型 | 说明
                --- | --- | ---
                withdraw_id | int | 充值订单ID
                uid | int | 用户ID
                coin_id | int | 币种ID
                addr | string | 充币地址
                tx_id | string | hash
                volume | string | 充币数量
                arrive_time | int | 充币时间
                status | int | 提现状态：1-待审核、2-转账中、3-转账成功、4-转账失败、5-转账审核未通过
                tag | string | 部分特殊币种需要的备注字段
                reject_reason | string | 拒绝原因