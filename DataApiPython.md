

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline
import random
import sys
import time
from datetime import *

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
# 订阅行情, 返回所有订阅的列表, 取行情前必须先订阅
r, msg = dapi.subscribe('rb.SHF')
print msg
print r
```

    None
    ['000001.SH', '600000.SH', 'rb.SHF', 'rb1005.SHF', 'rb1010.SHF', 'rb1101.SHF', 'rb1105.SHF', 'rb1110.SHF', 'rb1201.SHF', 'rb1205.SHF', 'rb1210.SHF', 'rb1301.SHF', 'rb1305.SHF', 'rb1310.SHF', 'rb1401.SHF', 'rb1405.SHF', 'rb1410.SHF', 'rb1501.SHF', 'rb1505.SHF', 'rb1510.SHF', 'rb1601.SHF', 'rb1605.SHF', 'rb1610.SHF', 'rb1701.SHF', 'rb1705.SHF', 'rb1710.SHF', 'rb1801.SHF', 'rb1805.SHF']

```python
# 取最新行情
q, msg = dapi.quote('rb1801.SHF')
print msg
q
```
    None

    {'ask1': 3765.0,
     'ask2': 0.0,
     'ask3': 0.0,
     'ask4': 0.0,
     'ask5': 0.0,
     'ask_vol1': 85,
     'ask_vol2': 0,
     'ask_vol3': 0,
     'ask_vol4': 0,
     'ask_vol5': 0,
     'bid1': 3764.0,
     'bid2': 0.0,
     'bid3': 0.0,
     'bid4': 0.0,
     'bid5': 0.0,
     'bid_vol1': 49,
     'bid_vol2': 0,
     'bid_vol3': 0,
     'bid_vol4': 0,
     'bid_vol5': 0,
     'close': 0.0,
     'code': 'rb1801.SHF',
     'date': 20171109,
     'high': 3832.0,
     'high_limit': 3964.0,
     'last': 3765.0,
     'low': 3725.0,
     'low_limit': 3445.0,
     'oi': 1851518,
     'open': 3736.0,
     'pre_close': 3724.0,
     'pre_oi': 1929012,
     'pre_settle': 3705.0,
     'settle': 0.0,
     'time': 134359000,
     'trading_day': 20171109,
     'turnover': 57258181720.0,
     'volume': 1515810}




```python
# 取实时分钟线，返回 DataFrame
bars, msg = dapi.bar("600000.SH", "1m")
print msg
bars.tail()
```

    None
    




<div>
<style>
    .dataframe thead tr:only-child th {
        text-align: right;
    }

    .dataframe thead th {
        text-align: left;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>close</th>
      <th>code</th>
      <th>date</th>
      <th>high</th>
      <th>low</th>
      <th>oi</th>
      <th>open</th>
      <th>time</th>
      <th>trading_day</th>
      <th>turnover</th>
      <th>volume</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2017-11-09 13:39:00</th>
      <td>12.56</td>
      <td>600000.SH</td>
      <td>20171109</td>
      <td>12.56</td>
      <td>12.55</td>
      <td>0</td>
      <td>12.56</td>
      <td>133900000</td>
      <td>20171109</td>
      <td>468336.0</td>
      <td>37300</td>
    </tr>
    <tr>
      <th>2017-11-09 13:40:00</th>
      <td>12.55</td>
      <td>600000.SH</td>
      <td>20171109</td>
      <td>12.56</td>
      <td>12.55</td>
      <td>0</td>
      <td>12.55</td>
      <td>134000000</td>
      <td>20171109</td>
      <td>298768.0</td>
      <td>23800</td>
    </tr>
    <tr>
      <th>2017-11-09 13:41:00</th>
      <td>12.55</td>
      <td>600000.SH</td>
      <td>20171109</td>
      <td>12.56</td>
      <td>12.55</td>
      <td>0</td>
      <td>12.55</td>
      <td>134100000</td>
      <td>20171109</td>
      <td>427984.0</td>
      <td>34100</td>
    </tr>
    <tr>
      <th>2017-11-09 13:42:00</th>
      <td>12.56</td>
      <td>600000.SH</td>
      <td>20171109</td>
      <td>12.56</td>
      <td>12.55</td>
      <td>0</td>
      <td>12.56</td>
      <td>134200000</td>
      <td>20171109</td>
      <td>606544.0</td>
      <td>48300</td>
    </tr>
    <tr>
      <th>2017-11-09 13:43:00</th>
      <td>12.56</td>
      <td>600000.SH</td>
      <td>20171109</td>
      <td>12.56</td>
      <td>12.55</td>
      <td>0</td>
      <td>12.56</td>
      <td>134300000</td>
      <td>20171109</td>
      <td>345152.0</td>
      <td>27500</td>
    </tr>
  </tbody>
</table>
</div>




```python
# 取实时tick，返回 DataFrame
ticks, msg = dapi.tick('000001.SH')
print msg
ticks.tail()[['date','time','last','ask1','bid1','volume','turnover']]
```

    None
    




<div>
<style>
    .dataframe thead tr:only-child th {
        text-align: right;
    }

    .dataframe thead th {
        text-align: left;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>date</th>
      <th>time</th>
      <th>last</th>
      <th>ask1</th>
      <th>bid1</th>
      <th>volume</th>
      <th>turnover</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2017-11-09 13:43:36</th>
      <td>20171109</td>
      <td>134336000</td>
      <td>3413.79</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>10625797800</td>
      <td>1.361466e+11</td>
    </tr>
    <tr>
      <th>2017-11-09 13:43:42</th>
      <td>20171109</td>
      <td>134342000</td>
      <td>3413.86</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>10629241000</td>
      <td>1.361954e+11</td>
    </tr>
    <tr>
      <th>2017-11-09 13:43:48</th>
      <td>20171109</td>
      <td>134348000</td>
      <td>3413.20</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>10632472600</td>
      <td>1.362386e+11</td>
    </tr>
    <tr>
      <th>2017-11-09 13:43:51</th>
      <td>20171109</td>
      <td>134351000</td>
      <td>3413.30</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>10636285900</td>
      <td>1.362799e+11</td>
    </tr>
    <tr>
      <th>2017-11-09 13:43:57</th>
      <td>20171109</td>
      <td>134357000</td>
      <td>3413.30</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>10640006500</td>
      <td>1.363255e+11</td>
    </tr>
  </tbody>
</table>
</div>




```python
# 取日线
bar, msg = dapi.bar('000001.SH', '1d')
print msg
bar.tail()
```

    None
    




<div>
<style>
    .dataframe thead tr:only-child th {
        text-align: right;
    }

    .dataframe thead th {
        text-align: left;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>close</th>
      <th>code</th>
      <th>date</th>
      <th>high</th>
      <th>low</th>
      <th>oi</th>
      <th>open</th>
      <th>turnover</th>
      <th>volume</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2017-11-02</th>
      <td>3383.31</td>
      <td>000001.SH</td>
      <td>20171102</td>
      <td>3391.65</td>
      <td>3372.21</td>
      <td>0</td>
      <td>3391.65</td>
      <td>2.100150e+11</td>
      <td>16686426700</td>
    </tr>
    <tr>
      <th>2017-11-03</th>
      <td>3371.74</td>
      <td>000001.SH</td>
      <td>20171103</td>
      <td>3380.57</td>
      <td>3347.36</td>
      <td>0</td>
      <td>3377.74</td>
      <td>2.074379e+11</td>
      <td>17271479000</td>
    </tr>
    <tr>
      <th>2017-11-06</th>
      <td>3388.17</td>
      <td>000001.SH</td>
      <td>20171106</td>
      <td>3389.38</td>
      <td>3356.53</td>
      <td>0</td>
      <td>3369.69</td>
      <td>2.043112e+11</td>
      <td>15463646800</td>
    </tr>
    <tr>
      <th>2017-11-07</th>
      <td>3413.57</td>
      <td>000001.SH</td>
      <td>20171107</td>
      <td>3415.15</td>
      <td>3387.95</td>
      <td>0</td>
      <td>3389.47</td>
      <td>2.425960e+11</td>
      <td>19057174600</td>
    </tr>
    <tr>
      <th>2017-11-08</th>
      <td>3415.46</td>
      <td>000001.SH</td>
      <td>20171108</td>
      <td>3434.49</td>
      <td>3404.88</td>
      <td>0</td>
      <td>3409.15</td>
      <td>2.420256e+11</td>
      <td>18543647000</td>
    </tr>
  </tbody>
</table>
</div>




```python
# 取历史分钟线
bar, msg = dapi.bar('000001.SH', '1m', trading_day=20171101)
print msg
bar.tail()
```

    None
    




<div>
<style>
    .dataframe thead tr:only-child th {
        text-align: right;
    }

    .dataframe thead th {
        text-align: left;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>close</th>
      <th>code</th>
      <th>date</th>
      <th>high</th>
      <th>low</th>
      <th>oi</th>
      <th>open</th>
      <th>time</th>
      <th>trading_day</th>
      <th>turnover</th>
      <th>volume</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2017-11-01 14:56:00</th>
      <td>3394.47</td>
      <td>000001.SH</td>
      <td>20171101</td>
      <td>3394.97</td>
      <td>3393.92</td>
      <td>0</td>
      <td>3394.47</td>
      <td>145600000</td>
      <td>20171101</td>
      <td>1.391788e+09</td>
      <td>112541100</td>
    </tr>
    <tr>
      <th>2017-11-01 14:57:00</th>
      <td>3394.89</td>
      <td>000001.SH</td>
      <td>20171101</td>
      <td>3394.89</td>
      <td>3394.23</td>
      <td>0</td>
      <td>3394.89</td>
      <td>145700000</td>
      <td>20171101</td>
      <td>1.419002e+09</td>
      <td>113763800</td>
    </tr>
    <tr>
      <th>2017-11-01 14:58:00</th>
      <td>3394.69</td>
      <td>000001.SH</td>
      <td>20171101</td>
      <td>3395.27</td>
      <td>3394.40</td>
      <td>0</td>
      <td>3394.69</td>
      <td>145800000</td>
      <td>20171101</td>
      <td>1.497252e+09</td>
      <td>113415400</td>
    </tr>
    <tr>
      <th>2017-11-01 14:59:00</th>
      <td>3394.72</td>
      <td>000001.SH</td>
      <td>20171101</td>
      <td>3395.67</td>
      <td>3394.72</td>
      <td>0</td>
      <td>3394.72</td>
      <td>145900000</td>
      <td>20171101</td>
      <td>1.526825e+09</td>
      <td>118150300</td>
    </tr>
    <tr>
      <th>2017-11-01 15:00:00</th>
      <td>3395.47</td>
      <td>000001.SH</td>
      <td>20171101</td>
      <td>3396.06</td>
      <td>3394.86</td>
      <td>0</td>
      <td>3395.47</td>
      <td>150000000</td>
      <td>20171101</td>
      <td>1.835565e+09</td>
      <td>140806800</td>
    </tr>
  </tbody>
</table>
</div>




```python
# 取历史Tick
ticks, msg = dapi.tick('000001.SH', trading_day=20171101)
print msg
ticks.tail()[['date','time','last','ask1','bid1','volume','turnover']]
```

    None
    




<div>
<style>
    .dataframe thead tr:only-child th {
        text-align: right;
    }

    .dataframe thead th {
        text-align: left;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>date</th>
      <th>time</th>
      <th>last</th>
      <th>ask1</th>
      <th>bid1</th>
      <th>volume</th>
      <th>turnover</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2017-11-01 14:59:49</th>
      <td>20171101</td>
      <td>145949000</td>
      <td>3395.41</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>18032448100</td>
      <td>2.316755e+11</td>
    </tr>
    <tr>
      <th>2017-11-01 14:59:55</th>
      <td>20171101</td>
      <td>145955000</td>
      <td>3395.07</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>18043750100</td>
      <td>2.318260e+11</td>
    </tr>
    <tr>
      <th>2017-11-01 15:00:02</th>
      <td>20171101</td>
      <td>150002000</td>
      <td>3395.71</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>18053552400</td>
      <td>2.319411e+11</td>
    </tr>
    <tr>
      <th>2017-11-01 15:00:04</th>
      <td>20171101</td>
      <td>150004000</td>
      <td>3396.07</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>18056612700</td>
      <td>2.319784e+11</td>
    </tr>
    <tr>
      <th>2017-11-01 15:01:34</th>
      <td>20171101</td>
      <td>150134000</td>
      <td>3395.91</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>18056612700</td>
      <td>2.319784e+11</td>
    </tr>
  </tbody>
</table>
</div>




```python
# 行情推送
def on_quote(q):
    print "quote:", q['code'], q['date'], q['time'], q['last'], q['volume'], q['ask1'], q['bid1']
dapi.set_on_quote(on_quote)
```

    quote: rb1801.SHF 20171109 134501000 3764.0 1519616 3765.0 3764.0
    quote: rb1805.SHF 20171109 134501000 3756.0 4090980 3757.0 3756.0
    quote: 600000.SH 20171109 134459000 12.56 12286300 12.56 12.55
    quote: rb1801.SHF 20171109 134501500 3765.0 1519754 3765.0 3764.0
    quote: rb1805.SHF 20171109 134501500 3756.0 4090992 3757.0 3756.0
    quote: rb1801.SHF 20171109 134502000 3764.0 1519814 3765.0 3764.0
    quote: rb1805.SHF 20171109 134502000 3756.0 4091024 3757.0 3756.0
    quote: rb1801.SHF 20171109 134502500 3765.0 1519826 3765.0 3764.0
    quote: rb1805.SHF 20171109 134502500 3757.0 4091080 3757.0 3756.0
    quote: rb1801.SHF 20171109 134503000 3765.0 1519844 3765.0 3764.0
    quote: rb1805.SHF 20171109 134503000 3757.0 4091120 3757.0 3756.0
    quote: rb1801.SHF 20171109 134503500 3764.0 1519854 3765.0 3764.0
    quote: rb1805.SHF 20171109 134503500 3756.0 4091262 3757.0 3756.0
    quote: 600000.SH 20171109 134502000 12.55 12307400 12.56 12.55
    quote: rb1801.SHF 20171109 134504000 3765.0 1519876 3765.0 3764.0
    quote: rb1805.SHF 20171109 134504000 3757.0 4091308 3757.0 3756.0
    quote: rb1801.SHF 20171109 134504500 3765.0 1519892 3765.0 3764.0
    quote: rb1805.SHF 20171109 134504500 3757.0 4091322 3757.0 3756.0
    quote: rb1801.SHF 20171109 134505000 3764.0 1520028 3764.0 3763.0
    quote: rb1805.SHF 20171109 134505000 3756.0 4091324 3757.0 3756.0
    quote: rb1801.SHF 20171109 134505500 3764.0 1520046 3764.0 3763.0
    quote: rb1805.SHF 20171109 134505500 3756.0 4091358 3757.0 3756.0
    quote: 000001.SH 20171109 134503000 3414.03 10685046900 0.0 0.0
