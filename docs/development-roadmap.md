# UTRI Development Roadmap

เอกสารนี้สรุปสิ่งที่ควรทำต่อจากสถานะปัจจุบัน เพื่อให้โปรเจกต์พร้อมใช้งานจริงและ backtest ได้มาตรฐานมากขึ้น

## เป้าหมายระยะสั้น

1. ทำเอกสารให้ครบและสื่อสารสถาปัตยกรรมให้ชัด
2. เคลียร์ naming ภายในโปรเจกต์ให้ตรงกัน
3. แยกส่วน logic ที่เป็น reusable functions

## เป้าหมายระยะกลาง

1. แปลง indicator ปัจจุบันเป็น `strategy()`
2. ใช้ TradingView Strategy Tester สำหรับผลลัพธ์มาตรฐาน
3. ทำให้ผลลัพธ์แยกตาม TREND, RANGE, SMC ได้จริง

## เป้าหมายระยะยาว

1. ทำระบบ optimization และ validation ข้ามหลาย timeframe
2. รองรับหลายสินทรัพย์นอกเหนือจาก XAUUSD
3. สร้าง release workflow บน GitHub และ versioning ชัดเจน

## แผน refactor ที่แนะนำ

### Phase 1: Naming and Structure Cleanup

ควรตรวจและทำให้ชื่อเรียกสอดคล้องกันทั้งระบบ เช่น:

- UTRI
- UTRS
- IRT GOLD

สิ่งนี้สำคัญ เพราะปัจจุบันชื่อใน indicator, dashboard และเอกสารยังไม่ตรงกันทั้งหมด

### Phase 2: Function Extraction

ย้าย logic ออกเป็น functions เช่น:

- `getBaseLine()`
- `getTrendSignals()`
- `getRangeSignals()`
- `updateOrderBlocks()`
- `getRiskLevels()`
- `updateSyntheticTradeState()`

ผลลัพธ์คืออ่านง่ายขึ้นและย้ายไป `strategy()` ได้ง่ายกว่าเดิม

### Phase 3: Strategy Migration

การย้ายไป `strategy()` ควรทำตามลำดับนี้:

1. เปลี่ยน header จาก `indicator()` เป็น `strategy()`
2. คง signal engine เดิมไว้ก่อน
3. แทน block เปิดเทรดด้วย `strategy.entry()`
4. แทน state exit ด้วย `strategy.exit()`
5. เพิ่ม commission, slippage, initial capital
6. ใช้ `strategy.closedtrades` และ metrics ของ Strategy Tester แทน counters manual

### Phase 4: Metrics Redesign

metrics ควรเปลี่ยนจากการนับชนะ/แพ้แบบหยาบ ไปเป็นตัวเลขที่มีความหมายจริง เช่น:

- net profit
- gross profit
- gross loss
- max drawdown
- expectancy
- average R multiple
- win rate ต่อ mode

### Phase 5: Validation Matrix

อย่างน้อยควรทดสอบกับ:

- XAUUSD M1
- XAUUSD M5
- XAUUSD M15
- ช่วงข่าวแรง
- ช่วง sideway ชัดเจน
- ช่วง trend ชัดเจน

## Known Gaps จากโค้ดปัจจุบัน

1. `netProfitPct` ถูกประกาศแต่ยังไม่ถูกใช้งาน
2. `profitFactor` ปัจจุบันคำนวณจากจำนวน win/loss ไม่ใช่มูลค่ากำไรขาดทุน
3. ยังไม่มีการแยกสถิติของ SMC trades
4. trade model ปัจจุบันรองรับเพียง single active trade
5. dashboard ใช้ข้อมูลบางส่วนที่เป็น proxy ไม่ใช่เงินจริงจาก backtest engine

## Suggested GitHub Structure

โครงสร้าง repo ที่เหมาะสมในระยะถัดไป:

```text
.
|-- README.md
|-- plan.md
|-- utrs_strategy.pine
`-- docs/
    |-- architecture.md
    |-- development-roadmap.md
    `-- inputs-reference.md
```

## Suggested Next Deliverables

1. `strategy` version ของสคริปต์
2. changelog ของการย้ายจาก indicator ไป strategy
3. parameter presets สำหรับ M1, M5 และ intraday swing
4. setup guide สำหรับ TradingView alerts