# Palt
1. Palt
    - 请求方式：GET
    - url: `https://openapi.dragonex.io/api/pal/coin/`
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
        data | [] | 交易信息
        - data信息
            
            字段名 | 数据类型 | 说明
            --- | --- | ---
            ts | int | 时间戳
            usdt_amout | sring | 该币种转化为USDT的总交易额
            volume | string | 交易数量