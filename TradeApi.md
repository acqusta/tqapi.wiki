```scala
trait TradeApi {

    def queryAccountStatus  () : (Seq[AccountInfo], String)

    def queryBalance (account_id: String) : (Balance, String)

    def queryOrders( account_id : String) : (Seq[Order], String)

    def queryTrades(account_id: String) : (Seq[Trade], String)

    def queryPosition( account_id : String) : (Seq[Position], String)

    def placeOrder(account_id: String, code: String, price : Double, size: Int,
                   action: String,
                   order_id : Int = 0) : (OrderID, String)

    def cancelOrder(account_id: String, code: String,
                    entrust_no: String = "",
                    order_id:  Int = 0) : (Boolean, String)

    def query(account_id: String, command: String, params:String = "") : (String, String)
    def setCallback(callback: Callback)
}

trait Callback {
    def onOrderStatus    (order   : Order)
    def onOrderTrade     (trade   : Trade)
    def onAccountStatus  (account : AccountInfo)
}
```
## 字段说明

### 委托动作 entrust_action

| 值 | 适用 | 含义 |
| -- | ---- | -- |
| Buy | 股票，期货 | 股票：买, 期货: 买多开多仓 |
| Sell | 股票，期货 | 股票: 卖, 期货, 卖空平多仓 |
| Short | 期货 | 期货：卖空开空仓 |
| Cover | 期货 | 期货：买多平空仓 |

Cover 变化: CoverToday, CoverYesterday

Sell 变化 : SellToday, SellYesterday

> 只有上期所支持 CoverToday, CoverYesterday, SellToday, SellYesterday，Cover/Sell效果是CoverYesterday/SellYesterday。
>
> 中金所、大商所和郑商所平仓指令都是优先平今,即CoverYesterday/SellYesterday等于CoverToday/SellToday。

### 订单状态 order_status

| 值 | 含义 |
| -- | -- |
| New | 柜台收到的订单 |
| Accepted | 交易所接受的订单 |
| Filled | 全部成交 |
| Rejected | 被柜台或者交易所拒单 |
| Canncelled | 用户主动取消订单 |

## 查询帐号连接状态
scala:

```scala
def queryAccountStatus  () : (Seq[AccountInfo], String)
```
Python

```python

def account_status() : pass
```
该接口返回所有的帐号连接状态。交易接口支持多帐号，用户需要给每个帐号自定义一个帐号(account_id)。

```scala
case class AccountInfo (
        account_id      : String,   // 帐号编号
        broker          : String,   // 交易商名称，如招商证券
        account         : String,   // 交易帐号
        status          : String,   // 连接状态，取值 Disconnected, Connected, Connecting
        msg             : String,   // 状态信息，如登录失败原因
        account_type    : String    // 帐号类型，如 stock, ctp
    )
```

## 查询资金

Scala

```scala
def queryBalance (account_id: String) : (Balance, String)
```

Python

```python
def query_balance(account_id) 
```

根据 account_id返回帐号的资金信息。

```

case class Balance (
        account_id      : String,  // 帐号编号
        fund_account    : String,  // 资金帐号
        init_balance    : Double,  // 初始化资金
        enable_balance  : Double,  // 可用资金
        margin          : Double,  // 保证金
        float_pnl       : Double,  // 浮动盈亏
        close_pnl       : Double   // 实现盈亏
    )
```
> 期货帐号 enable_balance = init_balance - margin - float_pnl(亏损）

## 查询订单
scala

```scala
def queryOrders( account_id : String) : (Seq[Order], String)
```

Python

```Python
def query_orders(account_id)
```

```scala
case class Order (
        account_id     : String  ,   // 帐号编号
        code           : String  ,   // 证券代码
        name           : String  ,   // 证券名称
        entrust_no     : String  ,   // 委托编号
        entrust_action : String  ,   // 委托动作
        entrust_price  : Double  ,   // 委托价格
        entrust_size   : Long    ,   // 委托数量，单位：股
        entrust_date   : Int     ,   // 委托日期
        entrust_time   : Int     ,   // 委托时间
        fill_price     : Double  ,   // 成交价格
        fill_size      : Long    ,   // 成交数量
        status         : String      // 订单状态：取值: OrderStatus
    )
```

## 查询成交
scala

```scala
def queryTrades(account_id: String) : (Seq[Trade], String)
```

Python
```
def query_trades(account_id)
```
Trade通过`entrust_no`和Order关联，Order的每个成交的`fill_no`不重复。

```scala
case class Trade (
        account_id     : String  ,  // 帐号编号
        code           : String  ,  // 证券代码
        name           : String  ,  // 证券名称
        entrust_no     : String  ,  // 委托编号
        entrust_action : String  ,  // 委托动作
        fill_no        : String  ,  // 成交编号
        fill_size      : Long    ,  // 成交数量
        fill_price     : Double  ,  // 成交价格
        file_date      : Int     ,  // 成交日期
        fill_time      : Int        // 成交时间
    )
```

## 查询持仓

Scala

```scala
def queryPosition( account_id : String) : (Seq[Position], String)
```

Python
```python
def query_position(account_id)
```
查询最新持仓. Scala接口返回 Position数组，Python接口返回 pd.Dataframe。
```scala
case class Position (
        account_id     : String ,   // 帐号编号
        code           : String ,   // 证券代码
        name           : String ,   // 证券名称
        current_size   : Long   ,   // 当前持仓
        enable_size    : Long   ,   // 可用（可交易）数量
        today_size     : Long   ,   // 今日持仓
        init_size      : Long   ,   // 初始持仓
        side           : String ,   // 持仓方向，股票的持仓方向为 Long, 期货分 Long, Short
        cost           : Double ,   // 成本
        cost_price     : Double ,   // 成本价格
        last_price     : Double ,   // 最新价格
        holding_pnl    : Double ,   // 持仓盈亏
        margin         : Double     // 保证金
    )
```

* 股票：current_size, enable_size有效
* 期货: current_size, enable_size, today_size, init_size 有效
     昨天仓位 = current_size - today_size
> 上期所可以准确计算出昨仓和今仓，其他期货交易所不准确并且不支持平昨指令。

## 下单
Scala

```scala
def placeOrder(account_id : String,
               code       : String,
               price      : Double,
               size       : Int,
               action     : String,
               order_id   : Int = 0) : (OrderID, String)

case class OrderID (
       entrust_no       : String,    // 订单委托号
       order_id         : Int        // 订单自定义ID
    )
}
```

Python

```Python
def place_order(account_id, code, price, size, action, order_id=0):
    return (OrderID(entrust_no, order_id), err_msg)
```

参数

 * account_id    帐号编号
 * code          证券代码
 * price         委托价格
 * size          委托数量, 单位：股票为股，期货为手，期权为张
 * action        委托动作
 * order_id      自定义订单编号

返回

 * OrderID (entrust_no  委托编号, order_id 自定义订单编号)

下单成功后，如果能够立即得到委托编号，则返回值中`etrust_no`不为空，否则返回给用户自定义的`order_id`。在后续的订单状态通知中可以更加`order_id`得到`entrust_no`。

> 股票交易接口为同步模式，下单成功后立即返回`entrust_no`，`order_id`无意义。
> 
> CTP交易接口为异步模式，用户可以通过参数`order_id`设置自定义的订单编号，此时用户必须保证编号不重复。当`order_id`等于0时，表示由服务器生成订单编号。
    
## 取消订单
Scala
```scala 
def cancelOrder(account_id: String, code: String,
                entrust_no: String = "",
                order_id:  Int = 0) : (Boolean, String)
```

Python

```python
def cancel_order(account_id, code, entrust_no = "", order_id = 0) : (Boolean,Strng)

```
根据委托号或者自定义编号取消订单。注意code不能为空！


## 通用查询接口
Scala

```scala
def query(account_id: String, command: String, params:String = "") : (String, String)
```

用于查询交易通道特有的信息。如command等于"ctp_codetable"时，查询CTP的代码表。
      

## 回调通知

Scala

```scala
trait Callback {
        def onOrderStatus    (order   : Order)
        def onOrderTrade     (trade   : Trade)
        def onAccountStatus  (account : AccountInfo)
    }
def setCallback(callback: Callback)
```
Python

```python
def set_on_order_status(self, func)
def set_on_order_trade (self, func)
def set_on_account_status( self, func)

def on_order_status(order) : pass
def on_order_trade (trade) : pass
def on_account_status(account) : pass
```