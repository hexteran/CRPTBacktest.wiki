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

### MDCustomUpdate

A custom floating-point data update (e.g., an indicator), delivered via the `OnCustomUpdate(self, update)` callback.

```c
MDCustomUpdate:
    Int64 EventTimestamp //timestamp of the event update is registered by the user
    Str Text //some textual description
    Dict<Str, Double> Payload //some user data
```

### MDCustomMultipleUpdate

A dictionary of floating-point data, delivered via the `OnCustomMultipleUpdate(self, update)` callback.

```c
MDCustomMultipleUpdate:
    Int64 EventTimestamp //timestamp of the event update is registered by the user
    Str Text //some textual description
    Double Payload
```

## Defining Strategy