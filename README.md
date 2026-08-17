# China Market Data Automation

这是一个基于 Python 与 AkShare 的市场数据分析项目。项目自动采集沪深300、USD/CNH 与中国 PMI 数据，完成数据清洗、指标计算、趋势信号识别、跨来源频率统一、质量校验和 Excel 报告输出。

## 项目亮点

- 使用 AkShare API 自动采集三个市场与宏观数据集
- 对 API 调用执行重试，并为沪深300和 PMI 配置备用接口
- 在线来源全部失败时读取最近一次本地缓存，并在日志中标明来源
- 首次运行且接口不可用时可使用项目内的小型示例快照，同时在日志和警告中明确标记为非实时数据
- 统一日期类型、数值类型和排序，处理无效日期、关键值缺失与重复记录
- 计算沪深300和 USD/CNH 日涨跌幅、沪深300 MA5
- 自动识别 `Bullish Crossover` 和 `Bearish Crossover`
- 对空表、重复日期、缺失值、非正价格和 OHLC 逻辑执行质量检查
- 将沪深300与 USD/CNH 按共同交易日对齐
- 将日频市场数据聚合到月频后再与 PMI 合并，明确处理不同数据频率
- 一次性生成带格式、图表和审计日志的多 Sheet Excel 报告

## 文件结构

```text
caras_market_analysis/
├── Cara_Project_Improved.ipynb
├── README.md
├── requirements.txt
├── data/
│   ├── cache/                 # 成功抓取后自动生成本地缓存
│   └── sample/                # 保证离线可复现的小型示例快照
└── outputs/
    ├── daily_market_report.xlsx
    └── market_overview.png
```

## 快速开始

建议使用 Python 3.11 或 3.12。

```bash
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab Cara_Project_Improved.ipynb
```

在 Jupyter 中选择 **Run All Cells**。运行完成后，报告和图表会出现在 `outputs/`。

## Excel 报告内容

| Sheet | 内容 |
|---|---|
| `Summary` | 最新沪深300、USD/CNH、PMI 与当前 MA5 信号 |
| `CSI300` | 清洗后的沪深300数据及涨跌幅、MA5、趋势与信号 |
| `USDCNH_FX` | 清洗后的 USD/CNH 数据及日涨跌幅 |
| `PMI` | 清洗后的制造业与非制造业 PMI |
| `Daily_Aligned` | 按共同日期对齐的沪深300与 USD/CNH |
| `Monthly_Overview` | 统一到月频的市场数据与 PMI |
| `Signals` | 最近的 MA5 多头/空头穿越事件 |
| `Cleaning_Log` | 每个来源在清洗前后的记录数及删除原因 |
| `Data_Quality` | 数据质量检查结果 |
| `Fetch_Log` | API 成功、失败、重试和缓存回退记录 |
| `Sources` | 数据集对应的 AkShare 官方文档链接与接口说明 |

## 信号规则

- `Bullish Crossover`：今日收盘价高于 MA5，前一有效交易日收盘价不高于 MA5。
- `Bearish Crossover`：今日收盘价不高于 MA5，前一有效交易日收盘价高于 MA5。
- `No Signal`：没有发生均线穿越。

这些信号用于展示数据分析和自动化实现，不构成投资建议。

## 数据口径说明

沪深300与 USD/CNH 是日频数据，PMI 是月频数据。项目提供两种统一视图：

1. `Daily_Aligned` 只按两个日频来源的共同日期合并，不用 0 填补非交易日。
2. `Monthly_Overview` 先取每月最后一个市场观测值，再按自然月份连接 PMI。

这样可以避免将 PMI 直接重复填充到每个交易日造成的频率混淆。

## 异常处理说明

`fetch_with_fallback` 会按顺序尝试数据源，每个来源默认重试两次。成功结果会保存到 `data/cache/`。实时接口失败时，程序依次使用最近一次缓存和 `data/sample/` 中的小型示例快照，并通过警告及 `Fetch_Log` 明确标注来源。示例快照仅用于离线运行和代码复现，不能被解释为最新市场数据；如果所有来源都不可用，程序会抛出带来源和错误信息的异常，避免静默生成空报告。


## 数据来源

- [AKShare 指数数据文档](https://akshare.akfamily.xyz/data/index/index.html)
- [AKShare 外汇数据文档](https://akshare.akfamily.xyz/data/fx/fx.html)
- [AKShare 宏观数据文档](https://akshare.akfamily.xyz/data/macro/macro.html)

数据版权与使用限制以原始数据提供方和 AkShare 的说明为准。
