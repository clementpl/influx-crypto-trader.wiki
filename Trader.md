## API

The software let you deploy trader which will run in a live/simulation or backtest environment using a specific strategy.

You can create a trader with the API endpoint: POST /traders
Let's explain the trader configuration
```
{
      "name": "backtest", // trader name
      "test": true, // if true => simulation
      "strategie": "MACD", // name of the strategy to use (see ./strategies folder), you can also test MACD
      "stratOpts": {
        // Here you can add custom props, this object will be pass to the selected strategy
        "myProp": "hello"
      },
      "capital": 1000, // quote capital (here USDT)
      "percentInvest": 0.25, // percent invest per trade 25% (will invest 250 USDT to make trades)
      "base": "BTC",
      "quote": "USDT",
      "exchange": {
        "name": "binance",
        // Echange API KEYS, Only required for LIVE trading
        "apiKey": "YOUR PUBLIC KEY";
        "apiSecret": "YOUR SECRET KEY";
      }
      // Environment configuration
      "env": {
        // Currency to watch
        "watchList": [
          { "base": "BTC", "quote": "USDT", "exchange": "binance" }
          { "base": "ETH", "quote": "USDT", "exchange": "binance" }
        ],
        "aggTimes": ['15m', '4h', 1d'],
        "warmup": 1500, // How many candle to fetch before start date
        "batchSize": 10000, // Batch size when fetching data (recommend at least 5000 to keep influxDB performance)
        "bufferSize": 5000, // candleSet buffer size (here history of 5000 candles)
        // backtest configuration (start/stop date)
        "backtest": {
          "start": "2018-02-15 00:00:00",
          "stop": "2018-09-15 00:00:00"
        }
        // Plugins indicator
        "candleSetPlugins": [
        {
          "label": "sma1m15",
          "opts": {
            "name": "sma", // indicator name (see src/indicators)
            "period": 15,
            "key": "close"
          }
        },
        {
          "label": "sma15m10",
          "opts": {
            "name": "sma", // indicator name (see src/indicators)
            "aggTime": "15m",
            "period": 10,
            "key": "close"
          }
        },
        {
          "label": "sma1h10",
          "opts": {
            "name": "sma", // indicator name (see src/indicators)
            "aggTime": "1h",
            "period": 10,
            "key": "close"
          }
        }
      ]
    }
}
```

Every Live/Simulation trader are persist to MongoDB.
When you stop the server, trader will be stop properly.
To restart them you can use the api endpoint: GET /traders/{name}/start
