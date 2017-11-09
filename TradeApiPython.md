

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline
import random
import sys
import time
sys.path.append('D:\\tquant\\tqc\\api\\python')
import tquant_api
```


```python
# 初始化
tqapi = tquant_api.TQuantApi("tcp://localhost:10001")
tapi = tqapi.trade_api()
dapi = tqapi.data_api()
```


```python
# 查询交易帐号的状态
r, msg = tapi.account_status()
print msg
r
```

    None
    

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>account</th>
      <th>account_id</th>
      <th>broker</th>
      <th>msg</th>
      <th>status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>056244</td>
      <td>simnow</td>
      <td>SimNow仿真第一套</td>
      <td></td>
      <td>Connected</td>
    </tr>
  </tbody>
</table>
</div>

```python
# 查询资金
balances, _ = tapi.query_balance('simnow')
balances
```
    {'account_id': 'simnow',
     'avail': 930510.5239999999,
     'balance': 997396.7329999999,
     'close_pnl': 0.0,
     'commission': 41.387,
     'deposit': 0.0,
     'float_pnl': 170.0,
     'frozen_margin': 25935.0,
     'margin': 40755.0,
     'pre_balance': 997268.1199999999,
     'pre_margin': 0.0,
     'withdraw': 0.0}




```python
# 查询持仓
pos, msg = tapi.query_positions('simnow')
print msg
pos
```

    None


<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>account_id</th>
      <th>close_pnl</th>
      <th>code</th>
      <th>commission</th>
      <th>cost</th>
      <th>cost_price</th>
      <th>current_size</th>
      <th>enable_size</th>
      <th>float_pnl</th>
      <th>frozen_size</th>
      <th>init_size</th>
      <th>last_price</th>
      <th>name</th>
      <th>side</th>
      <th>today_size</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>simnow</td>
      <td>0.0</td>
      <td>rb1801.SHF</td>
      <td>41.387</td>
      <td>413870.0</td>
      <td>0.0</td>
      <td>11</td>
      <td>4</td>
      <td>170.0</td>
      <td>7</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>螺纹钢1801</td>
      <td>Long</td>
      <td>11.0</td>
    </tr>
  </tbody>
</table>
</div>




```python
# 查询订单
orders, msg = tapi.query_orders('simnow')
print msg
orders.tail()
```

    None

<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>account_id</th>
      <th>code</th>
      <th>entrust_action</th>
      <th>entrust_date</th>
      <th>entrust_no</th>
      <th>entrust_price</th>
      <th>entrust_size</th>
      <th>entrust_time</th>
      <th>fill_price</th>
      <th>fill_size</th>
      <th>name</th>
      <th>order_id</th>
      <th>status</th>
      <th>status_msg</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>15</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>20171109</td>
      <td>216283</td>
      <td>3741.0</td>
      <td>1</td>
      <td>135848000</td>
      <td>0.0</td>
      <td>0</td>
      <td>螺纹钢1801</td>
      <td>7</td>
      <td>Accepted</td>
      <td>未成交</td>
    </tr>
    <tr>
      <th>16</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>20171109</td>
      <td>216063</td>
      <td>3739.0</td>
      <td>1</td>
      <td>135838000</td>
      <td>0.0</td>
      <td>0</td>
      <td>螺纹钢1801</td>
      <td>6</td>
      <td>Accepted</td>
      <td>未成交</td>
    </tr>
    <tr>
      <th>17</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>20171109</td>
      <td>215922</td>
      <td>3741.0</td>
      <td>1</td>
      <td>135831000</td>
      <td>0.0</td>
      <td>0</td>
      <td>螺纹钢1801</td>
      <td>5</td>
      <td>Accepted</td>
      <td>未成交</td>
    </tr>
    <tr>
      <th>18</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>20171109</td>
      <td>213574</td>
      <td>3759.0</td>
      <td>1</td>
      <td>135617000</td>
      <td>0.0</td>
      <td>1</td>
      <td>螺纹钢1801</td>
      <td>3</td>
      <td>Filled</td>
      <td>全部成交报单已提交</td>
    </tr>
    <tr>
      <th>19</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>20171109</td>
      <td>211035</td>
      <td>3760.0</td>
      <td>1</td>
      <td>135301000</td>
      <td>0.0</td>
      <td>1</td>
      <td>螺纹钢1801</td>
      <td>2</td>
      <td>Filled</td>
      <td>全部成交报单已提交</td>
    </tr>
  </tbody>
</table>
</div>




```python
# 查询成交
trades, msg = tapi.query_trades('simnow')
print msg
trades
```

    None


<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>account_id</th>
      <th>code</th>
      <th>entrust_action</th>
      <th>entrust_no</th>
      <th>fill_date</th>
      <th>fill_no</th>
      <th>fill_price</th>
      <th>fill_size</th>
      <th>fill_time</th>
      <th>name</th>
      <th>order_id</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>165070</td>
      <td>20171109</td>
      <td>99452</td>
      <td>3787.0</td>
      <td>1</td>
      <td>110419000</td>
      <td></td>
      <td>1</td>
    </tr>
    <tr>
      <th>1</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>237121</td>
      <td>20171109</td>
      <td>147158</td>
      <td>3749.0</td>
      <td>1</td>
      <td>142957000</td>
      <td></td>
      <td>16</td>
    </tr>
    <tr>
      <th>2</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>236775</td>
      <td>20171109</td>
      <td>147124</td>
      <td>3750.0</td>
      <td>1</td>
      <td>142955000</td>
      <td></td>
      <td>15</td>
    </tr>
    <tr>
      <th>3</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>226598</td>
      <td>20171109</td>
      <td>146988</td>
      <td>3754.0</td>
      <td>1</td>
      <td>142947000</td>
      <td></td>
      <td>14</td>
    </tr>
    <tr>
      <th>4</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>223634</td>
      <td>20171109</td>
      <td>146877</td>
      <td>3756.0</td>
      <td>1</td>
      <td>142930000</td>
      <td></td>
      <td>9</td>
    </tr>
    <tr>
      <th>5</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>225711</td>
      <td>20171109</td>
      <td>138881</td>
      <td>3766.0</td>
      <td>1</td>
      <td>140844000</td>
      <td></td>
      <td>13</td>
    </tr>
    <tr>
      <th>6</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>225452</td>
      <td>20171109</td>
      <td>138721</td>
      <td>3767.0</td>
      <td>1</td>
      <td>140821000</td>
      <td></td>
      <td>12</td>
    </tr>
    <tr>
      <th>7</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>225271</td>
      <td>20171109</td>
      <td>138604</td>
      <td>3769.0</td>
      <td>1</td>
      <td>140809000</td>
      <td></td>
      <td>11</td>
    </tr>
    <tr>
      <th>8</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>224930</td>
      <td>20171109</td>
      <td>138373</td>
      <td>3770.0</td>
      <td>1</td>
      <td>140742000</td>
      <td></td>
      <td>10</td>
    </tr>
    <tr>
      <th>9</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>213574</td>
      <td>20171109</td>
      <td>130300</td>
      <td>3759.0</td>
      <td>1</td>
      <td>135617000</td>
      <td></td>
      <td>3</td>
    </tr>
    <tr>
      <th>10</th>
      <td>simnow</td>
      <td>rb1801.SHF</td>
      <td>Buy</td>
      <td>211035</td>
      <td>20171109</td>
      <td>128673</td>
      <td>3760.0</td>
      <td>1</td>
      <td>135301000</td>
      <td></td>
      <td>2</td>
    </tr>
  </tbody>
</table>
</div>




```python
# 下单
# action
#    Buy    买入开仓
#    Short  卖出开仓   股票无意义
#    Cover  买入平仓   股票无意义
#    Sell   卖出平仓
#  返回值
#   期货   { 'order_id': n}
#   股票   { 'entrust_no': 'abc' }

price = dapi.quote('rb1801.SHF')[0]['ask1']
r, msg = tapi.place_order('simnow', code='rb1801.SHF', price=price, size=1, action="Sell")
print msg
r
```

    None

    {'order_id': 22}
```python
# 取消订单
# 可以通过 order_id 取消期货订单，必须用entrust_no取消股票订单

price = dapi.quote('rb1801.SHF')[0]['last'] - 10
r, msg = tapi.place_order('simnow', code='rb1801.SHF', price=price, size=1, action="Buy")
print "place_result", r

r, msg = tapi.cancel_order('simnow', code='rb1801.SHF', order_id=r['order_id'])
print "cancel_result", r, msg
```

    place_result {'order_id': 25}
    order: rb1801.SHF  25 Inserted 报单已提交
    order: rb1801.SHF 246679 25 Accepted 未成交
    order: rb1801.SHF 246679 25 Accepted 未成交
    order: rb1801.SHF 246679 25 Cancelled 已撤单
    cancel_result True None
    


```python
# 订单状态和成交推送

def on_order_status(order):
    print "order:", order['code'], order['entrust_no'], order['order_id'], order['status'], order['status_msg']

def on_trade(trade):
    print "trade:", trade['code'], trade['entrust_no'], trade['fill_price'], trade['fill_size'], trade['fill_no']

tapi.set_on_order_status(on_order_status)
tapi.set_on_order_trade(on_trade)

price = dapi.quote('rb1801.SHF')[0]['ask1']
r, msg = tapi.place_order('simnow', code='rb1801.SHF', price=price, size=1, action="Buy")
print "place_result", r

```

    place_result {'order_id': 26}
    order: rb1801.SHF  26 Inserted 报单已提交
    order: rb1801.SHF 246772 26 Accepted 未成交
    order: rb1801.SHF 246642 24 Accepted 未成交
    order: rb1801.SHF 246772 26 Accepted 未成交
    order: rb1801.SHF 246642 24 Filled 全部成交
    trade: rb1801.SHF 246642 3763.0 1 151701
    order: rb1801.SHF 246772 26 Filled 全部成交
    trade: rb1801.SHF 246772 3763.0 1 151702
    
