> 函数声明以scala语法描述，强类型语言便于描述参数类型和返回值

```scala
trait DataApi {
    def tick(code: String, trading_day : Int = 0) : (Seq[MarketQuote], String)
    def bar (code : String, cycle : String, trading_day: Int = 0, price_adj : String = "") : (Seq[Bar], String)
    def quote (code: String) : (MarketQuote, String)
    def subscribe(codes: Seq[String]) : (Seq[String], String)
    def unsubscribe(codes: Seq[String]) : (Seq[String], String)
    def setCallback(callback : Callback)
}

trait Callback {
    def onMarketQuote(quote : MarketQuote)
    def onBar(cycle: String, bar : Bar)
}
```
### 字段说明

| 字段类型   | 类型     | 说明   |
| ------ | ------ | --- |
| code   | String | 代码，格式：交易所标准代码 + '.' + 交易所编号。<br>**交易所标准代码区分大小写**<br> 例子：000001.SH, 000001.SZ， IF1709.CFE，rb1801.SHF<br>br>交易所编号: <li>SH -- 上交所 <li>SZ -- 深交所 <li>CFE -- 中金所<li>SHF -- 上期所 <li>DCE -- 大商所 <li>CZC -- 郑商所 |
| date   | Int    | 日期, 格式:yyymmdd 如 20170913                |
| time   | Int    | 时间, 精度到毫秒, 格式 hhmmssSSS <br>例子：214901000 表示 21:49:01.000 |
| 金额     | Double | 单位为元                                     |
| Volume | Long   | 64位整数                                    |

### 函数调用出错处理

为简化错误处理，接口方法不通过抛异常来通知用户出错，而把错误消息通过返回值返回给用户。函数的返回值是一个长度为2的数组（执行结果，错误消息）。如果第一个值不存在（python中为None, scala中为null），第二个值为出错原因。
 
Python 例子：

```Python
q, msg = dapi.quote('000001.SH')
if not q :
    print "Error", msg
else:
    do something
```


### 初始化

通过TQuantApi对象得到DataApi对象。TQuantApi中维持一个TCP连接，DataApi和TradeApi可以共用该连接。

Python 代码
```Python
tqapi = tquant_api.TQuantApi("tcp://127.0.0.1:10001")
dapi = tqapi.data_api
```
Scala代码
```scala
tqapi = new xtz.tquant.api.scala.TQuantApi("tcp://127.0.0.1:10001")
dapi = tqapi.dataApi
```

### 取行情快照
```scala
def quote (code: String) : (MarketQuote, String)
```
取最新的行情
```scala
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
```
### 取K线
```scala
def bar (code : String,
         cycle : String,
         trading_day: Int = 0,
         price_adj : String = "",
         align : Boolean = True) : (Seq[Bar], String)
```
取当天的实时bar或者某个交易日的bar。Scala返回Bar的数组，Python返回Pandas.DataFrame.

```scala
    class Bar (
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
```


参数：
* code     代码
* cycle     K线周期， 目前只支持分钟线和日线
     * 当cycle == "1m"时，返回trading_day的分钟线，trading_day=0表示当前交易日
     * 当cycle == "1d"时，返回所有的日线，trading_day值无意义。
* trading_day   交易日，对分钟线有意义
* price_adj     价格复权，取值 back -- 后复权 , forward -- 前复权
* align    是否对齐，对齐规则：
  * 只返回交易期间的K线，不包括集合竞价区间，
    * 沪深 9:30 ~ 11:30, 13:00 ~ 15:00
    * 股指期货 9:30 ~ 11:30, 13:00 ~ 15:00 或者 9:15 ~ 11:30, 13:00 ~ 15:15
    * 国债期货 9:15 ~ 11:30, 13:00 ~ 15:15
    * 期货：21:00 ~ 02:00, 9:00 ~ 10:15 10:30~11:30, 13:30 ~ 15:00
  * 某分钟或某天没有交易，以上个Bar的close价格填充该bar的 open,high,low,close，volume和turnover设为0，oi 为上个bar的oi


### 取tick  
```scala
def tick(code: String, trading_day : Int = 0) : (Seq[MarketQuote], String)
```
取当天的实时tick或者某个交易日的tick。Scala返回Quote的数组，Python返回Pandas.DataFrame。

参数：
* code              代码
* trading_day   交易日


## subscribe & unsubscribe
```scala
def subscribe(codes: Seq[String]) : (Seq[String], String)
```
codes为新增的订阅列表，**返回所有已经订阅的代码** ，包括新增的列表。如果codes为空，可以返回已订阅列表。

```scala
def unsubscribe(codes: Seq[String]) : (Seq[String], String)
```
 codes为需要取消的列表，**返回所有还在订阅的代码**。
 如果需要取消所有订阅，先通过 subscribe 得到所有列表，然后使用unscribe取消

```Python
codes, msg = dapi.subscribe(None)
if not codes:
	dapi.unsubscribe(codes)
```

## 通知
用户通过设置回调函数可以接受服务器推送的两种数据 实时行情和分钟线。

Scala 
```Scala
trait Callback {
    def onMarketQuote(quote : MarketQuote)
    def onBar(cycle: String, bar : Bar)
}

def setCallback(callback : Callback)
```
Python
```Python
def set_on_quote(self, func) : pass
def set_on_bar(self, func): pass

def on_quote(quote):
    pass
def on_bar(cycle, bar):
    pass
```


## Python 特有接口

### 设置数据格式
```Python
def set_format(self, format) : pass
```
参数：
* format
   * ""                   原始数据格式，通常返回一个 dict类型
   * "pandas"       bar, tick 返回 DataFrame，缺省格式
   * “obj"              把dict转换成为 object，dict中的key 为该object的属性

### 设置异常处理模式
```Python
def set_error_mode(self, mode) : pass
```
参数：
* mode
   * "inline"           通过返回值返回错误消息，缺省模式
   * “exception"    通过异常通知错误，返回值中只有函数结果，适用于Python的交互模式

