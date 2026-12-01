# Priced-Apple-option-using-Black-Scholes-and-Monte-Carlo
I priced a 1-year European call on Apple using Black-Scholes and a Monte Carlo simulation with 100,000 paths

# Option Pricing: Black-Scholes vs. Monte Carlo

I priced a 1-year European call option on Apple (AAPL) in two ways and compared the results.

## Inputs
| Input | Value |
|---|---|
| Stock price (last adjusted close of 2025) | $270.92 |
| Strike price | $270.92 |
| Time to expiration | 1 year |
| Annual volatility (from 2025 daily log returns) | 32.16% |
| Risk-free rate (assumed) | 4% |

## Results
| Method | Call premium |
|---|---|
| Black-Scholes | $39.51 |
| Monte Carlo (100,000 simulations) | $39.44 |

## Monte Carlo Error
I ran each simulation size 200 times and measured the root mean square error (RMSE) against the Black-Scholes price.

| Simulations | Typical error |
|---|---|
| 100 | $6.84 |
| 1,000 | $1.98 |
| 10,000 | $0.60 |
| 100,000 | $0.20 |

The error followed the expected 1/√N pattern: making it about 10 times smaller took about 100 times more simulations.

## Limitations
- Assumes constant volatility and interest rate
- Ignores dividends, although Apple pays them
- Estimates volatility from past data
- Does not compare results with real market option prices
