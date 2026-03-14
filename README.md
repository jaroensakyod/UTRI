# UTRI: Universal Trend & Range Indicator

UTRI เป็นโปรเจกต์ Pine Script สำหรับ TradingView ที่ออกแบบมาเพื่ออ่านสภาวะตลาดหลายแบบในสคริปต์เดียว โดยรวมแนวคิด Trend Following, Range Reversion และ Smart Money Concepts (SMC) เข้าไว้ด้วยกัน เพื่อใช้กับการเทรด XAUUSD โดยเฉพาะ และมี preset สำหรับ M1 Gold Scalping

สถานะปัจจุบันของโปรเจกต์:

- สคริปต์หลักปัจจุบันเป็น `indicator()` ไม่ใช่ `strategy()`
- มีระบบคัดกรองตลาด, สัญญาณเข้าเทรด, โซน Supply/Demand, TP/SL map, alert และ dashboard ภายในตัว
- มีตัวนับสถิติภายในสคริปต์ เช่น win rate, trend win rate, range win rate และ profit factor แบบประมาณการจาก logic ภายใน indicator
- หากต้องการ backtest แบบมาตรฐานของ TradingView จะต้องแปลงเป็น `strategy()` เพิ่มเติม

## เป้าหมายของระบบ

- แยกโหมดตลาดอัตโนมัติระหว่าง Trend และ Sideway
- ใช้ trend logic เมื่อแรงส่งตลาดชัดเจน
- ใช้ mean reversion logic เมื่อราคาวิ่งในกรอบ
- เสริม SMC entry จาก CHoCH และ order block retest
- จัดการความเสี่ยงด้วย ATR-based stop loss และ take profit
- แสดงผลเชิงภาพบนกราฟให้พร้อมใช้งานจริง

## ไฟล์สำคัญในโปรเจกต์

- `utrs_strategy.pine`: Pine Script หลักของระบบ
- `plan.md`: แผนตั้งต้นของการพัฒนา strategy/backtest
- `docs/architecture.md`: อธิบายสถาปัตยกรรมและ flow ของระบบ
- `docs/inputs-reference.md`: สรุป input ทั้งหมดของสคริปต์
- `docs/development-roadmap.md`: roadmap สำหรับพัฒนาต่อ โดยเฉพาะการย้ายไป `strategy()`

## ความสามารถหลักในเวอร์ชันปัจจุบัน

### 1. Market Regime Filter

ใช้ ADX เป็นตัวแยกตลาด:

- `ADX > threshold` = ตลาดแนวโน้ม
- `ADX <= threshold` = ตลาด sideway

นอกจากนี้ยังมีตัวกรองเสริม:

- Session filter สำหรับช่วงเวลาที่ XAUUSD active
- ATR regime filter สำหรับตัดช่วง volatility ต่ำเกินไป
- HTF bias filter จาก timeframe ที่สูงกว่า
- Event spike filter สำหรับกันแท่งผิดปกติ

### 2. Trend Engine

Trend setup ใช้:

- HMA fast และ HMA slow
- baseline trend confirmation เช่น VWAP, KAMA, HMA Slow หรือ EMA 200
- pullback retest บริเวณ HMA slow
- candle body strength เทียบ ATR
- rejection candle และ break momentum bar ล่าสุด

### 3. Sideway Engine

Range setup ใช้:

- Bollinger Bands
- RSI overbought/oversold
- reclaim กลับเข้ากรอบหลังหลุด band
- baseline, session, ATR และ HTF filter ร่วม

### 4. SMC Engine

องค์ประกอบหลัก:

- ตรวจ CHoCH และ BOS ด้วย pivot structure
- หา order block จากแท่งตรงข้ามก่อน displacement
- วาด supply/demand box อัตโนมัติ
- เข้าเทรดที่ retest แรกของ OB ภายในจำนวนแท่งที่กำหนด
- invalidate zone เมื่อราคาทะลุโครงสร้างที่ยอมรับไม่ได้

### 5. Risk Management และ Visualization

- คำนวณ stop loss และ TP1/TP2 ด้วย ATR
- trend และ SMC มี boost/sl buffer แยกเฉพาะ
- รองรับ breakeven หลัง TP1
- มี signal labels, trade map, active SL/TP lines, background state และ dashboard
- มี alertcondition สำหรับ buy, sell, TP1, TP2 และ stop hit

## ข้อจำกัดสำคัญ

จุดที่ควรเข้าใจให้ชัดก่อนพัฒนาต่อ:

- สคริปต์นี้เป็น indicator จึงไม่ได้ใช้ order execution ของ `strategy.entry()` และ `strategy.exit()`
- ค่า win rate และ profit factor ภายในสคริปต์ไม่ใช่ผล backtest มาตรฐานของ TradingView
- ปัจจุบันรองรับเพียง active trade หนึ่งชุดในเวลาเดียวกันผ่าน state variables ภายใน indicator
- การคำนวณผลแพ้ชนะยังเป็น logic simplified model ไม่ใช่ portfolio simulation เต็มรูปแบบ

## แนวทางพัฒนาต่อที่แนะนำ

1. แยก signal engine ออกจาก execution engine ให้ชัด
2. ย้ายสคริปต์จาก `indicator()` ไปเป็น `strategy()`
3. แทน state manual ด้วย `strategy.position_size`, `strategy.entry()`, `strategy.exit()`
4. เพิ่ม commission, slippage, pyramiding, position sizing
5. แยกรายงานผลระหว่าง TREND, RANGE และ SMC trades
6. เพิ่ม validation กับหลาย timeframe และหลาย market regime

## วิธีใช้งานเบื้องต้น

1. เปิด TradingView Pine Editor
2. วางเนื้อหาจาก `utrs_strategy.pine`
3. เพิ่มลงกราฟ XAUUSD
4. เริ่มจาก preset `M1 Gold Scalping`
5. เปิด dashboard และ zones เพื่อดูโครงสร้าง
6. ปรับ input ตาม market/session ที่ต้องการทดสอบ

## หมายเหตุเชิงสถาปัตยกรรม

ชื่อไฟล์ `utrs_strategy.pine` อาจทำให้เข้าใจว่าเป็น strategy แต่โค้ดจริงปัจจุบันเป็น indicator หากจะอัปขึ้น GitHub และพัฒนาต่อ ควรรักษาเอกสารนี้ไว้เพื่อไม่ให้เกิดความสับสนระหว่าง state ปัจจุบันกับเป้าหมายของระบบ