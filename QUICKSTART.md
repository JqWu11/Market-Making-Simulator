# Market-Making Simulator: Developer Quick Start Guide

**Author**: Senior Quantitative Researcher  
**Date**: 2026-07-14  
**Purpose**: Fast track to understanding and running the simulator

---

## 30-Second Overview

This simulator:
1. **Models an electronic exchange** with order book, matching engine, and multiple traders
2. **Simulates a market-making bot** that quotes bids/asks and captures spreads
3. **Measures performance** using institutional metrics (Sharpe, Calmar, etc.)
4. **Enables experiments** to test hypotheses about trading strategy profitability

**Bottom Line**: Use this to understand whether market making is profitable under different conditions, and what factors drive profitability.

---

## Before You Start: Key Concepts

### The Limit Order Book (LOB)

Think of a bulletin board where traders post their buying and selling intentions:

```
BUY Orders (Bids)         SELL Orders (Asks)
Price    Qty              Price    Qty
─────────────             ─────────────
99.90    500   ← Highest  100.10   300   ← Lowest
99.80    200              100.20   500
99.50    100              100.50   200
```

**The Spread** = Best Ask - Best Bid = 100.10 - 99.90 = $0.20

The market maker profits by buying at the bid (99.90) and selling at the ask (100.10), capturing the $0.20 spread.

### Market-Making Dynamics

```
TICK 1:
├─ Market Maker sees LOB
├─ Quotes: BID 99.90, ASK 100.10  (spread = 0.20)
├─ Buyer arrives, buys at 100.10
│  └─ MM now owns -100 shares (short inventory)
├─ Seller arrives, sells at 99.90
│  └─ MM now owns -100 shares (inventory unchanged)
└─ MM's realized PnL: $0.20 per spread captured

TICK 2:
├─ MM sees price rose to 101.00
├─ MM's short position now worth less (profitable!)
├─ MM adjusts quotes to reduce short position
│  └─ Quotes wider asks (wants to buy to reduce short)
│  └─ Quotes tighter bids (wants to sell more)
└─ Inventory management in action
```

### Why This Matters

The market maker faces a **tradeoff**:
- **Tight spread** → Capture less profit per trade, but get more trades
- **Wide spread** → Capture more profit per trade, but fewer trades
- **High inventory** → Accumulate risk (price moves against you)
- **Active hedging** → Reduce risk but costs money

The simulator lets you explore this tradeoff.

---

## Installation (5 minutes)

```bash
# 1. Clone and navigate
git clone <repo-url>
cd market_maker_simulator

# 2. Create virtual environment
python -m venv venv

# On Windows:
venv\Scripts\activate

# On Mac/Linux:
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Verify installation
python -c "import numpy, pandas, matplotlib; print('✓ All dependencies installed')"
```

---

## First Run: Baseline Simulation

```bash
# Run a basic market-making simulation
python examples/basic_simulation.py

# Expected output:
# Simulation complete!
# Portfolio Value: $102,543.21
# Sharpe Ratio: 1.87
# Max Drawdown: -3.2%
# Trades Executed: 547
```

If this works, you're ready to go!

---

## Project Directory Structure (Simplified)

```
market_maker_simulator/
│
├── README.md                    ← Start here for overview
├── ARCHITECTURE.md              ← Detailed design (20+ pages)
├── requirements.txt             ← Python dependencies
│
├── exchange/                    ← Core exchange engine
│   ├── order.py                 ○ Order definitions
│   ├── order_book.py            ○ Maintains LOB
│   ├── matching_engine.py       ○ Executes trades
│   └── exchange.py              ○ Orchestrates everything
│
├── traders/                     ← Market participants
│   ├── base_trader.py           ○ Abstract interface
│   ├── random_trader.py         ○ Generates noise
│   ├── momentum_trader.py       ○ Follows trends
│   ├── mean_reversion_trader.py ○ Bets on reversions
│   └── informed_trader.py       ○ Has edge
│
├── market_maker/                ← Market-making algorithm
│   ├── market_maker.py          ○ Main algorithm
│   ├── quote_engine.py          ○ Generates bids/asks
│   ├── inventory_manager.py     ○ Tracks position
│   └── risk_manager.py          ○ Enforces limits
│
├── simulation/                  ← Event loop
│   └── simulator.py             ○ Main simulation
│
├── analytics/                   ← Performance measurement
│   ├── performance.py           ○ Sharpe, Calmar, etc.
│   ├── visualization.py         ○ Charts
│   └── portfolio.py             ○ PnL tracking
│
├── config/                      ← Configuration
│   └── simulation.yaml          ○ Tunable parameters
│
├── tests/                       ← Unit tests
│   └── test_*.py                ○ Verify correctness
│
└── examples/                    ← Runnable examples
    ├── basic_simulation.py
    └── experiment_runner.py
```

---

## Key Files to Understand First

### 1. `exchange/order_book.py` (Start here!)
**What**: Central data structure holding all orders  
**Why**: Everything depends on this  
**Key method**: `get_best_bid()`, `get_best_ask()`, `add_order()`

```python
# How to think about it:
book = OrderBook()
book.add_order(buy_order_at_99_90)
book.add_order(buy_order_at_99_80)
book.add_order(sell_order_at_100_10)

print(book.get_best_bid())   # 99.90 (highest buy)
print(book.get_best_ask())   # 100.10 (lowest sell)
print(book.get_spread())     # 0.20
```

### 2. `exchange/matching_engine.py`
**What**: Executes trades when orders cross  
**Key rule**: Price priority (best price first), time priority (earlier orders first)

```python
# Pseudocode:
def match_order(incoming_order):
    trades = []
    if incoming_order.side == BUY:
        while remaining_qty > 0:
            best_ask = order_book.get_best_ask()
            if best_ask.price <= incoming_order.price:
                # Price crosses - execute!
                trade = execute_trade(incoming_order, best_ask)
                trades.append(trade)
            else:
                # Price gap - stop matching
                break
    return trades
```

### 3. `market_maker/market_maker.py`
**What**: The core algorithm you're testing  
**Key steps**:
1. Estimate fair value (usually midpoint of LOB)
2. Generate bid/ask around fair value
3. Adjust for inventory (reduce risk if too long/short)
4. Respect risk limits
5. Submit quotes

```python
class MarketMaker(BaseTrader):
    def generate_orders(self, market_data, current_price):
        # Step 1: Fair value = (best_bid + best_ask) / 2
        fv = (99.90 + 100.10) / 2  # = 100.00
        
        # Step 2: Quote spread
        bid = fv - 0.10  # = 99.90
        ask = fv + 0.10  # = 100.10
        
        # Step 3: If long inventory, encourage selling
        if inventory > 0:
            bid *= (1 - 0.001)  # Lower bid slightly
            ask *= (1 + 0.001)  # Raise ask slightly
        
        # Step 4: Risk check
        if risk_manager.is_ok(bid, ask, inventory):
            return [bid_order, ask_order]
        else:
            return []  # Don't trade if risky
```

### 4. `simulation/simulator.py`
**What**: Main event loop (heart of the simulator)  
**What it does**: Runs ticks, collects orders from all traders, executes matches, records results

```python
class Simulator:
    def run(self):
        for tick in range(num_ticks):
            # 1. All traders generate orders
            for trader in traders:
                orders = trader.generate_orders(market_data)
                exchange.submit_order(orders)
            
            # 2. Matches execute
            # (done in exchange.submit_order)
            
            # 3. Record metrics
            record_portfolio_value(tick)
            record_trades(tick)
            
        return results
```

### 5. `config/simulation.yaml`
**What**: All tunable parameters  
**Why**: Change this to run different experiments

```yaml
market:
  volatility: 0.02  # 2% daily - CHANGE THIS for different environments

market_maker:
  quoting:
    base_spread: 0.20  # $0.20 spread - CHANGE THIS for optimal spread
  inventory_management:
    max_inventory: 5000  # Max position - CHANGE THIS for inventory limits
```

---

## Understanding a Single Tick

Let's trace through what happens in one tick:

```
TICK 100 (Market Price = $100.00)
═════════════════════════════════════════════════════════════

STEP 1: Market State
  Current LOB:
    BIDs: 99.95 (200), 99.90 (500), 99.80 (300)
    ASKS: 100.05 (400), 100.10 (300), 100.20 (500)
  
  Best Bid: 99.95
  Best Ask: 100.05
  Mid Price: 100.00
  Spread: 0.10

STEP 2: Random Trader Orders
  Random Trader #1 decides to buy
    └─ Submits: BUY 50 @ 100.08 (willing to pay up)
  
  Random Trader #2 decides to wait
    └─ No order

STEP 3: Momentum Trader Orders
  Price rose 0.5% → Momentum trader buys
    └─ Submits: BUY 100 @ 100.15 (market buy, very aggressive)

STEP 4: Market Maker Quotes
  MM estimates fair value = 100.00
  MM quotes: BID 99.95, ASK 100.05
    └─ MM willing to buy 500 @ 99.95
    └─ MM willing to sell 500 @ 100.05

STEP 5: Exchange Matching
  Process orders in sequence:
  
  a) Random Trader BUY 50 @ 100.08
     Crosses asks at 100.05 (best ask)
     ✓ EXECUTE: Random trader buys 50 @ 100.05 from MM
     Remaining asks: [100.05 (250), 100.10 (300), ...]
  
  b) Momentum Trader BUY 100 @ 100.15
     Crosses asks at 100.05 (remaining)
     ✓ EXECUTE: Momentum buys 100 @ 100.05 from MM
     Remaining asks: [100.10 (300), 100.20 (500), ...]
  
  c) MM new bid @ 99.95
     No one immediately selling (order book is static)
     └─ Sits in book

STEP 6: Portfolio Updates
  Market Maker:
    Inventory: Was 0, now -150 (sold 50+100)
    Cash: +100.05*50 + 100.05*100 = +$10,005 collected
    Position: SHORT 150 shares (vulnerable to price rise)
  
  Random Trader #1:
    Inventory: +50 shares
    Cash: -$5,002.50
  
  Momentum Trader:
    Inventory: +100 shares
    Cash: -$10,005

STEP 7: Metrics Recording
  - Trade Log: Record the 2 executions
  - Portfolio Snapshots: Save current P&L
  - Market Data: Save bid/ask/spread/volume

RESULT FOR TICK 100:
  Trades: 2
  MM realized PnL: +$0 (spread captured when the position closes)
  MM unrealized PnL: ±(100.00 - 100.05) * 150 = -$7.50 (short 150 at avg 100.05)
  
  ═════════════════════════════════════════════════════════════
  
NEXT TICK: Price moves, traders react, market maker adjusts quotes...
```

---

## Running Your First Experiment

### Experiment: Does Inventory Management Help?

**Hypothesis**: Market makers with inventory limits should have lower max drawdown

**Setup**:
```python
# experiments/test_inventory_impact.py

from market_maker import MarketMaker
from simulation import Simulator
from traders import RandomTrader, MomentumTrader

# Scenario 1: No inventory limit
mm_unlimited = MarketMaker(max_inventory=999999)

sim1 = Simulator(
    market_maker=mm_unlimited,
    traders=[RandomTrader(), RandomTrader(), MomentumTrader()],
    num_ticks=5000,
    seed=42
)
result1 = sim1.run()

# Scenario 2: With inventory limit
mm_limited = MarketMaker(max_inventory=1000)

sim2 = Simulator(
    market_maker=mm_limited,
    traders=[RandomTrader(), RandomTrader(), MomentumTrader()],
    num_ticks=5000,
    seed=42
)
result2 = sim2.run()

# Compare
print("Without limit:")
print(f"  Sharpe Ratio: {result1.sharpe_ratio:.2f}")
print(f"  Max Drawdown: {result1.max_drawdown:.2%}")
print(f"  Final P&L: ${result1.final_pnl:.2f}")

print("\nWith limit:")
print(f"  Sharpe Ratio: {result2.sharpe_ratio:.2f}")
print(f"  Max Drawdown: {result2.max_drawdown:.2%}")
print(f"  Final P&L: ${result2.final_pnl:.2f}")

# Expected: With limit → Better Sharpe, lower drawdown, similar PnL
```

Run it:
```bash
python experiments/test_inventory_impact.py
```

---

## Common Experiments To Run

### 1. Optimal Spread Search

**Question**: What spread maximizes Sharpe ratio?

```python
spreads = [0.05, 0.10, 0.15, 0.20, 0.30, 0.50]
results = []

for spread in spreads:
    mm = MarketMaker(base_spread=spread)
    sim = Simulator(market_maker=mm, num_ticks=5000)
    result = sim.run()
    results.append({
        'spread': spread,
        'sharpe': result.sharpe_ratio,
        'max_dd': result.max_drawdown,
        'captures': result.avg_spread_captured
    })

# Plot: spread vs Sharpe ratio
```

### 2. Adverse Selection Impact

**Question**: How much does informed trading hurt the MM?

```python
# Without informed traders
sim1 = Simulator(informed_count=0, num_ticks=5000)
result1 = sim1.run()

# With informed traders
sim2 = Simulator(informed_count=3, num_ticks=5000)
result2 = sim2.run()

# Compare Sharpe ratios
print(f"Without informed: Sharpe = {result1.sharpe_ratio:.2f}")
print(f"With informed: Sharpe = {result2.sharpe_ratio:.2f}")
print(f"Cost of adverse selection: {result1.sharpe_ratio - result2.sharpe_ratio:.2f}")
```

### 3. Volatility Regime Analysis

**Question**: Does higher volatility reduce MM profitability?

```python
volatilities = [0.005, 0.01, 0.02, 0.05, 0.10]

for vol in volatilities:
    sim = Simulator(market_volatility=vol, num_ticks=5000)
    result = sim.run()
    print(f"Vol {vol*100:.1f}%: Sharpe = {result.sharpe_ratio:.2f}")
```

Expected finding:
```
Vol  0.5%: Sharpe = 2.45  (low vol → easy money)
Vol  1.0%: Sharpe = 1.95
Vol  2.0%: Sharpe = 1.45  (medium vol → balanced)
Vol  5.0%: Sharpe = 0.85  (high vol → risky)
Vol 10.0%: Sharpe = 0.32  (very high vol → barely profitable)
```

---

## Debugging Tips

### Problem: MM losing money every tick

**Checklist**:
1. Is the fair value estimate correct?
   ```python
   print(f"Fair value: {fair_value}, Bid: {bid}, Ask: {ask}")
   # Should be: Fair ≈ (Bid + Ask) / 2
   ```

2. Is the spread too narrow?
   ```python
   # Try widening: config.base_spread = 0.50 (was 0.20)
   ```

3. Is there too much adverse selection?
   ```python
   # Reduce informed traders
   # Or increase spread to compensate
   ```

### Problem: MM accumulates huge inventory

**Checklist**:
1. Is `inventory_scaling` enabled?
   ```python
   # config.yaml
   market_maker:
     quoting:
       inventory_scaling: true  # Must be true
   ```

2. Is `max_inventory` reasonable?
   ```python
   # Should be 2-5% of typical daily volume
   # If average trades are 100 shares, set max_inventory = 5000
   ```

### Problem: Simulation crashes

**Checklist**:
1. Check that initial cash is sufficient
   ```python
   # If MM tries to buy 1000 @ $100 = $100k
   # MM needs initial_cash > $100k
   ```

2. Verify order prices are positive
   ```python
   assert bid > 0 and ask > 0
   ```

---

## Next Steps

1. **Read ARCHITECTURE.md** for detailed design
2. **Run examples/** to see working code
3. **Modify config/simulation.yaml** to experiment
4. **Write your own trader** in traders/
5. **Create an experiment** to test hypothesis

---

## Key Takeaways

### The Market-Making Problem
```
Maximize:  Spread Captured × Number of Trades
           ─────────────────────────────────────
Subject to: Inventory Risk, Adverse Selection Risk, Capital Constraints
```

### The Core Tradeoff
```
Wider spread  →  Higher profit per trade, but fewer trades, less risk
Tighter spread  →  Lower profit per trade, but more trades, more risk
```

### Success Factors
1. **Accurate fair value estimation** (understand true price)
2. **Intelligent inventory management** (don't accumulate toxic positions)
3. **Risk controls** (protect capital)
4. **Order flow understanding** (know which trades are risky)

---

## Quick Reference: Key Commands

```bash
# Run simulation
python examples/basic_simulation.py

# Run tests
pytest tests/

# Run specific experiment
python experiments/test_inventory_impact.py

# Profile performance
python -m cProfile -s cumtime simulation/simulator.py

# Generate report
python analytics/generate_report.py --results ./results/latest
```

---

## Still Confused?

Start with this minimal example:

```python
# minimal_example.py

from exchange import Exchange, Order, OrderSide
from market_maker import MarketMaker
from traders import RandomTrader
from simulation import Simulator

# Create 5 random traders
traders = [RandomTrader(f"RAND_{i}", initial_cash=50000) for i in range(5)]

# Create market maker
mm = MarketMaker("MM", initial_cash=100000)

# Run simulation
sim = Simulator(
    exchange=Exchange(),
    traders=traders,
    market_maker=mm,
    num_ticks=1000,
    seed=42
)

results = sim.run()

print(f"Final Portfolio Value: ${results.final_portfolio_value:.2f}")
print(f"Sharpe Ratio: {results.sharpe_ratio:.2f}")
print(f"Max Drawdown: {results.max_drawdown:.2%}")
print(f"Total Trades: {len(results.trades)}")
```

Run with:
```bash
python minimal_example.py
```

This will give you confidence that the system works before diving deep.

---

**Good luck! This is an exciting research area. Have fun exploring.** 🚀

