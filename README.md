# Industrial `4–20 mA / 0–10 V` Analog Front-End & `RS-485` Modbus Sensor Node PCB

![PCB Layout Render](docs/pcb_layout_render.png)

Compact industrial field-acquisition interface PCB (`78 mm × 56 mm`, **KiCad 8**) pairing a precision `150 Ω 0.1%` `4–20 mA` current-loop conditioning channel (`0.60 V – 3.00 V` linear scale + `3.3 V` fault clamping) with a `SMBJ15CA` TVS-protected `MAX485` Modbus RTU differential transceiver.

![Schematic Diagram](docs/schematic_diagram.svg)

## NGSPICE Linearity, Noise Filtering & Over-Current Clamp Verification

![NGSPICE Waveform](docs/spice_waveform.png)

---

## ملخص التصميم والتصنيع (Arabic Summary)

لوحة واجهة صناعية لتكييف إشارات الحساسات القياسية (`4–20mA` عبر مقاومة دقيقة `150Ω 0.1%` لنطاق `0.60V–3.00V` مع اكتشاف انقطاع السلك وحماية دخل المتحكم عند `3.3V`)، مدمجة مع مرسل/مستقبل `RS-485 (MAX485)` محمي بثنائيات `TVS (SMBJ15CA)` ومقاومة إنهاء خط `120Ω` قابلة للانتقاء.
