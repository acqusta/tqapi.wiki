## 初始化

从 TQuantApi实例中取得 data_api。

	tqapi = tquant_api.TQuantApi("tcp://127.0.0.1:1001")
	dapi = tqapi.data_api

TQuantApi中维持一个TCP通道，DataApi和TradeApi可以服用该通道。

## 取快照


## 设置错误处理模式
    def set_error_mode(self, mode):
        """Set error mode.

        This api provides two modes of processing mode.
        inline:
            In this mode, call result is a tuple, (value, err_msg). No exception
            will be thrown.
            It is the default mode.

            example:            
                bar, err_msg = dapi.bar('000001.SH')

        exception:
            In this mode, call result is the value of successful call. If there
            is any error, an exception will be thrown.            

            example:
                try :
                    bar = dapi.bar('000001.SH')
                    ...
                except Exception as e:
                    print e
        """
        self._error_mode = mode

## 设置数据格式
    def set_format(self, format) :
        """Set format of out data. 
        
        Available formats are:
            ""        raw format. Usually the type of data are map.
            "pandas"  convert table like data to DataFrame.
            "obj",    like raw format but convert map to an object
        """
        self._data_format = format

    def _on_rpc_callback(self, method, data):
        if method == "dapi.quote" :
            if self._on_quote :
                self._on_quote(data)
        elif method == "dapi.bar" :
            if self._on_bar:
                self._on_bar(data["cycle"], data["bar"])

    def tick(self, code, trading_day = 0, df_index=True) :
        """Get ticks by code and trading_day. 
        
        trading_day - integer, format yyyyMMdd.
                      If trading_day is 0, means current trading day in the server.

        df_index    - Whether the dataframe has an index or not.

        """
        params = {}
        if trading_day :
            params["trading_day"] = int(trading_day)
        params["code"] = code

        cr = self._tqapi._call("dapi.tst", params)
        return _extract_result(cr, self._data_format, class_name = "MaketQuote",
                               error_mode = self._error_mode,
                               index = df_index )

    def bar(self, code, cycle="1m", trading_day = 0, price_adj="", df_index=True) :
        """ Get bar by code, cycle and trading_day
        
        code   - example "000001.SH"
        cycle  - "1m", one miniute bar
                 "1d", one day bar
    
        trading_day - exmaple 20170818
        price_adj   - daily price adjust mode, only available for stock.
                  "back"    : keep price of first day same and chang following days' price
                  "forward" : keep price of last day same and change before days' price 
        df_index    - Whether the dataframe has an index or not.
                  
        """
        params = { 
            "code"  : code,
            "cycle" : cycle,
        }

        if trading_day :
            params["trading_day"] = int(trading_day)

        if price_adj and cycle=="1d":
            params["price_adj"] = price_adj

        cr = self._tqapi._call("dapi.tsi", params)
        return _extract_result(cr, self._data_format, class_name="Bar",
                               error_mode=self._error_mode,
                               index = df_index)


    def quote(self, code) :
        """Get latest market quote of the code."""

        params = { "code" : code }

        cr = self._tqapi._call("dapi.tsq_quote", params)
        return _extract_result(cr,
                "obj" if self._data_format == "pandas" else self._data_format,
                class_name = "MaketQuote",
                error_mode=self._error_mode)

    def set_on_quote(self, func):
        """Set on_quote callback.
        
        When client receives a pushed quote from server, it will notify client
        by calling this function.
        
        def on_quote(quote):
            print quote

        The argument, quote, of callback is same as function DataApi.quote(code).
        The processing of quote should be quick,  or the execution of api will be blocked!
        """
        self._on_quote = func

    def set_on_bar(self, func):
        """Set on_bar callback.
        
        When client receives the pushed bar from server, it will notify client
        by calling this function.
        
        def on_bar(bar)
            print bar

        Unlike on_quote, the argument, bar, is only one bar, not the whole bars!
        As on_quote, the processing of callback should be quick too.
        """
        self._on_bar = func

    def subscribe(self, codes):
        """Subscribe codes and return all subscribed codes.
        
        Subscribe code from server. Multiple call will subscribe codes togeher.

        codes : "code1,code2,...", example "000001.SH,399001.SZ"
        When codes is empty, return all subscribed codes.        
        """

        if type(codes) == tuple or \
           type(codes) == list or \
           type(codes) == set :
           codes = ','.join(codes)


        rpc_params = { 'codes' : codes }

        cr = self._tqapi._call("dapi.tsq_sub", rpc_params)
        return _extract_result(cr, "", error_mode=self._error_mode)

    def unsubscribe(self, codes):
        """Unsubscribe cdoes and return all subscribed codes.

        codes : "code1,code2,...", example "000001.SH,399001.SZ"
        """
        if type(codes) == tuple or \
           type(codes) == list or \
           type(codes) == set :
           codes = ','.join(codes)


        rpc_params = { 'codes' : codes }
        
        cr = self._tqapi._call("dapi.tsq_unsub", rpc_params)
        return _extract_result(cr, "", error_mode=self._error_mode)
