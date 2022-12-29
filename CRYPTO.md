### command line to display live bitcoin price

>watch -tcn5  "curl -s https://api-pub.bitfinex.com/v2/ticker/tBTCUSD | awk -F',' '{print \"BTC/USD: $\" \$7}'"

### for APE Coin

>watch -tcn5  "curl -s https://api-pub.bitfinex.com/v2/ticker/tAPEUSD | awk -F',' '{print \"APE/USD: $\" \$7}'"