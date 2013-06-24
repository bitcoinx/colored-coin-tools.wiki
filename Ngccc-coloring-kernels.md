
To get transaction output colors, we:

1. Fetch and parse transaction into our object
2. For each transaction input, get all colored coins from [ColoredCoinStore](NGCCC colored coin store)
3. For each color, run its kernel function, giving it tx object and colored coins for that color
4. kernel functions returns color state for each transaction output, or null
5. store non-null states into ColoredCoinStore