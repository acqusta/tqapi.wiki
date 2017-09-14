## 基本类型

| 字段类型 | 类型 | 说明 |
| ----- | --- | ---- |
| code  | String | 代码，格式：交易所标准代码 + '.' + 交易所编号。**交易所标准代码区分大小写**<br> 例子：000001.SH, 000001.SZ， IF1709.CFE，rb1801.SHF<br>br>交易所编号: <li>SH -- 上交所 <li>SZ -- 深交所 <li>CFE -- 中金所<li>SHF -- 上期所 <li>DCE -- 大商所 <li>CZC -- 郑商所 |
| date | Int | 日期, 格式:yyymmdd 如 20170913 |
| time | Int | 时间, 精度到毫秒, 格式 hhmmssSSS <br>例子：214901000 表示 21:49:01.000 |
| 金额 | Double | 单位为元 |
| Volume | Long | 64位整数 |


## 行情快照
 
 	class MarketQuote (
        code        : String  ,    // 证券代码
        date        : Int     ,    // 行情日期
        time        : Int     ,    // 行情时间
        trading_day : Int     ,    // 交易日
        open        : Double  ,    // 开盘价
        high        : Double  ,    // 最高价
        low         : Double  ,    // 最低价
        close       : Double  ,    // 收盘价
        last        : Double  ,    // 最新价
        high_limit  : Double  ,    // 涨停价
        low_limit   : Double  ,    // 跌停价
        pre_close   : Double  ,    // 昨收价
        volume      : Long    ,    // 成交量
        turnover    : Double  ,    // 成交金额
        ask1        : Double  ,    // 卖一价
        ask2        : Double  ,
        ask3        : Double  ,
        ask4        : Double  ,
        ask5        : Double  ,
        ask6        : Double  ,
        ask7        : Double  ,
        ask8        : Double  ,
        ask9        : Double  ,
        ask10       : Double  ,
        bid1        : Double  ,    // 买一价
        bid2        : Double  ,
        bid3        : Double  ,
        bid4        : Double  ,
        bid5        : Double  ,
        bid6        : Double  ,
        bid7        : Double  ,
        bid8        : Double  ,
        bid9        : Double  ,
        bid10       : Double  ,
        ask_vol1    : Long    ,   // 卖一量
        ask_vol2    : Long    ,
        ask_vol3    : Long    ,
        ask_vol4    : Long    ,
        ask_vol5    : Long    ,
        ask_vol6    : Long    ,
        ask_vol7    : Long    ,
        ask_vol8    : Long    ,
        ask_vol9    : Long    ,
        ask_vol10   : Long    ,
        bid_vol1    : Long    ,   // 买一量
        bid_vol2    : Long    ,
        bid_vol3    : Long    ,
        bid_vol4    : Long    ,
        bid_vol5    : Long    ,
        bid_vol6    : Long    ,
        bid_vol7    : Long    ,
        bid_vol8    : Long    ,
        bid_vol9    : Long    ,
        bid_vol10   : Long    ,
        settle      : Double  ,   // 结算价
        pre_settle  : Double  ,   // 昨结算价
        oi          : Long    ,   // OpenInterest       未平仓量
        pre_oi      : Long       // Pre-OpenInterest   昨未平仓量
    )

## K线

    case class Bar (
        code            : String ,  // 证券代码
        date            : Int    ,  // 行情日期
        time            : Int    ,  // 行情时间
        trading_day     : Int    ,  // 交易日
        open            : Double ,  // bar的开盘价
        high            : Double ,  // bar的最高价
        low             : Double ,  // bar的最低价
        close           : Double ,  // bar的收盘价
        volume          : Long   ,  // bar的成交量
        turnover        : Double ,  // bar的成交金额
        oi              : Long      // bar结束时的总持仓量
    )
    