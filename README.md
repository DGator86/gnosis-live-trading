# Gnosis Live Trading System

🤖 **Production-ready live paper trading system with real-time data streaming, intelligent regime detection, and web dashboard monitoring.**

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Alpaca Markets](https://img.shields.io/badge/Alpaca-Markets-brightgreen)](https://alpaca.markets/)

## 🎯 Overview

A complete algorithmic trading system featuring:

- **Live Trading Bot** - WebSocket-based execution engine with Alpaca Markets integration
- **Regime Detection** - Multi-method market classification for intelligent agent activation
- **Web Dashboard** - Real-time monitoring with WebSocket updates
- **Risk Management** - Multi-layer portfolio protection with circuit breakers
- **Episodic Memory** - Learning system that improves from past trades

## ✨ Key Features

### 🔄 Real-Time Trading
- **WebSocket Streaming**: 1-minute bar aggregation from Alpaca
- **Position Management**: Full lifecycle tracking (entry/update/exit)
- **State Persistence**: Crash recovery with JSON-based state files
- **Order Execution**: Paper and live trading modes

### 🧠 Intelligent Agent System
- **5 Specialized Agents**:
  - Hedge (always active) - Portfolio protection
  - Liquidity (always active) - Market microstructure
  - Sentiment (always active) - Behavioral signals
  - Wyckoff (conditional) - Accumulation/distribution in trends
  - Markov HMM (conditional) - State-based predictions in clear regimes

- **Dynamic Consensus**: 2-vote minimum, scales with active agents (3-5)
- **Regime-Based Activation**: Agents activate only in suitable market conditions

### 📊 Market Regime Detection
- **4 Detection Methods**:
  1. Volatility regime (annualized realized vol)
  2. Trend strength (momentum + regression)
  3. Range detection (ATR + Bollinger bands)
  4. Hidden Markov Model (5-state probabilistic)

- **Regime States**: `trending_up`, `trending_down`, `ranging`, `volatile`, `calm`

### 🛡️ Risk Management
- **Position-Level**:
  - Dynamic stop-loss: 2% default (adjusts for confidence/volatility)
  - Take-profit: 4% (2:1 reward:risk ratio)
  - Time stops: Auto-exit after 24 bars
  
- **Portfolio-Level**:
  - Max 3 concurrent positions
  - Max 15% per position
  - Max 30% total portfolio risk
  - -5% daily loss limit
  
- **Circuit Breakers**:
  - -10% max drawdown protection
  - Volatility-adjusted position sizing (inverse relationship)

### 🖥️ Web Dashboard
- **Real-time Updates**: WebSocket streaming of all trading events
- **Portfolio Monitor**: Live equity, PnL, win rate
- **Position Tracker**: Open positions with unrealized P&L
- **Agent Votes**: Visual display of all agent signals
- **Trade History**: Last 20 trades with entry/exit details
- **Regime Display**: Current market state with confidence
- **Auto-Reconnect**: Fallback to REST API if WebSocket fails

## 🚀 Quick Start

### Installation

```bash
# Clone repository
git clone https://github.com/DGator86/gnosis-live-trading.git
cd gnosis-live-trading

# Install dependencies
pip install -r requirements.txt

# Set up Alpaca API credentials
cat > .env << EOF
ALPACA_API_KEY=your_key_here
ALPACA_SECRET_KEY=your_secret_here
EOF
```

Get free Alpaca paper trading keys at: https://alpaca.markets/

### Running the System

**Option 1: Bot Only (Console Output)**
```bash
python start_paper_trading.py
```

**Option 2: Bot + Dashboard (Recommended)**
```bash
python start_with_dashboard.py
# Open: http://localhost:8080
```

### Configuration

```python
# In start_paper_trading.py or start_with_dashboard.py
bot = LiveTradingBot(
    symbol="SPY",           # Trading symbol
    bar_interval="1Min",    # Bar aggregation interval
    enable_memory=True,     # Use episodic memory
    enable_trading=False,   # DRY RUN (set True to trade)
    paper_mode=True         # Paper account (always True for testing)
)
```

## 📁 Project Structure

```
gnosis-live-trading/
├── gnosis/
│   ├── trading/              # Live trading components
│   │   ├── live_bot.py       # Main trading bot (16.7 KB)
│   │   ├── position_manager.py  # Position lifecycle (11.9 KB)
│   │   └── risk_manager.py   # Risk controls (9.1 KB)
│   ├── regime/               # Market regime detection
│   │   └── detector.py       # Multi-method classifier (12.2 KB)
│   ├── dashboard/            # Web monitoring interface
│   │   └── dashboard_server.py  # FastAPI + HTML/JS (21.5 KB)
│   ├── engines/              # Agent implementations
│   │   ├── hedge_v0.py
│   │   ├── liquidity_v0.py
│   │   ├── sentiment_v0.py
│   │   ├── wyckoff_v0.py
│   │   └── markov_regime_v0.py
│   └── memory/               # Episodic memory system
│       └── trading_memory.py
├── start_paper_trading.py    # Bot launcher
├── start_with_dashboard.py   # Bot + Dashboard launcher
├── LIVE_TRADING.md           # Comprehensive documentation
└── requirements.txt          # Python dependencies
```

## 📊 Example Output

### Console (Bot)
```
============================================================
🤖 Live Trading Bot Initialized
   Symbol: SPY
   Interval: 1Min
   Memory: ✅
   Trading: ❌ (dry run)
   Mode: 📄 PAPER
============================================================

⏰ 2024-11-03 14:32:00 | SPY @ $580.23
📊 Regime: trending_up (conf=0.85, trend=+0.62)
   ✅ Wyckoff active: markup
   ✅ Markov active: trending_up
🗳️  Votes: {-1: 0, 0: 2, 1: 3}
   Decision: 1 (conf=0.72, size=0.12)
🧠 Memory: 5 recalls, win rate=68.0%
```

### Dashboard (Browser)
- Real-time portfolio stats with color-coded PnL
- Live positions with unrealized P&L updates
- Agent vote cards showing signals and confidence
- Trade history table with entry/exit/reason
- Regime badge with trend strength and volatility

## 🧪 Testing

All components include built-in test suites:

```bash
# Test regime detector
python gnosis/regime/detector.py

# Test position manager
python gnosis/trading/position_manager.py

# Test risk manager  
python gnosis/trading/risk_manager.py

# Test dashboard server (standalone)
uvicorn gnosis.dashboard.dashboard_server:app --reload --port 8080
```

## 📈 Performance & Risk

**Risk Parameters:**
- Capital: $30,000 (default, configurable)
- Max position size: 15% of capital (~$4,500)
- Stop-loss: 2% (dynamic, max 5%)
- Take-profit: 4% (2:1 R:R)
- Max drawdown: 10%
- Daily loss limit: 5%

**Position Sizing:**
- Base size = confidence × 15%
- Volatility adjustment: Inverse scaling (high vol → smaller size)
- Heat reduction: Decreases 15% per existing position
- Range: 1% to 15% of capital

## 🔒 Safety Features

- ✅ Paper trading by default
- ✅ DRY RUN mode (no actual orders unless explicitly enabled)
- ✅ State persistence for crash recovery
- ✅ Circuit breakers for drawdown protection
- ✅ Daily loss limits
- ✅ Position heat management
- ✅ Warm-up period (50 bars minimum)

## 📚 Documentation

- **[LIVE_TRADING.md](./LIVE_TRADING.md)** - Complete technical documentation
- **[Alpaca API Docs](https://alpaca.markets/docs/)** - Market data & trading
- **[Wyckoff Method](https://school.stockcharts.com/doku.php?id=market_analysis:the_wyckoff_method)** - Accumulation/distribution
- **[Hidden Markov Models](https://en.wikipedia.org/wiki/Hidden_Markov_model)** - Regime detection

## ⚠️ Important Notes

- **Paper Trading**: This system is configured for paper trading only
- **Testing Required**: Always test thoroughly before considering live trading
- **Risk Disclosure**: Trading involves risk of loss. Use at your own discretion
- **Market Hours**: US stock market operates 9:30am-4pm ET
- **Data Requirements**: Requires 50+ bars before making trading decisions

## 🛠️ Requirements

- Python 3.12+
- Alpaca Markets API credentials (free paper account)
- Internet connection for WebSocket streaming
- Modern web browser for dashboard

## 📊 Production Roadmap

**Completed:**
- ✅ Live data streaming (Alpaca WebSocket)
- ✅ Position management with persistence
- ✅ Multi-layer risk controls
- ✅ Regime detection with conditional agents
- ✅ Episodic memory integration
- ✅ Web dashboard monitoring
- ✅ Paper trading execution

**Future Enhancements:**
- ⬜ Order execution confirmation & reconciliation
- ⬜ Slippage modeling and tracking
- ⬜ Multi-symbol portfolio support
- ⬜ Comprehensive backtesting infrastructure
- ⬜ Docker containerization
- ⬜ Cloud deployment (AWS/GCP)
- ⬜ Advanced alerting (email/SMS/Slack)
- ⬜ Performance analytics dashboard

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Make your changes with tests
4. Submit a pull request

## 📄 License

MIT License - see LICENSE file for details

## 🙏 Acknowledgments

- **Alpaca Markets** - Real-time market data and trading API
- **FastAPI** - Modern web framework for dashboard
- **Wyckoff Method** - Accumulation/distribution analysis
- **Hidden Markov Models** - Regime detection framework

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/DGator86/gnosis-live-trading/issues)
- **Documentation**: [LIVE_TRADING.md](./LIVE_TRADING.md)
- **Alpaca Support**: https://alpaca.markets/support

---

**⚡ Built for traders who value intelligent risk management and data-driven decision making.**
