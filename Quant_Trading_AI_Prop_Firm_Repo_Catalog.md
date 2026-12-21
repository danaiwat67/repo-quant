# 📚 Quant Trading, AI Research & Prop Firm

**บันทึกสรุปการสนทนา | 17 ธันวาคม 2569**

เป้าหมายของคุณ: เรียน Quant Research ตั้งแต่พื้นฐาน คิดกลยุทธ์ด้วยตัวเอง สร้างทีม AI Agents และพัฒนาระบบทดสอบสำหรับ Forex/CFD, Gold, Crypto และ FTMO $10,000 แบบ Swing

---

## 1. awesome-claude-trading คืออะไร?

**GitHub:** [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading)

**awesome-claude-trading คือ Repository สำหรับเรียนรู้ Quantitative Trading ตั้งแต่พื้นฐานจนถึงการสร้างระบบเทรดด้วย AI** ครับ

ไม่ใช่แค่รวมลิงก์ แต่มีหลักสูตร ตัวอย่างโค้ด กลยุทธ์ งานวิจัย และเครื่องมือสำหรับทำ Quant Research โดยเฉพาะ

- แผนเรียน 30 วัน และ Learning Map แบบ Stage 0–7
- กลยุทธ์ 44 แนวคิดจากงานวิจัย
- ตัวอย่าง Python Backtest 13 ตัวตามคู่มือ Code
- Prompts, Skills, MCP และ Agents สำหรับ Claude
- Backtesting, Risk Management และแนวทาง Paper Trading

คุณสามารถให้ Codex หรือ Hermes ช่วยเรียนและรันโค้ดได้เช่นกัน แต่คำสั่งเฉพาะ Claude Code อาจต้องปรับ และ Repo นี้เป็นโครงการชุมชน ไม่ใช่หลักสูตรทางการของ Anthropic

### 1. ภายใน Repo มีอะไรบ้าง?

| ส่วน | สิ่งที่เรียน |
|---|---|
| [learning-map](https://github.com/RitOnchain/awesome-claude-trading/blob/main/learning-map/README.md) | Roadmap และเกณฑ์วัดความเข้าใจ |
| [30-day-plan](https://github.com/RitOnchain/awesome-claude-trading/blob/main/learning-map/30-day-plan.md) | แผน 30 วัน วันละหนึ่งชั่วโมง |
| [foundations](https://github.com/RitOnchain/awesome-claude-trading/blob/main/foundations/README.md) | Probability, Statistics, Time Series, ML, Options |
| [strategies](https://github.com/RitOnchain/awesome-claude-trading/blob/main/strategies/README.md) | คลังกลยุทธ์ 44 แนวคิดจากงานวิจัย |
| [code](https://github.com/RitOnchain/awesome-claude-trading/blob/main/code/README.md) | Python backtests และ qtlib.py |
| [backtesting](https://github.com/RitOnchain/awesome-claude-trading/tree/main/backtesting) | ปัญหาที่พบบ่อย, Metrics, Checklist |
| [risk](https://github.com/RitOnchain/awesome-claude-trading/tree/main/risk) | Position sizing, Kelly, Drawdown, Risk of Ruin |
| [claude](https://github.com/RitOnchain/awesome-claude-trading/blob/main/claude/README.md) | Prompts, Workflows, MCP, Skills, Agents, Guardrails |
| [onchain](https://github.com/RitOnchain/awesome-claude-trading/blob/main/onchain/README.md) | Funding, Basis, DeFi, AMM, MEV, Prediction Markets |
| [interview-prep](https://github.com/RitOnchain/awesome-claude-trading/blob/main/interview-prep/README.md) | เตรียมสัมภาษณ์ Quant |
| [tools](https://github.com/RitOnchain/awesome-claude-trading/tree/main/tools) | แหล่งข้อมูล, APIs, Libraries, หนังสือและคอร์ส |
| [glossary.md](https://github.com/RitOnchain/awesome-claude-trading/blob/main/glossary.md) | คำศัพท์ Quant |

### 2. หลักสูตรการเรียน (Learning Map)

| Stage | หัวข้อ | เวลาที่ผู้จัดทำหลักสูตรประมาณไว้ |
|---|---|---|
| 0 | Orientation — Systematic Trading และ Edge | 1 วัน |
| 1 | คณิตศาสตร์และสถิติ | 2 สัปดาห์ |
| 2 | ตลาดการเงินและข้อมูล | 1 สัปดาห์ |
| 3 | กลยุทธ์ | 2 สัปดาห์ |
| 4 | Backtesting อย่างถูกต้อง | 1 สัปดาห์ |
| 5 | Risk และ Position Sizing | 1 สัปดาห์ |
| 6 | AI Research Desk | 1 สัปดาห์ |
| 7 | Paper Trading และติดตามผล | ต่อเนื่อง |

ทางเลือกแบบเร่งรัด: แผน 30 วัน แบ่งเป็นสัปดาห์ Probability → Statistics/Python → Strategies → Backtesting/Risk/AI; สำหรับเวลา 30–60 นาที/วัน อาจใช้เวลามากกว่าแผนต้นฉบับได้ ให้เลื่อนตามความเข้าใจ ไม่ใช่เพียงทำเครื่องหมายว่าจบบทแล้ว

### 3. คณิตศาสตร์และสถิติ (Foundations)

#### Probability

- Bayes
- Expected Value
- Variance
- Distribution
- Fat Tails
- Correlation

#### Statistics

- LLN
- CLT
- Confidence Interval
- t-stat
- Regression
- Multiple Testing

#### Time Series

- Simple/Log Return
- Autocorrelation
- Mean Reversion
- Volatility Clustering
- GARCH

#### Machine Learning

- Overfitting
- Bias–Variance
- Regularization
- PCA
- Validation

#### Options

- Payoff
- Black-Scholes
- Greeks
- Implied Volatility


### 4. กลยุทธ์ทั้งหมด 44 กลยุทธ์

| ประเภท | จำนวน |
|---|---:|
| Equities | 20 |
| Multi-Asset | 7 |
| Commodities | 3 |
| Forex / Currencies | 4 |
| Options & Volatility | 3 |
| Cryptocurrency | 3 |
| Market Microstructure & HFT | 4 |
| **รวม** | **44** |

แต่ละกลยุทธ์มีแนวคิด เหตุผลที่อาจได้ผล กฎ ข้อจำกัด และแหล่งอ้างอิงงานวิจัย ไม่ใช่สัญญาณซื้อขายที่รับรองผลกำไร

**Equities (20)**

1. Cross-Sectional Momentum
2. Short-Term Reversal
3. Value
4. Size Factor
5. Low Volatility
6. Betting Against Beta
7. Quality / Gross Profitability
8. Piotroski F-Score
9. Accrual Anomaly
10. Asset Growth
11. 52-Week High Momentum
12. Post-Earnings Announcement Drift
13. Earnings Announcement Premium
14. Residual Momentum
15. Sector Momentum
16. Turn-of-the-Month Effect
17. Overnight vs Intraday Returns
18. Pairs Trading
19. PCA Statistical Arbitrage
20. Short-Interest Signal

**Multi-Asset (7)**

21. Time-Series Momentum
22. Trend-Filter Asset Allocation
23. Dual Momentum
24. Value + Momentum
25. Risk Parity
26. Volatility-Managed Portfolio
27. Halloween Effect

**Commodities (3)**

28. Commodity Carry
29. Commodity Momentum
30. Commodity Skewness

**Currencies (4)**

31. FX Carry
32. Dollar Carry
33. Currency Momentum
34. Currency Value (PPP)

**Options & Volatility (3)**

35. Volatility Risk Premium
36. VIX Futures Basis
37. Dispersion Trading

**Crypto (3)**

38. Crypto Trend Following
39. Crypto Factors
40. Funding-Rate Carry

**Microstructure & HFT (4)**

41. Market Making
42. Order-Book Imbalance
43. Optimal Execution
44. Prediction-Market Mispricing

ทุกกลยุทธ์เป็นสมมติฐานที่ต้องตรวจสอบ ไม่ได้พิสูจน์ว่าปัจจุบันมี Alpha ที่ทำกำไรหลังต้นทุน

### 5. Python Backtesting — มีโค้ดอะไรให้รันบ้าง?

| ไฟล์ | กลยุทธ์ |
|---|---|
| momentum_cross_sectional.py | Cross-sectional momentum |
| short_term_reversal.py | Short-term reversal |
| low_volatility.py | Low volatility |
| betting_against_beta.py | Betting against beta |
| pairs_trading.py | Pairs trading |
| turn_of_month.py | Calendar effect |
| overnight_vs_intraday.py | Overnight/intraday |
| time_series_momentum.py | Trend following |
| gtaa_trend_filter.py | Asset allocation |
| dual_momentum.py | Dual momentum |
| risk_parity.py | Risk parity |
| volatility_targeting.py | Volatility targeting |
| crypto_trend.py | Crypto trend |

ใช้ Backtesting Engine ร่วมกันชื่อ `qtlib.py` โดยคู่มือระบุว่ารองรับ:

- ✅ ดาวน์โหลดข้อมูลจาก Yahoo Finance
- ✅ จำลอง Synthetic Data แบบ Offline
- ✅ จำลองคำสั่งหลังเกิด Signal (Next-bar execution)
- ✅ หัก Transaction Costs แบบง่าย
- ✅ แสดงผล Gross และ Net พร้อม Holdout 30% ช่วงท้าย
- ✅ สร้างกราฟ Equity Curve

**ข้อจำกัด:** เน้น Daily Bars และ Cost Model แบบง่าย จึงเหมาะกับการเรียน ไม่ใช่ Production Execution Engine หรือ FTMO Rule Engine ที่ตรวจ Equity แบบ Intraday ได้ครบ

หมายเหตุ: หน้า Strategy Library บางเวอร์ชันกล่าวถึง 14 ตัว แต่คู่มือ code ระบุและแจกแจง 13 ตัว จึงยึดจำนวน 13 จากรายการไฟล์ที่ตรวจสอบ

ตัวอย่างรันใน PowerShell บน Windows (หลังมี Git และ Python):

```powershell
git clone https://github.com/RitOnchain/awesome-claude-trading
cd awesome-claude-trading
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r code/requirements.txt
.venv\Scripts\python.exe code/strategies/time_series_momentum.py --synthetic
```

คำสั่งนี้อ้างอิงคู่มือ แต่ยังไม่ได้รันจริงบนเครื่องของผู้ใช้

### 6. เครื่องมือ Claude Code

- `/learn` — เรียนตามระดับ
- `/explain` — อธิบายแนวคิด/กลยุทธ์
- `/backtest` — เปลี่ยนแนวคิดเป็น specification และ backtest
- `/quiz` — ทดสอบความเข้าใจ
- `/critique` — ตรวจข้อผิดพลาด/วิจารณ์ผล

### 7. เว็บไซต์ที่เกี่ยวข้อง

- [hft.md](https://hft.md) — บทเรียน Quant และสูตรแบบ interactive
- [hft.md/books](https://hft.md/books) — คลังรายชื่อหนังสือ
- [hft.md/questions](https://hft.md/questions) — โจทย์สัมภาษณ์
- [quants.md](https://quants.md) — MCP, Skills, Agents, Hooks และเครื่องมือ AI Quant

### 8. มีเนื้อหาการประเมินกลยุทธ์อะไรบ้าง?

| Metric | ใช้วัดอะไร |
|---|---|
| CAGR | ผลตอบแทนทบต้นต่อปี |
| Volatility | ความผันผวน |
| Sharpe Ratio | ผลตอบแทนส่วนเกินเทียบความผันผวน |
| Sortino Ratio | ผลตอบแทนเทียบความเสี่ยงขาลง |
| Maximum Drawdown | การลดลงมากที่สุดจากจุดสูงสุด |
| Calmar Ratio | ผลตอบแทนเทียบ Maximum Drawdown |
| Alpha & Beta | ผลตอบแทนส่วนเกินและความไวต่อตลาด |
| VaR | ควอนไทล์ของการขาดทุน |
| Expected Shortfall | ค่าเฉลี่ยการขาดทุนในส่วนหาง |
| T-statistic | หลักฐานนัยสำคัญทางสถิติ |
| Turnover | ปริมาณการปรับพอร์ต |
| Hit Rate | สัดส่วนการเทรดที่ชนะ |
| Skewness | ความเบ้ของการแจกแจง |

อ่านเพิ่มเติม: [Metrics](https://github.com/RitOnchain/awesome-claude-trading/blob/main/backtesting/metrics.md) | [Backtesting Pitfalls](https://github.com/RitOnchain/awesome-claude-trading/blob/main/backtesting/pitfalls.md)

### 9. Risk Management

- Position Sizing
- Kelly Criterion
- Risk of Ruin
- Drawdown Management
- Volatility Targeting
- Diversification
- Crash Risk

### 10. AI Quant Research Workflow

```text
Research Idea / Paper
         ↓
Strategy Specification
         ↓
Python Backtest
         ↓
Walk-Forward Analysis
         ↓
Independent AI Review
         ↓
Paper Trading
         ↓
Performance Review
```

### 11. Crypto และ On-chain Quant

- Funding Rate และ Basis Trading
- DeFi และ Automated Market Making (AMM)
- MEV
- On-chain Data
- Prediction Markets

### 12. Quant Interview Preparation

| สัปดาห์ | เนื้อหา |
|---|---|
| 1 | Probability & Expected Value |
| 2 | Bayes & Combinatorics |
| 3 | Mental Mathematics |
| 4 | Market Making & Trading Games |
| 5 | Statistics, Regression & Coding |
| 6 | Mock Interview |

### ความเห็นของผมสำหรับคุณ

| ด้าน | คะแนนประเมินโดยประมาณ |
|---|:---:|
| เรียน Quant จากพื้นฐาน | 9/10 |
| Quant Research | 8/10 |
| เรียนรู้กลยุทธ์ | 9/10 |
| Backtesting | 8/10 |
| AI Agent Integration | 9/10 |
| Automated Forward Testing | 5/10 |
| Production Trading System | 4/10 |
| เตรียมสัมภาษณ์ Quant | 8/10 |

คะแนนนี้เป็นความเห็นจากเอกสาร ไม่ใช่ผล Benchmark หรือการทดสอบระบบจริง

---

## 2. มี Forward Testing ไหม?

**มีแนวทางสอนครับ แต่ยังไม่ยืนยันว่ามี Forward Testing Engine อัตโนมัติพร้อมใช้งานใน Repo เอง**

| วิธีทดสอบ | สิ่งที่มีใน awesome-claude-trading |
|---|---|
| Backtesting | ✅ มีตัวอย่าง Python |
| In-Sample | ✅ มีแนวทางพัฒนากลยุทธ์ |
| Out-of-Sample | ✅ มี Holdout |
| Walk-Forward Analysis | ✅ มีบทเรียนและ Workflow |
| Forward Testing / Paper Trading | ✅ มีแนวทางและลิงก์เครื่องมือ |
| Automated Forward Test 24/7 | ยังไม่พบระบบสำเร็จรูปใน Repo |
| Live Trading Bot | ไม่ใช่วัตถุประสงค์หลัก |

### Forward Test กับ Walk-Forward ต่างกันอย่างไร?

| วิธี | ข้อมูลและสิ่งที่ต้องตรวจ |
|---|---|
| Backtest | ประวัติศาสตร์ จำลอง signal, fills, ค่าธรรมเนียมและ P&L |
| In-Sample | ข้อมูลที่ใช้พัฒนา/ปรับโมเดล |
| Out-of-Sample | ข้อมูลที่ไม่ได้ใช้ปรับโมเดล |
| Walk-Forward | ฝึกในช่วงอดีต แล้วประเมินช่วงถัดไปหลายรอบ |
| Monte Carlo / Stress Test | จำลองเส้นทางผลตอบแทนหรือเปลี่ยนสมมติฐาน เช่น costs, execution, regimes |
| Forward/Paper Test | ใช้ข้อมูลตลาดใหม่ตามเวลาเดินจริงกับสถานะจำลอง |
| Live Execution | การส่งคำสั่งจริงหรือบัญชีที่บริษัทกำหนด มีความเสี่ยงและข้อกำหนดเพิ่มเติม |

### Repo สำหรับ Backtesting และ Forward Testing

| Repository | หน้าที่ |
|---|---|
| [QuantConnect/LEAN](https://github.com/QuantConnect/Lean) | Algorithmic Trading Engine แบบหลายสินทรัพย์ สำหรับ Python/C# |
| [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) | Crypto Backtesting และ dry-run วอลเล็ตจำลอง |
| [MZYXPLX/claude-paper-trader](https://github.com/MZYXPLX/claude-paper-trader) | ทดลองเปรียบเทียบ AI กับ baseline ด้วยราคาตลาดใหม่และเงินจำลอง |

### สิ่งที่ต้องตรวจใน Backtest

- Return: CAGR, gross/net, expectancy, payoff
- Risk: Volatility, Max Drawdown, Calmar, Sortino, VaR, Expected Shortfall, skewness
- Statistical evidence: Sharpe, t-stat, confidence intervals, alpha/beta, comparison with baseline
- Execution: Turnover, commissions, spread, slippage, liquidity, rejected/partial fills
- Bias: Look-ahead, survivorship, bad data, data snooping, multiple testing, repeated holdout access, hidden leverage, non-stationarity

Forward testing เป็นขั้นตอนเพิ่มเติมจาก Backtest และ Walk-Forward ไม่ใช่ชื่อเดียวกัน รายการ awesome-claude-trading สอน Workflow แต่ไม่ได้ยืนยันว่ามีระบบ forward test อัตโนมัติพร้อมใช้ครบ

---

## 3. เรียนจบแล้วเป็น Quant Trader ได้เลยไหม?

**ยังไม่ถึงขั้นเป็น Quant Trader มืออาชีพทันทีครับ** แต่เป็นพื้นฐานที่ดีสำหรับก้าวไปสู่ Retail Quant Trader

| ทักษะ | ความครอบคลุมโดยประมาณ |
|---|---|
| Probability & Statistics | พื้นฐาน–กลาง |
| Financial Mathematics | พื้นฐาน–กลาง |
| Python for Quant | พื้นฐาน–กลาง |
| Quant Strategies | กลาง |
| Backtesting | กลาง |
| Risk Management | พื้นฐาน–กลาง |
| Portfolio Optimization | พื้นฐาน |
| AI-assisted Research | กลาง |
| Production Trading / Execution | จำกัด |

### สิ่งที่ต้องเรียนเพิ่มเพื่อไปสู่บริษัท Quant ระดับสูง

- Linear Algebra และ Calculus
- Advanced Probability & Statistics
- Econometrics และ Stochastic Processes
- Machine Learning, Numerical Methods และ Optimization
- Market Microstructure และ Execution
- High-Performance Computing
- Research Methodology และการทำวิจัยเอง

### แผนเรียนที่คุยกัน (30–60 นาทีต่อวัน)

| ช่วง | กิจกรรม |
|---|---|
| เดือนที่ 1–2 | เรียนจาก awesome-claude-trading |
| เดือนที่ 3–4 | ศึกษาหนังสือ Hands-On Financial Trading with Python และลงมือเขียนโค้ด |
| เดือนที่ 5–6 | อ่าน Research Papers และพัฒนาสมมติฐานเอง |
| เดือนที่ 7–9 | ทดลองสร้าง Quant Research Lab ด้วย Hermes |
| เดือนที่ 10–12 | พัฒนา Backtest และ Forward Test อัตโนมัติ |

เป็นเพียงแผนเวลาประมาณ ไม่ใช่การรับประกันว่าจะมีความเชี่ยวชาญหรือมีผลกำไรภายในเวลานั้น

### เรียนเสร็จแล้วเทรดเลยได้ไหม?

เริ่มบัญชี **Demo / Paper Trading** เพื่อฝึกและทดสอบด้วยข้อมูลตลาดใหม่ได้ แต่การจบบทเรียนไม่ใช่หลักฐานว่ากลยุทธ์พร้อมสำหรับเงินจริง (I'm not a financial advisor.)

```text
Strategy Development
       ↓
Backtesting
       ↓
Out-of-Sample Testing
       ↓
Walk-Forward Analysis
       ↓
Monte Carlo / Stress Test
       ↓
Forward Test (Demo / Paper)
       ↓
Human Review
```

### Checklist สำหรับประเมินความพร้อมของระบบ

- [ ] อธิบายสมมติฐานและที่มาของ Trading Edge ได้
- [ ] ตรวจสอบโค้ดกลยุทธ์และข้อมูลได้
- [ ] ตรวจ Look-Ahead Bias และ Survivorship Bias
- [ ] มีผล OOS และ Walk-Forward ที่ไม่ปนเปื้อน
- [ ] รวมต้นทุน Slippage, Spread, Commission, Swap
- [ ] มี Benchmark และผล Stress Testing
- [ ] มี Forward Test เพื่อเปรียบเทียบกับ Backtest
- [ ] มี Risk Management และกฎหยุดระบบ
- [ ] ผ่านการทบทวนอิสระ

---

## 4. Repo สำหรับคิดกลยุทธ์ (Alpha Discovery)

สำหรับเป้าหมายของคุณ ผมแยกเป็น Repo สำหรับค้นหาไอเดียจากงานวิจัย กับ Repo สำหรับให้ AI ช่วยค้นหา Alpha และพัฒนาสมมติฐาน

### 1. Repo สำหรับค้นหาไอเดียจาก Paper

| Repository | ลักษณะ | ใช้เมื่อ |
|---|---|---|
| [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | คลัง 44 กลยุทธ์และ AI Workflow | เรียนพื้นฐานและตั้งสมมติฐาน |
| [paperswithbacktest/awesome-systematic-trading](https://github.com/paperswithbacktest/awesome-systematic-trading) | คลัง Paper และลิงก์ตัวอย่างกฎ/Backtest | หาแนวคิดอ้างอิงและทำ replication |
| [QuantConnect/Research](https://github.com/QuantConnect/Research) | Notebooks ด้าน Mean Reversion, Pairs, Kalman, HMM, ML, Portfolio | เรียนกระบวนการเปลี่ยนแนวคิดเป็นงานวิจัย |
| [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading) | โค้ดประกอบหนังสือ ML for Trading | เรียน Feature Engineering, ML, Validation และ Portfolio |

### 2. Repo สำหรับ AI คิดกลยุทธ์และ Factor

#### Microsoft RD-Agent — ตัวที่น่าสนใจสำหรับ AI Quant Research

[GitHub: microsoft/RD-Agent](https://github.com/microsoft/RD-Agent)

- ตั้งสมมติฐานและเสนอ Alpha Factors
- พัฒนา Factor และ ML Model
- ทดสอบผ่าน [Microsoft Qlib](https://github.com/microsoft/qlib)
- วิเคราะห์ผลและปรับสมมติฐาน

#### AlphaGen

[GitHub: ICT-FinD-Lab/alphagen](https://github.com/ICT-FinD-Lab/alphagen)

ใช้ Reinforcement Learning และส่วนต่อขยาย LLM เพื่อค้นหาสูตร Alpha Factor เหมาะกับการศึกษา Formulaic Alpha Discovery

#### Trading Autoresearch

[GitHub: ilasek/trading-autoresearch](https://github.com/ilasek/trading-autoresearch)

```text
AI ตั้งสมมติฐาน
       ↓
เขียนกลยุทธ์
       ↓
Backtest ตาม Protocol
       ↓
เก็บหรือปฏิเสธ
       ↓
บันทึกผลและสิ่งที่เรียนรู้
       ↓
เสนอสมมติฐานใหม่
```

เป็นตัวอย่างระบบวิจัยต่อเนื่อง ไม่ใช่ระบบส่งคำสั่งเทรด

#### Autoresearch Trading — Forex & Crypto

[GitHub: umi008/autoresearch-trading](https://github.com/umi008/autoresearch-trading)

เอกสารระบุว่ารองรับ Forex, XAUUSD, BTC/ETH และ Walk-Forward Validation เป็นโปรเจกต์ขนาดเล็ก จึงต้องตรวจสอบโค้ดและระเบียบวิธีก่อนใช้

### เปรียบเทียบเครื่องมือ AI Research

| Repository | ลักษณะ | ใช้เมื่อ |
|---|---|---|
| [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) | Multi-agent สำหรับเสนอและทดสอบ Factor/Model | ทดลอง AI Research Loop (เริ่มจากงานวิจัยด้านหุ้นใน Qlib) |
| [microsoft/qlib](https://github.com/microsoft/qlib) | Quant ML Research Platform | Factor data, โมเดล และการประเมินเชิงปริมาณ |
| [ICT-FinD-Lab/alphagen](https://github.com/ICT-FinD-Lab/alphagen) | ค้นหาสูตร Alpha Factor ด้วย RL และมีส่วนต่อขยาย LLM | ศึกษา Formulaic Alpha Discovery |
| [ilasek/trading-autoresearch](https://github.com/ilasek/trading-autoresearch) | วนรอบเสนอสมมติฐาน เขียนกลยุทธ์ ทดสอบ บันทึก | ทดลองระบบวิจัยอัตโนมัติ ไม่ส่งคำสั่งเทรด |
| [umi008/autoresearch-trading](https://github.com/umi008/autoresearch-trading) | LLM ปรับกลยุทธ์พร้อม Walk-Forward รองรับข้อมูล Forex/Gold/Crypto ตามเอกสาร | ตัวอย่างสำหรับตลาดเป้าหมาย แต่เป็นโปรเจกต์ขนาดเล็ก |

**วิธีใช้ที่เหมาะสม:** เลือกสมมติฐานหนึ่งข้อ → ระบุข้อมูลและกฎก่อนทดลอง → เปรียบเทียบกับ benchmark → บันทึกการทดลองทั้งหมดและผลลบ → ให้ reviewer ตรวจสอบอิสระ → เก็บ locked holdout ไว้จนจบการวิจัย

### ตัวอย่างการแบ่งงาน AI

- Research Agent: อ่าน Paper และสร้าง hypothesis
- Data Agent: จัดข้อมูล ตรวจ timestamp และ leakage
- Strategy Agent: เขียน implementation
- Backtest Agent: ทดสอบตาม protocol ที่กำหนด
- Skeptic/Risk Agent: ตรวจ look-ahead, overfitting, multiple testing, cost และ compliance
- Human: อนุมัติการทดลอง กำหนดเกณฑ์ และอ่านผล

RD-Agent และ AlphaGen ช่วยสร้าง Factor/Model ไม่เท่ากับสร้างกลยุทธ์เต็มชุดที่ใช้ Forex/FTMO ได้ทันที อาจต้องปรับข้อมูล สัญญาณ การคำนวณขนาดสถานะ และ risk engine เพิ่ม

---

## 5. Repo สำหรับ Prop Trading / FTMO

เป้าหมายต่างจากการหาผลตอบแทนสูงสุดอย่างเดียว: ต้องทดสอบว่ากลยุทธ์ทำงานภายใต้กฎ drawdown, equity, เวลา reset และเงื่อนไขบัญชีได้หรือไม่

สำหรับ FTMO แบบ Swing ที่คุณสนใจ จำเป็นต้องมีระบบทดสอบกลยุทธ์ภายใต้กฎเฉพาะของบัญชีด้วย

### 1. Repo จำลองการสอบ Prop Firm

| Repository | ความสามารถ |
|---|---|
| [LuxAlgo/prop-firm-sim](https://github.com/LuxAlgo/prop-firm-sim) | Monte Carlo ตามกฎ Prop Firm, pass probability, attempts/cost, scenario analysis; มี CLI, MCP และ core library; ผลขึ้นอยู่กับสมมติฐาน |
| [sergiomeneguzzo/PropFirm-Simulator](https://github.com/sergiomeneguzzo/PropFirm-Simulator) | ใช้ equity/trade history ทดสอบด้วย Monte Carlo และ historical windows, preset เงื่อนไข FTMO/The5ers/Blueberry, รายงาน HTML; โปรเจกต์เล็กและข้อมูลรายวันอาจพลาด intraday breach |

#### LuxAlgo/prop-firm-sim — น่าสนใจสำหรับ Hermes

[GitHub: LuxAlgo/prop-firm-sim](https://github.com/LuxAlgo/prop-firm-sim)

- Monte Carlo Simulation
- ประมาณความน่าจะเป็นในการสอบผ่านและไม่ผ่าน
- วิเคราะห์จำนวนครั้งและค่าสอบภายใต้สมมติฐาน
- มี Engine, CLI และ MCP Server

#### PropFirm-Simulator

[GitHub: sergiomeneguzzo/PropFirm-Simulator](https://github.com/sergiomeneguzzo/PropFirm-Simulator)

- ใช้ผล Backtest/Trade History มาจำลอง
- Daily Loss, Maximum Loss, Profit Target, Trading Days
- Historical Rolling Windows และ Monte Carlo
- รายงาน HTML

เครื่องมือเหล่านี้เป็นการประมาณจากสมมติฐาน ไม่รับประกันการสอบผ่าน และข้อมูลระดับรายวันอาจมองไม่เห็นการละเมิด Equity Limit ระหว่างวัน

### 2. Repo สำหรับ Trading System และตัวอย่างกลยุทธ์

| Repository | ความสามารถ |
|---|---|
| [ranjeet867/Metatrader](https://github.com/ranjeet867/Metatrader) | ตัวอย่างระบบ MT5/FTMO, backtest, walk-forward, Monte Carlo, optimization, dashboard |
| [ryankafle/GoldenKafle](https://github.com/ryankafle/GoldenKafle) | ตัวอย่าง EA และแผนการทดสอบ XAUUSD สำหรับ Prop Firm |
| [mgrisalesm/M-Mask-Automated-Hedge-Fund](https://github.com/mgrisalesm/M-Mask-Automated-Hedge-Fund) | ตัวอย่างสถาปัตยกรรม Multi-Agent + MT5/FTMO สำหรับ research, EA และ monitoring; การกล่าวอ้างผลลัพธ์ยังไม่ได้ตรวจสอบ |
| [abylaydospayev/trading_bot](https://github.com/abylaydospayev/trading_bot) | Forex bot พร้อม FTMO/FXIFY guardrails ตามเอกสาร |
| [eamonnkennedy93-blip/GoldEA](https://github.com/eamonnkennedy93-blip/GoldEA) | ตัวอย่างวิจัย Forex/Gold ด้วย Walk-Forward และ EA |
| [umi008/autoresearch-trading](https://github.com/umi008/autoresearch-trading) | AI ปรับกลยุทธ์ Forex/Gold/Crypto (ดูหมวด Research); ยังต้องเพิ่ม/ตรวจ compliance |

### 3. ตัวอย่างกฎ FTMO 2-Step $10,000 (อ้างอิงวันที่จัดทำบันทึก)

| รายการ | กฎ | เทียบเงินทุนจำลอง $10,000 |
|---|---|---|
| Profit Target Phase 1 | 10% | $1,000 |
| Profit Target Phase 2 | 5% | $500 |
| Maximum Daily Loss amount | 5% ของทุนเริ่มต้น | $500 |
| Maximum Loss amount (static) | 10% ของทุนเริ่มต้น | $1,000 |
| Minimum Trading Days | 4 วันต่อช่วงการประเมิน | — |

Daily equity floor = balance ณ 00:00 CE(S)T ของวันนั้น − 5% ของทุนเริ่มต้น; equity รวม floating P/L, swaps และ commissions; Max Loss floor สำหรับตัวอย่าง 2-Step คือ $9,000

บัญชี Swing มีเฉพาะผลิตภัณฑ์ 2-Step ตาม FAQ ที่ตรวจสอบ และยังต้องปฏิบัติตาม Forbidden Trading Practices; กฎ 1-Step และผลิตภัณฑ์อื่นไม่เหมือนกัน อย่าใช้ preset แบบเหมารวม

แหล่งอ้างอิงโดยตรง:
- [FTMO Trading Objectives](https://ftmo.com/en/trading-objectives/)
- [FTMO 2-Step Challenge](https://ftmo.com/en/2-step-challenge/)
- [FTMO Swing Account FAQ](https://ftmo.com/en/faq/what-is-the-swing-account-type-and-how-does-it-work/)
- [FTMO Allowed Instruments and Strategies](https://ftmo.com/faq/which-instruments-can-i-trade-and-what-strategies-am-i-allowed-to-use/)

**การจำลองที่เหมาะกับ Swing:** ต้องตรวจเส้นทาง intraday equity รวม floating P/L และ daily reset จริง ไม่ใช่ดูเฉพาะ P&L ตอนปิดออเดอร์หรือ equity ณ สิ้นวัน; ตรวจ swap/commission/spread, gap และข่าวตามประเภทบัญชีด้วย

### 4. Prop Trading ระดับบริษัท

ถ้าหมายถึงบริษัทเช่น Jane Street, Optiver, IMC ที่เน้นการทำ Market Making, Statistical Arbitrage และ Microstructure ไม่ใช่การสอบ Funded Account

| Repository | เนื้อหา |
|---|---|
| [abides-sim/abides](https://github.com/abides-sim/abides) | Agent-based market simulation สำหรับศึกษาพฤติกรรมตลาดและ microstructure |
| [Amir-Shokat/options-market-making](https://github.com/Amir-Shokat/options-market-making) | ตัวอย่าง simulated exchange, options quoting, inventory management และ delta hedging |

สำหรับเป้าหมายระดับบริษัท Quant/Prop Desk ยังต้องเรียน Linear Algebra, Calculus, Probability, Econometrics, Stochastic Processes, ML, Optimization, Numerical Methods, Microstructure, Execution และ High-Performance Computing เพิ่ม รวมถึงลงมือทำงานวิจัยเอง

---

## 6. ยังมี Repo อีกไหม?

ยังมีอีกครับ โดยแยกตัวที่เกี่ยวกับ Prop Firm โดยตรงออกจาก Framework สำหรับ Forex และ Trading Bot

### 1. Prop Firm โดยเฉพาะ

| Repository | ความสามารถ |
|---|---|
| [Sjrazaviebra/RiskCockpit](https://github.com/Sjrazaviebra/RiskCockpit) | Dashboard เรียลไทม์ติดตามความเสี่ยง Prop Firm, ไม่ส่งคำสั่ง; source-available ให้ตรวจ license |
| [PropBotStudio/prop-firm-guard](https://github.com/PropBotStudio/prop-firm-guard) | MT5 EA/cTrader cBot ตรวจ equity และสามารถปิดสถานะ/ยกเลิก pending order อัตโนมัติ |
| [abylaydospayev/trading_bot](https://github.com/abylaydospayev/trading_bot) | Forex bot พร้อม FTMO/FXIFY guardrails ตามเอกสาร |
| [eamonnkennedy93-blip/GoldEA](https://github.com/eamonnkennedy93-blip/GoldEA) | ตัวอย่างวิจัย Forex/Gold ด้วย Walk-Forward และ EA |

### 2. คิดค้นและพัฒนากลยุทธ์ Forex

| Repository | ความสามารถ |
|---|---|
| [nateemma/fx-strategy-framework](https://github.com/nateemma/fx-strategy-framework) | FX strategies, backtest, walk-forward, lookahead/causal checks, parameter search |
| [vrd07/Quant_Trading](https://github.com/vrd07/Quant_Trading) | ตัวอย่าง MT5 ที่รวมกลยุทธ์หลายตัว, ML market regime และ OOS |
| [EA31337/EA31337](https://github.com/EA31337/EA31337) | Forex EA หลายกลยุทธ์บน MT4/MT5 |
| [Czarnak/TradeLab](https://github.com/Czarnak/TradeLab) | Python strategy backtesting, Monte Carlo, optimization และ MQL5 export |

### 3. สร้าง Trading Bot และ Risk Management

| Repository | ความสามารถ |
|---|---|
| [Ichinga-Samuel/aiomql](https://github.com/Ichinga-Samuel/aiomql) | Python asynchronous MT5 algorithmic framework |
| [EA31337/EA31337-classes](https://github.com/EA31337/EA31337-classes) | MQL Framework สำหรับเขียน EA/Indicators |
| [EarnForex/Account-Protector](https://github.com/EarnForex/Account-Protector) | Emergency close และหยุด autotrading |
| [EarnForex/PositionSizer](https://github.com/EarnForex/PositionSizer) | คำนวณ lot size, margin, commission, portfolio risk |

เครื่องมือที่สั่งเปิด/ปิดสถานะอัตโนมัติต้องตรวจโค้ด ทดสอบในสภาพแวดล้อมจำลอง และกำหนดสิทธิ์อย่างเหมาะสม การปิดอัตโนมัติอาจไม่ทันเมื่อเกิด gap, slippage, network fault หรือขาด liquidity

### 5 ตัวเพิ่มเติมที่น่าสนใจสำหรับโปรเจกต์ของคุณ

| อันดับ | Repo | เหตุผล |
|---|---|---|
| 1 | TradeLab | เรียนพัฒนากลยุทธ์ Python และ Export MT5 EA |
| 2 | FX Strategy Framework | ฝึก Quant Research สำหรับ Forex |
| 3 | Quant Trading | ตัวอย่าง ML Regime Detection |
| 4 | aiomql | เขียน Trading Bot ด้วย Python |
| 5 | RiskCockpit | เรียนการตรวจสอบความเสี่ยงแบบ Real-time |

---

## 7. โครงสร้าง AI Quant Prop Trading Lab ที่แนะนำ

| ช่วง | เป้าหมาย | ผลงานที่ควรมี |
|---|---|---|
| ขั้น 1 | เรียน awesome-claude-trading โดยใช้ Hermes เป็น Tutor | บันทึกบทเรียน แบบฝึกหัด Notebook |
| ขั้น 2 | อ่าน Paper จาก awesome-systematic-trading และ QuantConnect Research | Paper summary, hypothesis, strategy specification |
| ขั้น 3 | เขียน Backtest เอง แล้วตรวจ bias/cost/benchmark | Backtest report และผล OOS |
| ขั้น 4 | เพิ่ม Walk-Forward, Monte Carlo, stress scenarios | Validation report และ experiment log |
| ขั้น 5 | จำลองกฎ FTMO/Prop Firm | Rule-check report, scenario pass/fail |
| ขั้น 6 | Paper/Forward test กับข้อมูลตลาดใหม่ | บันทึกคำสั่ง/ราคา/ความเสี่ยง/ความต่างจาก backtest |
| ขั้น 7 | ตรวจสอบอิสระและประเมินความพร้อม | Human review, checklist, stop criteria |

ช่วงเวลาขึ้นอยู่กับความเข้าใจและข้อมูลจริง แผน 1–2 เดือนสำหรับพื้นฐานไม่ได้หมายความว่าพร้อมทดสอบเงินจริงเมื่อครบกำหนด

### Shortlist — ถ้าไม่ต้องการติดตั้งทุก Repo

1. **awesome-claude-trading** — หลักสูตร
2. **awesome-systematic-trading** — คลัง Paper/ไอเดีย
3. **TradeLab หรือ FX Strategy Framework** — ทดลองระบบวิจัย Forex
4. **LuxAlgo/prop-firm-sim** — จำลองกฎและผลสอบ; มี MCP
5. **RD-Agent + Qlib** — ศึกษา AI Alpha Discovery ในขั้นต่อไป
6. **aiomql / MT5** — ศึกษาการเชื่อมต่อระบบทดสอบกับบัญชี Demo
7. **RiskCockpit / Prop Firm Guard** — ศึกษา monitoring และ risk controls โดยแยกตัวเฝ้าดูออกจากตัวสั่งปิดสถานะ

### สถาปัตยกรรมเสนอสำหรับ AI Quant Prop Trading Lab

```
                  Human Researcher
                         |
                Hermes Research Manager
                         |
         +---------------+----------------+
         |               |                |
     Paper Search   AI Hypothesis     Data Quality
         +---------------+----------------+
                         |
              Hypothesis / Experiment DB
                         |
                  Strategy Spec + Code
                         |
                   Backtest Engine
                         |
         Independent Audit / OOS / Walk-Forward
                         |
               Monte Carlo / Stress Test
                         |
                Prop Firm Rule Simulator
                         |
              Forward Test (Demo/Paper)
                         |
              Monitoring & Human Review
```

แนวทางนี้เป็นแบบร่างสำหรับพัฒนา ไม่ใช่ระบบที่ติดตั้งและเชื่อมต่อเสร็จแล้ว

---

## 8. สรุปแนวทางและค้นหา Repo เพิ่มเติม

- เรียนพื้นฐาน Quant ก่อน ให้ AI เป็นผู้ช่วยสอน ไม่ใช่ให้ทำแทนทุกอย่าง
- ศึกษา Paper และกลยุทธ์เดิมเพื่อหาเหตุผลเชิงเศรษฐศาสตร์ แล้วกำหนดสมมติฐานที่ตรวจสอบได้
- สร้าง Backtest พร้อมต้นทุน จากนั้นทดสอบ Out-of-Sample, Walk-Forward, Stress Test และ Paper/Forward Test
- แยกเครื่องมือวิจัยออกจากระบบส่งคำสั่งเทรด และแยกผู้ตรวจสอบผลออกจากผู้สร้างกลยุทธ์
- สำหรับ Prop Firm ต้องตรวจสอบกฎบัญชีจริงเป็นส่วนหนึ่งของการทดสอบ ไม่ใช่พิจารณาผลตอบแทนเพียงตัวเดียว

ข้อจำกัดของบันทึก: รายการด้านล่างมาจากเอกสารสาธารณะและ README ที่ตรวจสอบระหว่างสนทนา ไม่ได้รัน ตรวจโค้ด หรือตรวจสอบผลกำไรทุก Repo; รายละเอียดและกฎอาจเปลี่ยนภายหลัง ไม่มีเครื่องมือใดรับประกันผลเทรดหรือการสอบผ่าน

### ค้นหา Repo เพิ่มเติม

- [GitHub topic: prop-firm](https://github.com/topics/prop-firm)
- [GitHub topic: walk-forward](https://github.com/topics/walk-forward)

ยังมี Repo อื่นอีกมาก แต่เป้าหมายคือเลือกเครื่องมือที่เสริมกัน ไม่สะสมจนซ้ำซ้อน

---
**สรุป:** ใช้ Repo เป็นแหล่งเรียนรู้และเครื่องมือวิจัย ไม่ใช่หลักฐานว่ากลยุทธ์มี edge จริงหรือสอบผ่านแน่นอน ตรวจ license, dependency, ความปลอดภัย, กฎล่าสุด, สิทธิ์ API, ความถูกต้องของผลทดสอบและ execution ก่อนนำไปใช้
