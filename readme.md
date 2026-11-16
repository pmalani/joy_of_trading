# Joy of Trading

## Trading Securities
- New and existing issues are traded

### Primary
- New issues
- Initial Public Offering (IPO) for stocks
- Bonds, loans offered by (syndicate of) banks
- The new (e.g. treasury bond) issues are **on-the-runs**
- On-the-runs securities are traded at a premium

### Secondary 
- Trading of existing security
- As soon there is new (e.g. treasury bond) issue, the existing ones becomes **off-the-runs**
- Liquidity decreases as the issue becomes more off-the-runs

## Trading Forms
- Securities are traded in many different ways and forms

### (English) Auction
- Like eBay
- Participants submit bids
- Price is determined by criteria such as: 
  - The highest bid
  - Most shares to trade 
    - Opening auction on an exchange
      - Happens every day for (all) securities at market open
    - **Direct Listing**
      - A type of IPO (listing for first time on the market) 
      - Examples: Spotify, Slack
    - Traditional IPO
      - Bankers (a.k.a. underwriters) go to investors and ask them how many shares at what prices
      - Bankers figure out what price will clear the market 
      - **IPO Pop**
        - The end of day (EOD) price typically (20%) higher than IPO price
        - Generates excitement
        - May make sellers (e.g. venture capitalists (VCs)) selling at the IPO price unhappy

### Dutch Auction
- Start high asking price, and gradually lower the price
- Example: Google IPO
- Example: US treasury auctions for bills, notes, bonds

### Exchange
- On established exchanges like
  - New York Stock Exchange (NYSE)
  - National Association of Securities Dealers Automated Quotations (NASDAQ)
  - Better Alternative Trading System (BATS)
- Why would a company list on a particular exchange (choose NYSE over NASDAQ)?
  - Prestige
  - Price
- Why would a company move their listing from one exchange to another (move to NASDAQ from NYSE)?
  - Example: GM moved from NYSE to NASDAQ
  - To be more like a tech company
  - To be part of QQQ (NASDAQ 100)
- A security may get de-listed
  - E.g. price falls below a certain threshold (e.g. $1)
  - The company may do a reverse split to try to remain on the exchange
  - Or, start trading Over The Counter (OTC)
- Exchanges make money by charging a fee for each trade

##### Market Order
- The market marker is offering lower **bid** to **buy**
  - National Best Offer (NBO) is the lowest price across trading venues
- The same market marker is offering higher **ask** to **sell**
  - National Best Bid (NBB) is the highest price across trading venues
- The market maker makes money on the **bid-ask spread**
- The market makers compete on (narrowing) bid-ask spread
- National Best Bid and Offer (NBBO) is the highest bid and lowest offer across trading venues
  - Part of Securities and Exchange Commission (SEC)'s Regulation National Market System (NMS)
- The market (orders) are immediately executed at the market prices
- Examples of market markers: Citadel, Virtu, etc.

##### Limit Order
- Buyers submit limit orders (at lower prices)
- Sellers submit limit orders (at higher prices)
- The market maker typically maintains a **limit order book** (LOB) for each security
- As the prices move, the orders are matched and executed
- Typically, first in out (FIFO), if the price is the same
- Typically, pro rata the quantity (if insufficient)

##### Adverse Selection
- If the other party is better informed and can
  - Buy before price goes up
  - Sell before price goes down
- The market maker faces adverse selection
- But, not from (uninformed, random) retail investors

##### Payment For Order Flow (PFOF)
- Retail investors trade via brokers
- The trades are free! (0!)
  - Put your agent swarm to work!
- Brokers can execute orders
  - Internally (avoid exchange fee!)
  - Forward to market makers (a.k.a. **wholesaler**)
  - On (public) exchanges
- But, the brokers can still make money by sending to market makers
- The market makers pay for this order flow 
- E.g. the market maker can keep 80% (of bid-ask spread) and give 20% to broker as PFOF
- The market maker doesn't face adverse selection
- The retails can get better execution than NBBO
  - The bid-ask spread is going to be much better (narrower) than on exchanges

#### Request for Quote (RFQ) / Request for Proposal (RFP)
- The market isn't deep or liquid enough for market or limit orders
- For some securities, like bonds, get traded with RFQ
- A buyer (or seller) will ask counterparties for RFQ (including bid-ask spread)
- The buyer (seller) will choose the lower (highest) price

#### Axes & Runs
- Offers to buy (or sell) securities periodically (with some frequency)
- Axes are (discount) offers (by banks) for security
  - An axe to grind
- Runs are prices offered (by banks) for security

#### Dark Pools
- Large (institutional) orders can move the markets
  - One option is to slice (the order) into small pieces
  - Another option is Dark Pools
- Dark pools allow (institutional) trades to trade anonymously
- The prices are reflected on the exchange after the fact 
- Examples: Liquidnet, ITG POSIT, etc.

#### Front Running
- If you know a big buy order is coming
- You can buy before the big order
  - Or, use call-options!
- Jack up the price
- Sell to the big order, making a (handsome) profit!
- To combat front running use creative and adaptive **ex-ante** (before the trade) strategies

##### Time Weighted Average Price (TWAP)
- Split the trade into small pieces and trade at intervals

#### Volume Weighted Average Price (VWAP)
- Split the trade into small pieces based on (predicted or observed) volume (distribution)

#### Transaction Cost Analysis (TCA)
- The goal to TCA is to measure the slippage (execution performance)
  - Use TWAP, VWAP to do TCA
  - Regardless of the execution strategy 
- During the execution-window
- Or, **Ex-post** (after the trade)

#### Securities Lending

#### Exchange (Basket)

#### High Frequency Trading (HFT)

## Trading Strategies

### Carry Trade

### Basis Trade

### Arbitrage

### Option Trading Strategies


### Time Weighted

### Volume Weighted

## Transaction Types

### Buy (B) / Sell (S)

### With Open (O) / Close (C)

### Buy To Open (B2O) - Sell To Close (S2C)

### Sell To Open (S20) - Buy To Close (B2C)

## References
- [Spotify's Non-IPO Really Is Novel](https://www.bloomberg.com/opinion/articles/2018-01-04/spotify-s-non-ipo-really-is-novel)
- [Dorm-Room Hedge Fund Had Its Own Values](https://www.bloomberg.com/opinion/articles/2019-10-01/dorm-room-hedge-fund-had-its-own-values)
- [Musk’s Mars Merger Pay](https://www.bloomberg.com/opinion/newsletters/2026-10-27/musk-s-mars-merger-pay)
- [People Are Worried About Payment for Order Flow](https://www.bloomberg.com/opinion/articles/2021-02-05/robinhood-gamestop-saga-pressures-payment-for-order-flow)
- [Dark Pool Sold Some Order Flow](https://www.bloomberg.com/news/newsletters/2021-09-23/money-stuff-dark-pool-sold-some-order-flow)
- [Flash Boys](https://www.amazon.com/dp/1442370270)