## Providing Data

The key component of this API is the `DataStorage` class—an interface through which users can supply data to multiple strategies without duplicating it.

The data types you can provide to strategies are defined in the following sections.

### MDTrade

A generic market-data trade update. Prices in `MDTrade` are used for order matching (the `AggressorSide` field is taken into account). These updates are delivered to the user via the `OnTrade(self, trade)` callback.

```c
MDTrade: 
    PyStrategy.Side AggressorSide //taker action
    Int64 EventTimestamp //timestamp of the event when it happened on the exchange
    Int64 LocalTimestamp //timestamp of the event when it arrived to our entry point
    Str Instrument //instrument symbol
    Double Price
    Double Qty
```

You can add it to the DataStorage using this method:

```python
def AddVMDTrades(self, rowName: str,
        timestamps: list[int],
        prices:list[float],
        qtys: list[float],
        sides: list[Side],
        instruments: list[str])
```

### MDL1Update (to be tested)

A best-bid-offer snapshot. Along with `MDTrade`, it is used for order matching and delivered to the user via the `OnL1Update(self, update)` callback.

```c
MDL1Update:
    Int64 EventTimestamp //timestamp of the event when it happened on the exchange
    Int64 LocalTimestamp //timestamp of the event when it arrived to our entry point
    Str Instrument //instrument symbol
    Double AskPrice
    Double AskQty
    Double BidPrice
    Double BidQty
```

You can add it to the DataStorage using this method:

```python
def AddVMDL1Updates(self, rowName: str,
        timestamps: list[int],
        askPrices:list[float],
        askQtys: list[float],
        bidPrices:list[float],
        bidQtys: list[float],
        instruments: list[str])
```

### MDCustomUpdate

A custom floating-point data update (e.g., an indicator), delivered via the `OnCustomUpdate(self, update)` callback.

> [!NOTE]  
> MarketData and Execution latencies are not applied to MDCustomUpdate and MDCustomMultipleUpdate

```c
MDCustomUpdate:
    Int64 EventTimestamp //timestamp of the event update is registered by the user
    Str Text //some textual description
    Dict<Str, Double> Payload //some user data
```
You can add it to the DataStorage using this method:

```python
def AddVMDCustomUpdates(self, rowName: str,
        timestamps: list[int],
        texts:list[str],
        payloads: list[float])
```

### MDCustomMultipleUpdate

A dictionary of floating-point data, delivered via the `OnCustomMultipleUpdate(self, update)` callback.

```c
MDCustomMultipleUpdate:
    Int64 EventTimestamp //timestamp of the event update is registered by the user
    Str Text //some textual description
    Double Payload
```
You can add it to the DataStorage using this method:

```python
def AddVMDL1Updates(self, rowName: str,
        timestamps: list[int],
        askPrices:list[float],
        askQtys: list[float],
        bidPrices:list[float],
        bidQtys: list[float],
        instruments: list[str])
```

## Defining Strategy

To create a new strategy, create define new class and inherit from PyStrategy.Strategy

```python
class HelloWorldStrategy(PyStrategy.Strategy):
    def __init__(self, executionLatencyMs, marketDataLatencyMs):
        super().__init__(0, 0, dataStorage) #it is always important to call base constructor
    
    def OnTrade(self, trade):
        # WOW! You just received a new MDTrade update
        # Do something with it now!
        if (trade.Instrument == 'INSTRUMENT'):
            # do smth...
        else:
            # do smth else...

    def OnNewOrder(self, order):
        # New and shiny order was received by the "exchange" and now it gracefully lets you know

    def OnOrderFilled(self, order):
        # Your order was filled, write here how you feel about that!
```

### Callbacks
All events are delivered to the user via the following callbacks, you may define only those you want to use in your strategy:

```python
def OnOrderFilled(self, order):
   pass

def OnOrderCanceled(self, order):
   pass
    
def OnOrderModified(self, order):
   pass
    
def OnNewOrder(self, order):
   pass
    
def OnTrade(self, trade):
   pass
    
def OnL1Update(self, update):
   pass

def OnCustomUpdate(self, custom_update):
   pass
    
def OnCustomMultipleUpdate(self, custom_multiple_update):
   pass
```

### Orders

You can send order using following method:

```python
def SendOrder(self, instrument: str, price: float, qty: float, order_side: Side, order_type: OrderType, text = "")
```
Be aware that `order_side` accepts the type of `PyStrategy.Side` which can be either `PyStrategy.Side.Buy` or `PyStrategy.Side.Sell`.

For order cancellation use
```python
def CancelOrder(self, order: Order)
```

To retrieve ALL orders as a list of dictionaries, use method 

```python
def GetOrders(self)
```

To retrieve FILLED orders as a list of dictionaries, use method 

```python
def GetFilledOrders(self)
```

Besides, you can retrieve all orders as a list of `PyStrategy.Order` objects through `PyStrategy.Strategy.order`

## Putting it all together

You can find a notebook with examples just [here](https://github.com/hexteran/CRPTBacktest/blob/main/examples/python/SamplePythonStrategies.ipynb)
