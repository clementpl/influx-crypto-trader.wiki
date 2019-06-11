## Strategies

Actually a trader can manage only one order at a time (one buy => one sell, ...).

You can build new strategy in ./strategies/ folder. See (example.ts).

A strategy is an object of several callback.

```
public strategy: {
  // BeforeAll callback can be usefull to set your candleSet indicators directly in the strategy exported
  beforeAll?: (env: EnvConfig, trader: Trader, stratOpts: any) => Promise<void>;
  before?: (candleSet: CandleSet, trader: Trader, stratOpts: any) => Promise<void>;
  run: (candleSet: CandleSet, trader: Trader, stratOpts: any) => Promise<string>;
  after?: (candleSet: CandleSet, trader: Trader, stratOpts: any) => Promise<void>;
  afterAll?: (candleSet: CandleSet, trader: Trader, stratOpts: any) => Promise<void>;
};
```

You can export an object with only the run function (required).
The function is called each and need to return the action ('wait'/'buy'/'sell').

The function is called with the candleSet (stock market data), the trader (order/portfolio data) and the strategy options

```
export default {
  beforeAll: async function beforeAll(env: EnvConfig, trader: Trader, stratOpts: any): Promise<string> {
    console.log('beforeAll callback');
  },
  run: async function yourStrategy(candleSet: CandleSet, trader: Trader, stratOpts: any): Promise<string> {
    // retrieve 10 last candle BTC/USDT on binance
    const lastCandle = candleSet.getLast('binance:BTC:USDT', 10) as Candle[];
    // retrieve 10 last candle agg on 15 minutes BTC/USDT on binance
    const lastCandle1 = candleSet.getLast('binance:BTC:USDT:15m', 10) as Candle[];
    // retrieve 10 last candle agg on 15 minutes ETH/USDT on binance
    const lastCandle2 = candleSet.getLast('binance:ETH:USDT:15m', 10) as Candle[];
    console.log(lastCandle);
    console.log(lastCandle1);
    console.log(lastCandle2);

    const rand = Math.floor(Math.random() * 100);
    const order = trader.portfolio.order
    // BUY
    if (rand === 1 && !order) {
      return 'buy'; // tell the trader to buy (if he can)
    }
    // SELL
    if (rand === 2 && order) {
      return 'sell'; // tell the trader to sell (if he can)
    }
    // wait can be any string ('' || 'wait' || ...)
    return ''; 
  }
}
```
