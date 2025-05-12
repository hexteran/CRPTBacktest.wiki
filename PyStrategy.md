## Providing Data

Important part of this API is `DataStorage` class - an interface through which  the user can provide data to multiple strategies avoiding copying it.

Data types that you can provide to the strategy are defined in the following sections.

### MDTrade
A generic market data trade update. Prices provided by MDTrade are used for order matching (AggressorSide field is taken into account). Given out back to the user through <code>OnTrade(self, trade)</code> member-function.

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

A best-bid-offer snapshot. Along with MDTrade is used for order matching; given out back to the user through <code>OnL1Update(self, update)</code>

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

A custom floating-point data e.g. indicator; given out through <code>OnCustomUpdate(self, update)</code>

```c
MDCustomUpdate:
    Int64 EventTimestamp //timestamp of the event update is registered by the user
    Str Text //some textual description
    Dict<Str, Double> Payload //some user data
```

### MDCustomMultipleUpdate

A dictionary of floating-point data; given out through <code>OnCustomMultipleUpdate(self, update)</code>

```c
MDCustomMultipleUpdate:
    Int64 EventTimestamp //timestamp of the event update is registered by the user
    Str Text //some textual description
    Double Payload
```

* CustomMultipleUpdate