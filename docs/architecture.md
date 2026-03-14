# UTRI Architecture

เอกสารนี้สรุปตรรกะการทำงานของสคริปต์ `utrs_strategy.pine` ตาม implementation ปัจจุบัน

## 1. System Layers

ระบบแบ่งได้เป็น 6 ชั้นหลัก:

1. Input and preset layer
2. Regime detection layer
3. Signal generation layer
4. SMC structure and zone layer
5. Trade state and synthetic performance layer
6. Visual and alert layer

## 2. Input and Preset Layer

สคริปต์มี preset สำเร็จรูปสำหรับ M1 Gold Scalping และโหมด custom

กลไก preset:

- ถ้า `presetMode == "M1 Gold Scalping"` จะ override หลาย parameter อัตโนมัติ
- ถ้า `presetEntryMode == "TREND + SMC + RANGE"` จะเปิด range entries ร่วมกับ trend และ SMC
- ถ้า preset ทำงาน ค่า effective parameters จะถูกใช้แทน input ปกติ

แนวคิดนี้ทำให้สคริปต์รองรับทั้งผู้ใช้ทั่วไปและผู้ที่ต้องการ fine-tune

## 3. Regime Detection Layer

### ADX regime

ใช้ `ta.dmi(adxLen, adxSmoothing)` เพื่อให้ค่า:

- `diPlus`
- `diMinus`
- `adx`

จากนั้นนิยามว่า:

- `isTrend = adx > effectiveAdxThreshold`
- `isSideway = not isTrend`

### Baseline regime

baseline ทำหน้าที่เป็น directional filter และเลือกได้จาก:

- VWAP
- KAMA
- HMA Slow
- EMA 200

ตรรกะ bullish/bearish:

- `baseBull = close > baseLine and baseLine >= baseLine[1]`
- `baseBear = close < baseLine and baseLine <= baseLine[1]`

### Session and volatility filters

- `isLiquidSession` กรองตาม active session ของ XAUUSD
- `atrRegimeOk` ตรวจว่าค่า ATR ปัจจุบันไม่ต่ำกว่าค่า baseline volatility มากเกินไป

### Higher-timeframe bias

ดึงข้อมูล TF สูงกว่าด้วย `request.security()`:

- HTF close
- HTF VWAP
- HTF HMA fast
- HTF HMA slow

จากนั้นสร้าง bias:

- `htfBull`
- `htfBear`

Long/short จะผ่านได้เมื่อ bias ฝั่งนั้นสอดคล้อง หรือปิด filter นี้ไว้

## 4. Trend Signal Engine

Trend engine ใช้องค์ประกอบดังนี้:

- HMA fast/slow สำหรับ direction
- retest ของ HMA slow ภายใน `pullbackLookback`
- candle body ต้องใหญ่พอเทียบ ATR
- rejection candle ต้องชัด
- spread ระหว่าง HMA fast/slow ต้องมากพอ เพื่อกัน market ที่ flat แต่ ADX เพิ่งเริ่มขยับ

### Long trend setup

เงื่อนไขหลักโดยสรุป:

- trend regime active
- HMA fast > HMA slow
- close > HMA slow
- baseline bullish
- มี pullback/retest ไปหา HMA slow
- candle strength ผ่านเกณฑ์
- bull rejection
- close > HMA fast
- high > high[1]
- ราคาอยู่ใกล้ demand zone หรือไม่มี demand zone ให้บังคับ

### Short trend setup

เงื่อนไขเป็นภาพสะท้อนตรงข้ามกับ long

## 5. Range Signal Engine

Range engine เปิดเมื่อ `isSideway`

### Long range setup

- low หลุด lower band ในช่วง reclaim lookback
- close กลับเหนือ lower band
- RSI อยู่โซน oversold
- bull rejection
- baseline, session, ATR, HTF filters ผ่าน
- ใกล้ demand zone หรือไม่มี zone ให้บังคับ

### Short range setup

- high หลุด upper band
- close กลับต่ำกว่า upper band
- RSI อยู่โซน overbought
- bear rejection
- filters อื่นผ่านครบ

## 6. Structure and SMC Layer

### Market structure

ใช้ pivot-based swing highs/lows ผ่าน `pivotLen`

ค่าหลัก:

- `recentSwingHigh`
- `recentSwingLow`
- `bullDisplacement`
- `bearDisplacement`
- `bullishChoch`
- `bearishChoch`
- `bullishBos`
- `bearishBos`

### Order block detection

เมื่อเกิด CHoCH:

- bullish CHoCH จะดึงแท่ง bearish ล่าสุดมาสร้าง demand order block
- bearish CHoCH จะดึงแท่ง bullish ล่าสุดมาสร้าง supply order block

zone ถูกเก็บทั้งในรูป:

- ขอบบน/ล่างของโซน
- bar index ตอนเกิด OB
- box object สำหรับแสดงผล
- สถานะ retested/invalidation

### SMC entry rules

Long SMC:

- demand OB ต้องยัง fresh
- ยังไม่ถูก retest แล้ว
- low แตะโซนใกล้ demand
- close กลับเหนือ demandTop
- bull rejection
- baseline bullish
- ผ่าน session, ATR, HTF, event filter

Short SMC เป็น logic กลับด้าน

## 7. Event Filter Layer

Event spike filter ถูกออกแบบมาเพื่อตัดแท่งที่อาจเกิดจากข่าวหรือ spike ผิดปกติ โดยตรวจ:

- bar range / ATR
- candle body / ATR
- upper wick / ATR
- lower wick / ATR

ถ้าสูงเกินเกณฑ์จะไม่ให้สร้างสัญญาณ

## 8. Trade State Layer

ถึงแม้เป็น indicator แต่สคริปต์จำลอง active trade state เองด้วยตัวแปร:

- `activeStop`
- `activeTp1`
- `activeTp2`
- `activeEntry`
- `activeTradeMode`
- `activeDirection`
- `tp1Locked`

ข้อสังเกต:

- รองรับเพียง 1 active trade ในเวลาเดียวกัน
- ใช้เงื่อนไข `flat = activeDirection == 0` เพื่อกันซ้อนสัญญาณ
- ใช้ `lastSignalBar` สำหรับ cooldown

### Synthetic exits

Long trade:

- TP1 hit เมื่อ `high >= activeTp1`
- TP2 hit เมื่อ `high >= activeTp2`
- Stop hit เมื่อ `low <= activeStop`

Short trade ใช้ mirror logic

ถ้าเปิด breakeven หลัง TP1 จะย้าย stop ไปที่ราคาเข้า

## 9. Performance Counters

ระบบเก็บตัวเลขแบบ internal counters:

- `totalSignals`
- `totalWins`
- `totalLosses`
- `trendClosed`, `trendWins`
- `rangeClosed`, `rangeWins`

จากนั้นคำนวณ:

- win rate
- trend win rate
- range win rate
- profit factor แบบ `wins / losses`

นี่ไม่ใช่ผล backtest ที่อิง PnL จริง แต่เป็น proxy สำหรับดูคุณภาพสัญญาณเบื้องต้น

## 10. Visual Layer

องค์ประกอบที่แสดงบนกราฟ:

- HMA fast/slow
- Bollinger Bands
- baseline
- background color ตาม regime
- BOS และ CHoCH labels
- supply/demand boxes
- buy/sell signal shapes
- active stop/TP lines
- optional trade map boxes

## 11. Dashboard Layer

dashboard ด้านล่างขวาแสดง:

- mode ปัจจุบัน
- ADX / RSI
- session state
- last signal
- active position state / win rate
- profit factor / ATR regime
- HTF bias / range win rate
- total signals / closed trades

## 12. Known Architectural Gaps

ช่องว่างที่ควรจัดการในการพัฒนารอบถัดไป:

1. ยังไม่มี real strategy orders
2. ยังไม่มี position sizing model
3. ยังไม่มี commission/slippage integration
4. profit factor ใช้จำนวนครั้งชนะ/แพ้ ไม่ใช่ gross profit/gross loss
5. SMC statistics ยังไม่แยกเป็นหมวดเฉพาะ
6. net profit ยังประกาศตัวแปรไว้แต่ไม่ได้คำนวณจริง
7. ตัวแปรชื่อไฟล์และชื่อ dashboard ยังไม่สอดคล้องกันทั้งหมดระหว่าง UTRS, UTRI และ IRT GOLD

## 13. Recommended Refactor Order

1. Normalize naming ให้ชัดว่าโปรเจกต์ชื่ออะไร
2. แยก functions สำหรับ filters, signals และ trade management
3. ย้ายจาก indicator state machine ไป strategy execution model
4. ทำ metrics layer ใหม่ให้ผูกกับผลลัพธ์ของ `strategy.*`
5. เพิ่ม test matrix ตาม timeframe และ preset