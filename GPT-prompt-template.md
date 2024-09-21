You can create new EA31337 strategies using AI GPTs such as (ChatGPT, Claude, Copilot Grok and many more). 

## Step 1: Create .mq5 file

TBC

## Step 2: Main strategy

```
Develop a comprehensive MQL5 trading strategy using EA31337 Framework with the following specifications:

- Name of strategy: RSI

Strategy main code structure:

- Main logic is written in single Stg_{Name}.mqh using strategy class.
- File should start with @file comment with brief description of the strategy.
- Must define the following inputs (prefix each name with strategy name): `float LotSize, int SignalOpenMethod, float SignalOpenLevel, int SignalOpenFilterMethod, int SignalOpenFilterTime, int SignalOpenBoostMethod, int SignalCloseMethod, int SignalCloseFilter, float SignalCloseLevel, int PriceStopMethod, float PriceStopLevel, int TickFilterMethod, float MaxSpread, short Shift, float OrderCloseLoss, float OrderCloseProfit, int OrderCloseTime`
- Must define the following struct to initialize input values into structure (replace Name with strategy name): `struct Stg_Name_Params_Defaults : StgParams { Stg_Name_Params_Defaults() : StgParams(::Name_SignalOpenMethod, ::Name_SignalOpenFilterMethod, ::Name_SignalOpenLevel, ::Name_SignalOpenBoostMethod, ::Name_SignalCloseMethod, ::Name_SignalCloseFilter, ::Name_SignalCloseLevel, ::Name_PriceStopMethod, ::Name_PriceStopLevel, ::Name_TickFilterMethod, ::Name_MaxSpread, ::Name_Shift) { Set(STRAT_PARAM_LS, Name_LotSize); Set(STRAT_PARAM_OCL, Name_OrderCloseLoss); Set(STRAT_PARAM_OCP, Name_OrderCloseProfit); Set(STRAT_PARAM_OCT, Name_OrderCloseTime); Set(STRAT_PARAM_SOFT, Name_SignalOpenFilterTime); } };`
- Must define: `class Stg_{Name} : public Strategy { }`
- Must define public constructor: `Stg_{Name}(StgParams &_sparams, TradeParams &_tparams, ChartParams &_cparams, string _name = "") : Strategy(_sparams, _tparams, _cparams, _name) {}`
- Must define method: `bool SignalOpen(ENUM_ORDER_TYPE _cmd, int _method, float _level = 0.0f, int _shift = 0) {}` where _method is SignalOpenMethod, _level is SignalOpenLevel and _shift is Shift input params.
- Strategy's indicator if present, must be initialized by the following method (where `SName` is strategy name and `IName` is indicator short name; depending on indicator, adjust `_indi_params` arguments): `void OnInit() { IndiINameParams _indi_params(::SName_Indi_IName_Period, ::SName_Indi_IName_Applied_Price, ::SName_Indi_IName_Shift); _indi_params.SetTf(Get<ENUM_TIMEFRAMES>(STRAT_PARAM_TF)); SetIndicator(new Indi_IName(_indi_params)); }`

EA31337 Framework coding standards and rules (don't mention it on response):

- Avoid calling MQL5 builtin function, reference framework classes and their methods instead.
- Avoid global code outside of the class.
- Avoid using #include in strategy's .mqh, since includes are defined in .mq5.
- Code follows object-oriented programming (OOP).
- To load main strategy's indicator use `GetIndicator()` method.
- Use C++ comments: `//` for inline, `/* */` for class and methods.
- Use `INPUT` instead of `input` for user's input parameters.
- Use `INPUT_GROUP("Foo")` for input grouping.

Indicator class methods:

- `IsDecreasing()` method returns bool value, true if indicator value is increasing (e.g. `_indi.IsIncreasing(1, 0, _shift)`).
- `IsIncreasing()` method returns bool value, true if indicator value is increasing.
- `IsIncByPct(_pct, 0, _shift, 2)` method returns bool value, true if indicator value increased by given percentage (_pct).

Strategy class methods:

- `SignalClose()` method is called on strategy's closing signal. Returns true on closing signal.
- `SignalOpen()` method is called on strategy's opening signal. Returns true on opening signal

Code examples:

- Loading indicator instance: `Indi_IName *_indi = GetIndicator();`
- SignalOpen's signal conditions example: `switch (_cmd) { case ORDER_TYPE_BUY: _result &= BUY_CONDITION1; _result &= BUY_CONDITION2; break; case ORDER_TYPE_SELL: _result &= SELL_CONDITION1; _result &= SELL_CONDITION2; break; }` 
- To load indicator value, use: `_indi[_shift][_mode]`.

Your response should include:

- MQL5 code implementing this strategy.
- Summarize with key points.

Please write the code in a professional, clean clang format, following best practices for MQL5 development.
```