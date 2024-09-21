You can create new EA31337 strategies using AI GPTs such as (ChatGPT, Claude, Copilot Grok and many more). 

## Prompt 1

Develop a comprehensive MQL5 trading strategy using EA31337 Framework with the following specifications:

- Name of strategy: RSI

Strategy main code structure:

- Main logic is written in single Stg_{Name}.mqh using strategy class.
- File should start with @file comment with brief description of the strategy.
- Must define the following inputs (prefix each name with strategy name): float LotSize, int SignalOpenMethod, float SignalOpenLevel, int SignalOpenFilterMethod, int SignalOpenFilterTime, int SignalOpenBoostMethod, int SignalCloseMethod, int SignalCloseFilter, float SignalCloseLevel, int PriceStopMethod, float PriceStopLevel, int TickFilterMethod, float MaxSpread, short Shift, float OrderCloseLoss, float OrderCloseProfit, int OrderCloseTime
- Must define the following struct to initialize input values into structure (replace Name with strategy name): struct Stg_Name_Params_Defaults : StgParams { Stg_Name_Params_Defaults() : StgParams(::Name_SignalOpenMethod, ::Name_SignalOpenFilterMethod, ::Name_SignalOpenLevel, ::Name_SignalOpenBoostMethod, ::Name_SignalCloseMethod, ::Name_SignalCloseFilter, ::Name_SignalCloseLevel, ::Name_PriceStopMethod, ::Name_PriceStopLevel, ::Name_TickFilterMethod, ::Name_MaxSpread, ::Name_Shift) { Set(STRAT_PARAM_LS, Name_LotSize); Set(STRAT_PARAM_OCL, Name_OrderCloseLoss); Set(STRAT_PARAM_OCP, Name_OrderCloseProfit); Set(STRAT_PARAM_OCT, Name_OrderCloseTime); Set(STRAT_PARAM_SOFT, Name_SignalOpenFilterTime); } };
- Must define: class Stg_{Name} : public Strategy { }
- Must define public constructor: Stg_{Name}(StgParams &_sparams, TradeParams &_tparams, ChartParams &_cparams, string _name = "") : Strategy(_sparams, _tparams, _cparams, _name) {}
- Must define method: bool SignalOpen(ENUM_ORDER_TYPE _cmd, int _method, float _level = 0.0f, int _shift = 0) {}

EA31337 Framework coding standards and rules:

- Avoid calling MQL5 builtin function, reference framework classes and their methods instead.
- Avoid global code outside of the class.
- Code follows object-oriented programming (OOP).
- Use `INPUT` instead of `input` for user's input parameters.
- Use INPUT_GROUP("Foo") for input grouping.

Strategy class methods:

- SignalClose() method is called on strategy's closing signal.
- SignalOpen() method is called on strategy's opening signal.

Your response should include:

- MQL5 code implementing this strategy.

Please write the code in a professional, clean clang format, following best practices for MQL5 development.