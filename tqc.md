tqc 支持Windows, Linux和OSX。以下使用说明以Windows安装为例。

## 安装
从 http://tquant.oicp.net/tqc 下载最新版本，解开放在 D:\tquant目录中。目录结构如下
```
D:\tquant\tqc 的目录
2017/09/26  09:17    <DIR>          .
2017/09/26  09:17    <DIR>          ..
2017/09/25  09:46    <DIR>          api
2017/09/29  09:33    <DIR>          bin
2017/08/02  09:38    <DIR>          data
2017/10/27  10:16    <DIR>          etc
2017/11/07  13:09    <DIR>          tmp
2017/08/31  08:55    <DIR>          web
```
api 中存放一份APi源码，可以从github中取最新版本。

## 配置

* etc/tqc.conf
```
{
    "tksvr_addr": "tcp://tquant.oicp.net:10013",
    "tdsvr_addr": "tcp://tquant.oicp.net:10003",

    //"tksvr_addr": "tcp://127.0.0.1:10013",
    //"tdsvr_addr": "tcp://127.0.0.1:10003",

    "svr_port"  : 10001,
    "svr_ip"    : "127.0.0.1",  // 修改成  "0.0.0.0"，可以从其他机器访问这个服务

    "http_port" : 7080,         // 配置端口，如果冲突改成其他端口
    "http_ip"   : "127.0.0.1"
}
```

* etc/tqc_codes.txt

tqc在登录成功后会自动订阅改文件中代码。

```
000001.SH
399001.SZ
600000.SH
000001.SZ
IF1711.CFE
```

## 运行
运行 tqc.exe，程序在7080端口启动http服务用于参数配置。Windows上会自动打开浏览器，

请使用**Chrome浏览器**访问http://127.0.0.1:7080/ 。其他浏览器有兼容性问题，不建议使用。

![startup](images/startup.png)

### 登录
使用自己的帐号或者测试帐号登录系统。

测试帐号 demo 密码 123456

![login](images/login.png)


### 配置交易帐号

每个帐号需要有个唯一的编号，如果选择了自动登陆，当用户登录tqc成功后，tqc自动登录帐号。

交易帐号保存在本地文件 etc/tqc.db中，并不保存在服务器上。因此当用户换电脑后需要重新配置。

* 期货帐号

  ![ctp_cfg](images/ctp_cfg.png)


* 股票帐号

  如果有通讯密码，认证类型选择“通讯密码”，否则选择SSL。

  ![stock_cfg](images/stock_cfg.png)

## 查询
* 交易帐号状态

  ![account_home](images/account_home.png)

* 持仓

  ![ctp_position](images/ctp_position.png)

* 当日交易

  ![ctp_order](images/ctp_order.png)

* 行情订阅情况

  ![marketdata](images/marketdata.png)

