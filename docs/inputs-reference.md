# UTRI Inputs Reference

เอกสารนี้รวบรวม input ทั้งหมดของ `utrs_strategy.pine` เพื่อให้แก้ไขและพัฒนาต่อได้ง่าย

## General

| Input | ความหมาย | บทบาท |
| --- | --- | --- |
| `Enable Long Trades` | เปิดสัญญาณ Long | ใช้เปิด/ปิดฝั่งซื้อ |
| `Enable Short Trades` | เปิดสัญญาณ Short | ใช้เปิด/ปิดฝั่งขาย |
| `ADX Length` | ความยาว ADX | วัดความแรงของแนวโน้ม |
| `ADX Smoothing` | ค่าทำให้ ADX เรียบ | ลด noise ของ ADX |
| `ADX Trend Threshold` | เกณฑ์แบ่ง Trend/Sideway | regime switch หลัก |
| `Use XAU Session Filter` | เปิด session filter | กรองช่วงเวลาซื้อขายหลัก |
| `XAU Active Session` | session ที่อนุญาต | ช่วงเวลาเทรดของทองคำ |
| `Use ATR Regime Filter` | เปิด ATR regime filter | กรองช่วง market เงียบ |
| `ATR Regime Minimum` | ATR ขั้นต่ำเทียบ baseline | ใช้กับ volatility regime |
| `Signal Cooldown Bars` | จำนวนแท่งพักก่อนส่ง signal ใหม่ | ลด signal ติดกันมากเกินไป |

## Trend Engine

| Input | ความหมาย | บทบาท |
| --- | --- | --- |
| `Fast HMA Length` | HMA เร็ว | วัด momentum ระยะสั้น |
| `Slow HMA Length` | HMA ช้า | วัดโครงสร้าง trend หลัก |
| `Trend Pullback Lookback` | จำนวนแท่งสำหรับดู pullback | ใช้หา retest |
| `Trend Candle Body / ATR Min` | body ขั้นต่ำเทียบ ATR | กรองแท่งอ่อนแรง |
| `Trend Retest Band ATR` | band รอบ HMA slow | นิยามว่าแตะ retest แค่ไหน |
| `HMA Separation ATR` | ระยะห่างขั้นต่ำระหว่าง HMA | กัน trend หลอกหรือบีบแคบ |

## Sideway Engine

| Input | ความหมาย | บทบาท |
| --- | --- | --- |
| `BB Length` | ความยาว Bollinger Bands | วัดกรอบราคา |
| `BB Multiplier` | ตัวคูณส่วนเบี่ยงเบนมาตรฐาน | กำหนดความกว้าง band |
| `RSI Length` | ความยาว RSI | วัดภาวะ overbought/oversold |
| `RSI Overbought` | เกณฑ์ RSI สูง | หา short setup ในกรอบ |
| `RSI Oversold` | เกณฑ์ RSI ต่ำ | หา long setup ในกรอบ |
| `Range Reclaim Bars` | จำนวนแท่งสำหรับ reclaim | ยืนยันการกลับเข้ากรอบ |

## Risk Management

| Input | ความหมาย | บทบาท |
| --- | --- | --- |
| `ATR Length` | ความยาว ATR | ฐานคำนวณ risk distance |
| `Stop Loss ATR Multiplier` | ระยะ stop พื้นฐาน | stop loss default |
| `TP1 ATR Multiplier` | ระยะ TP1 | take profit เป้าหมายแรก |
| `TP2 ATR Multiplier` | ระยะ TP2 | take profit เป้าหมายสอง |
| `Trend SL Extra ATR` | stop buffer สำหรับ trend | กันโดนกวาดง่ายเกินไป |
| `Trend TP Boost` | boost TP สำหรับ trend | ขยาย reward ในตลาดมีแรงส่ง |
| `SMC OB SL Extra ATR` | stop buffer สำหรับ SMC | วาง stop หลัง order block |
| `SMC TP Boost` | boost TP สำหรับ SMC | ให้ reward มากขึ้นเมื่อเข้าโซนโครงสร้าง |

## Supply / Demand Zones

| Input | ความหมาย | บทบาท |
| --- | --- | --- |
| `CHoCH Swing Lookback` | lookback ของ swing structure | ใช้สร้าง CHoCH/BOS |
| `OB Buffer ATR` | buffer รอบ order block | ขยายขอบ zone |
| `Zone Width (Bars)` | ความกว้าง box | ระยะการวาดโซนไปข้างหน้า |
| `Entry Zone Buffer ATR` | ระยะยอมรับว่าใกล้ zone | ใช้กับ trend/range filters |
| `Max Visible Supply Zones` | จำนวน supply box สูงสุด | จำกัด object บนกราฟ |
| `Max Visible Demand Zones` | จำนวน demand box สูงสุด | จำกัด object บนกราฟ |
| `CHoCH Displacement ATR` | displacement ขั้นต่ำ | แยก break ธรรมดากับ break มีแรง |
| `First Retest Window Bars` | อายุโซนสำหรับ first retest | จำกัด fresh OB |

## Visuals

| Input | ความหมาย | บทบาท |
| --- | --- | --- |
| `Show Bollinger Bands` | แสดง BB | debugging / visualization |
| `Show HMA Lines` | แสดง HMA | ดู trend structure |
| `Show Base Line` | แสดง baseline | ดู bias filter |
| `Show Supply / Demand Zones` | แสดง zone boxes | ดู SMC areas |
| `Show SL / TP Map` | แสดงกล่อง risk/reward | ดู trade projection |
| `Trade Map Width (Bars)` | ความยาว trade map | จำนวนแท่งที่ลาก box |
| `Show Dashboard` | แสดง table dashboard | สรุปสถานะตลาด |
| `Move Stop To Breakeven After TP1` | ย้าย stop หลังแตะ TP1 | ลดความเสี่ยงหลัง partial progress |
| `Show BOS / CHoCH Labels` | แสดง structure labels | ช่วยอ่านโครงสร้างกราฟ |

## M1 Filters

| Input | ความหมาย | บทบาท |
| --- | --- | --- |
| `Use Event Spike Filter` | เปิด filter ข่าว/spike | ตัดแท่งผิดปกติ |
| `Max Bar Range / ATR` | ช่วงแท่งสูงสุดเทียบ ATR | ใช้ใน event filter |
| `Max Body / ATR` | body สูงสุดเทียบ ATR | ใช้ใน event filter |
| `Max Wick / ATR` | wick สูงสุดเทียบ ATR | ใช้ใน event filter |
| `Use M5 Bias Filter` | ใช้ bias จาก TF สูงกว่า | alignment กับ HTF |
| `HTF Bias Timeframe` | timeframe สำหรับ bias | ค่า default เป็น 5 นาที |
| `OB Invalidation ATR Buffer` | ระยะ invalidation zone | ใช้ล้าง demand/supply ที่เสียโครงสร้าง |

## Base Line

| Input | ความหมาย | บทบาท |
| --- | --- | --- |
| `Base Type` | ประเภท baseline | เลือก VWAP/KAMA/HMA Slow/EMA 200 |
| `KAMA Length` | ความยาว KAMA | ใช้เมื่อเลือก KAMA |

## Presets

| Input | ความหมาย | บทบาท |
| --- | --- | --- |
| `Preset` | เลือก preset | `M1 Gold Scalping` หรือ `Custom` |
| `M1 Preset Entries` | โหมดสัญญาณของ preset | เปิดเฉพาะ TREND + SMC หรือรวม RANGE |

## Effective Parameters ที่ถูก override โดย preset

เมื่อเลือก `M1 Gold Scalping` ระบบจะ override หลายค่า เช่น:

- ADX threshold
- session
- ATR regime minimum
- cooldown
- trend body minimum
- retest band
- HMA separation
- RSI OB/OS
- zone width
- zone entry buffer
- max visible zones
- displacement threshold
- retest window
- baseline mode
- KAMA length

ดังนั้นเวลาปรับ custom logic ต้องระวังว่าค่า input อาจไม่ได้ถูกใช้งานจริง ถ้า preset ยังเปิดอยู่