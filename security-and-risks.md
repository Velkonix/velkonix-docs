# Security and Risks

Velkonix is implemented as smart contracts. Smart contract risk always exists.

Important factors to consider:
- contract bugs (including residual risk even after audits)
- dependency risk (routers/DEX integrations used for buybacks)
- admin rights (`Treasury`, penalty parameters, pause controls)
- VELK market risk (price and liquidity)
- liquidation risk in lending during volatility

About the lock:
- a 3-month stake is not a permanent freeze
- it is still a liquidity constraint that users should evaluate

About instant exit:
- a 50% penalty is an explicit design rule
- it exists for redistribution and long-term participant protection
