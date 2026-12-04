# Test documentation index

The test outcomes and evidence register for MetaTrader5-Phase1 are maintained separately from this raw execution transcript:

- [Test results and acceptance boundaries](docs/testing/TEST_RESULTS.md)
- [Test evidence register](docs/testing/TEST_EVIDENCE.md)

**Important:** the continuous stability run was configured for six hours but was stopped and accepted after two hours (7,184 successful reads, zero failures). It must not be described as a completed six-hour test. These test results do not constitute overall Phase 1 acceptance.

---

Windows PowerShell 5.1
Copyright (C) Microsoft Corporation. All rights reserved.

PS C:\Users\DENIZ> MT5
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> # 1. فعال‌سازی محیط مجازی (اگر فعال نیست)
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> .\.venv\Scripts\Activate.ps1
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> # 2. نصب پروژه در حالت توسعه
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> python -m pip install -e .
Obtaining file:///C:/Users/DENIZ/Downloads/MetaTrader5-Phase1
  Installing build dependencies ... done
  Checking if build backend supports build_editable ... done
  Getting requirements to build editable ... done
  Preparing editable metadata (pyproject.toml) ... done
Building wheels for collected packages: mt5-intelligence
  Building editable for mt5-intelligence (pyproject.toml) ... done
  C:\Users\DENIZ\AppData\Local\Temp\pip-build-env-j4ojz6i_\overlay\Lib\site-packages\setuptools\command\editable_wheel.py:354: BuildBackendWarning: Editable installation.
  !!

          ********************************************************************************
          Please be careful with folders in your working directory with the same
          name as your package as they may take precedence during imports.
          ********************************************************************************

  !!
    with strategy, WheelFile(wheel_path, "w") as wheel_obj:
  Created wheel for mt5-intelligence: filename=mt5_intelligence-1.0.0-0.editable-py3-none-any.whl size=3262 sha256=51203aa2d7a9c8a5a9c8db77df472f2968bec7ed6450f45973f0ffa656d78b03
  Stored in directory: C:\Users\DENIZ\AppData\Local\Temp\pip-ephem-wheel-cache-x2shkbv8\wheels\7b\8b\56\6620e4ba53a956fd78ef4485bbdd5cedbde27aa750d3c96427
Successfully built mt5-intelligence
Installing collected packages: mt5-intelligence
  Attempting uninstall: mt5-intelligence
    Found existing installation: mt5-intelligence 1.0.0
    Not uninstalling mt5-intelligence at c:\users\deniz\downloads\metatrader5-phase1, outside environment C:\Users\DENIZ\Downloads\MetaTrader5-Phase1\.venv
    Can't uninstall 'mt5-intelligence'. No files were found to uninstall.
Successfully installed mt5-intelligence-1.0.0
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> # 3. نمایش راهنمای Probe
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> python scripts/probe_mt5.py --help
usage: probe_mt5.py [-h] [--terminal-path TERMINAL_PATH]

Probe the local MetaTrader 5 terminal

options:
  -h, --help            show this help message and exit
  --terminal-path TERMINAL_PATH
                        Optional path to terminal64.exe
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> # 4. بررسی Import ماژول‌ها
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> python -c "from core import __version__; from mt5.connection.client import MT5Client; print('IMPORT OK |', __version__)"
IMPORT OK | 1.00
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> # 5. اتصال واقعی به MetaTrader 5
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> python scripts/probe_mt5.py
MT5 connected | project=v1.00 | terminal=MetaTrader 5 | build=6361
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> # 6. اجرای تمام تست‌ها همراه پوشش خطوط و شاخه‌ها
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> python -m pytest -v --cov --cov-branch
================================================= test session starts =================================================
platform win32 -- Python 3.13.17, pytest-9.2.0, pluggy-1.7.0 -- C:\Users\DENIZ\Downloads\MetaTrader5-Phase1\.venv\Scripts\python.exe
cachedir: .pytest_cache
rootdir: C:\Users\DENIZ\Downloads\MetaTrader5-Phase1
configfile: pyproject.toml
testpaths: tests
plugins: cov-7.1.0
collected 99 items

tests/mt5/test_connection.py::test_connect_with_optional_terminal_path_and_idempotence PASSED                    [  1%]
tests/mt5/test_connection.py::test_connect_without_path PASSED                                                   [  2%]
tests/mt5/test_connection.py::test_missing_package_and_initialize_failures PASSED                                [  3%]
tests/mt5/test_connection.py::test_stale_connection_is_shutdown_and_reinitialized PASSED                         [  4%]
tests/mt5/test_connection.py::test_stale_connection_recovers_after_health_and_shutdown_errors PASSED             [  5%]
tests/mt5/test_connection.py::test_require_connection_rejects_disconnected_and_unhealthy PASSED                  [  6%]
tests/mt5/test_connection.py::test_health_check_exception_marks_client_disconnected PASSED                       [  7%]
tests/mt5/test_connection.py::test_call_allows_only_read_only_operations PASSED                                  [  8%]
tests/mt5/test_connection.py::test_call_missing_method_and_last_error_failure PASSED                             [  9%]
tests/mt5/test_connection.py::test_close_marks_disconnected_even_if_shutdown_fails PASSED                        [ 10%]
tests/mt5/test_connection.py::test_context_manager_closes_connection PASSED                                      [ 11%]
tests/mt5/test_connection.py::test_client_rejects_invalid_terminal_path PASSED                                   [ 12%]
tests/mt5/test_connection.py::test_reconnect_policy_delays_and_caps PASSED                                       [ 13%]
tests/mt5/test_connection.py::test_reconnect_policy_rejects_invalid_configuration[kwargs0] PASSED                [ 14%]
tests/mt5/test_connection.py::test_reconnect_policy_rejects_invalid_configuration[kwargs1] PASSED                [ 15%]
tests/mt5/test_connection.py::test_reconnect_policy_rejects_invalid_configuration[kwargs2] PASSED                [ 16%]
tests/mt5/test_connection.py::test_reconnect_policy_rejects_invalid_configuration[kwargs3] PASSED                [ 17%]
tests/mt5/test_connection.py::test_reconnect_policy_rejects_invalid_configuration[kwargs4] PASSED                [ 18%]
tests/mt5/test_connection.py::test_reconnect_policy_rejects_invalid_configuration[kwargs5] PASSED                [ 19%]
tests/mt5/test_market_data.py::test_timeframe_normalization_accepts_enum_case_and_whitespace PASSED              [ 20%]
tests/mt5/test_market_data.py::test_timeframe_normalization_rejects_unknown_values[] PASSED                      [ 21%]
tests/mt5/test_market_data.py::test_timeframe_normalization_rejects_unknown_values[H99] PASSED                   [ 22%]
tests/mt5/test_market_data.py::test_timeframe_normalization_rejects_unknown_values[h4x] PASSED                   [ 23%]
tests/mt5/test_market_data.py::test_timeframe_normalization_rejects_unknown_values[None] PASSED                  [ 24%]
tests/mt5/test_market_data.py::test_timeframe_normalization_rejects_unknown_values[4] PASSED                     [ 25%]
tests/mt5/test_market_data.py::test_epoch_and_datetime_conversion_to_utc PASSED                                  [ 26%]
tests/mt5/test_market_data.py::test_epoch_conversion_rejects_invalid_or_out_of_range_values[True] PASSED         [ 27%]
tests/mt5/test_market_data.py::test_epoch_conversion_rejects_invalid_or_out_of_range_values[nan] PASSED          [ 28%]
tests/mt5/test_market_data.py::test_epoch_conversion_rejects_invalid_or_out_of_range_values[inf] PASSED          [ 29%]
tests/mt5/test_market_data.py::test_epoch_conversion_rejects_invalid_or_out_of_range_values[123] PASSED          [ 30%]
tests/mt5/test_market_data.py::test_epoch_conversion_rejects_invalid_or_out_of_range_values[10000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000] PASSED [ 31%]
tests/mt5/test_market_data.py::test_candle_conversion_supports_mapping_and_attribute_records PASSED              [ 32%]
tests/mt5/test_market_data.py::test_candle_conversion_rejects_missing_and_invalid_fields PASSED                  [ 33%]
tests/mt5/test_market_data.py::test_tick_conversion_prefers_millisecond_timestamp_and_real_volume PASSED         [ 34%]
tests/mt5/test_market_data.py::test_tick_conversion_rejects_missing_or_invalid_fields PASSED                     [ 35%]
tests/mt5/test_market_data.py::test_candle_validator_checks_type_empty_and_ordering PASSED                       [ 36%]
tests/mt5/test_market_data.py::test_adaptive_lookback_normal_and_insufficient_paths PASSED                       [ 37%]
tests/mt5/test_market_data.py::test_adaptive_lookback_rejects_invalid_configuration[kwargs0] PASSED              [ 38%]
tests/mt5/test_market_data.py::test_adaptive_lookback_rejects_invalid_configuration[kwargs1] PASSED              [ 39%]
tests/mt5/test_market_data.py::test_adaptive_lookback_rejects_invalid_configuration[kwargs2] PASSED              [ 40%]
tests/mt5/test_market_data.py::test_adaptive_lookback_rejects_invalid_configuration[kwargs3] PASSED              [ 41%]
tests/mt5/test_market_data.py::test_adaptive_lookback_rejects_invalid_configuration[kwargs4] PASSED              [ 42%]
tests/mt5/test_market_data.py::test_adaptive_lookback_rejects_invalid_runtime_arguments PASSED                   [ 43%]
tests/mt5/test_symbol_metadata.py::test_symbol_metadata_public_export_is_canonical_type PASSED                   [ 44%]
tests/mt5/test_symbol_metadata.py::test_discover_maps_mt5_symbol_record PASSED                                   [ 45%]
tests/mt5/test_symbol_metadata.py::test_discover_rejects_invalid_symbol_name[] PASSED                            [ 46%]
tests/mt5/test_symbol_metadata.py::test_discover_rejects_invalid_symbol_name[ ] PASSED                           [ 47%]
tests/mt5/test_symbol_metadata.py::test_discover_rejects_invalid_symbol_name[None] PASSED                        [ 48%]
tests/mt5/test_symbol_metadata.py::test_discover_rejects_invalid_symbol_name[4] PASSED                           [ 49%]
tests/mt5/test_symbol_metadata.py::test_discover_rejects_invalid_mt5_metadata PASSED                             [ 50%]
tests/mt5/test_symbol_metadata.py::test_available_symbols_is_sorted_unique_and_ignores_invalid_names PASSED      [ 51%]
tests/mt5/test_symbol_metadata.py::test_available_symbols_rejects_non_iterable_result PASSED                     [ 52%]
tests/test_concurrency.py::test_many_threads_share_one_serialized_mt5_client PASSED                              [ 53%]
tests/test_core.py::test_package_version_and_exception_hierarchy PASSED                                          [ 54%]
tests/test_core.py::test_component_status_values PASSED                                                          [ 55%]
tests/test_core.py::test_candle_normalizes_timestamp_and_is_immutable PASSED                                     [ 56%]
tests/test_core.py::test_candle_rejects_invalid_values[kwargs0] PASSED                                           [ 57%]
tests/test_core.py::test_candle_rejects_invalid_values[kwargs1] PASSED                                           [ 58%]
tests/test_core.py::test_candle_rejects_invalid_values[kwargs2] PASSED                                           [ 59%]
tests/test_core.py::test_candle_rejects_invalid_values[kwargs3] PASSED                                           [ 60%]
tests/test_core.py::test_candle_rejects_invalid_values[kwargs4] PASSED                                           [ 61%]
tests/test_core.py::test_candle_rejects_invalid_values[kwargs5] PASSED                                           [ 62%]
tests/test_core.py::test_candle_rejects_invalid_values[kwargs6] PASSED                                           [ 63%]
tests/test_core.py::test_candle_rejects_invalid_values[kwargs7] PASSED                                           [ 64%]
tests/test_core.py::test_tick_validation_and_utc_normalization PASSED                                            [ 65%]
tests/test_core.py::test_symbol_metadata_validates_all_numeric_and_text_fields PASSED                            [ 66%]
tests/test_core.py::test_domain_event_normalizes_and_deep_freezes_builtin_payload_containers PASSED              [ 67%]
tests/test_core.py::test_domain_event_rejects_invalid_envelope[kwargs0] PASSED                                   [ 68%]
tests/test_core.py::test_domain_event_rejects_invalid_envelope[kwargs1] PASSED                                   [ 69%]
tests/test_core.py::test_domain_event_rejects_invalid_envelope[kwargs2] PASSED                                   [ 70%]
tests/test_core.py::test_domain_event_rejects_invalid_envelope[kwargs3] PASSED                                   [ 71%]
tests/test_core.py::test_domain_event_rejects_invalid_envelope[kwargs4] PASSED                                   [ 72%]
tests/test_core.py::test_domain_event_rejects_invalid_envelope[kwargs5] PASSED                                   [ 73%]
tests/test_core.py::test_domain_event_rejects_invalid_envelope[kwargs6] PASSED                                   [ 74%]
tests/test_fuzz_inputs.py::test_generated_valid_candle_records_round_trip_invariants[0] PASSED                   [ 75%]
tests/test_fuzz_inputs.py::test_generated_valid_candle_records_round_trip_invariants[1] PASSED                   [ 76%]
tests/test_fuzz_inputs.py::test_generated_valid_candle_records_round_trip_invariants[7] PASSED                   [ 77%]
tests/test_fuzz_inputs.py::test_generated_valid_candle_records_round_trip_invariants[42] PASSED                  [ 78%]
tests/test_fuzz_inputs.py::test_generated_valid_candle_records_round_trip_invariants[20261204] PASSED            [ 79%]
tests/test_fuzz_inputs.py::test_candle_conversion_rejects_boolean_prices[open-True] PASSED                       [ 80%]
tests/test_fuzz_inputs.py::test_candle_conversion_rejects_boolean_prices[high-False] PASSED                      [ 81%]
tests/test_fuzz_inputs.py::test_candle_conversion_rejects_boolean_prices[low-True] PASSED                        [ 82%]
tests/test_fuzz_inputs.py::test_candle_conversion_rejects_boolean_prices[close-False] PASSED                     [ 83%]
tests/test_fuzz_inputs.py::test_tick_conversion_rejects_boolean_numeric_fields[bid] PASSED                       [ 84%]
tests/test_fuzz_inputs.py::test_tick_conversion_rejects_boolean_numeric_fields[ask] PASSED                       [ 85%]
tests/test_fuzz_inputs.py::test_tick_conversion_rejects_boolean_numeric_fields[last] PASSED                      [ 86%]
tests/test_fuzz_inputs.py::test_tick_conversion_rejects_boolean_numeric_fields[volume] PASSED                    [ 87%]
tests/test_fuzz_inputs.py::test_tick_conversion_rejects_boolean_timestamp[True] PASSED                           [ 88%]
tests/test_fuzz_inputs.py::test_tick_conversion_rejects_boolean_timestamp[False] PASSED                          [ 89%]
tests/test_fuzz_inputs.py::test_tick_conversion_rejects_invalid_millisecond_timestamp[True] PASSED               [ 90%]
tests/test_fuzz_inputs.py::test_tick_conversion_rejects_invalid_millisecond_timestamp[not-a-number] PASSED       [ 91%]
tests/test_probe.py::test_probe_success_reports_safe_terminal_summary PASSED                                     [ 92%]
tests/test_probe.py::test_probe_connection_failure_returns_two_and_closes PASSED                                 [ 93%]
tests/test_probe.py::test_probe_shutdown_failure_returns_two PASSED                                              [ 94%]
tests/test_probe.py::test_probe_rejects_unknown_cli_arguments PASSED                                             [ 95%]
tests/test_probe.py::test_probe_module_entry_point PASSED                                                        [ 96%]
tests/test_stress.py::test_large_candle_batch_preserves_count_order_and_values PASSED                            [ 97%]
tests/test_stress.py::test_large_tick_batch_preserves_millisecond_precision_and_count PASSED                     [ 98%]
tests/test_stress.py::test_validator_handles_large_valid_sequence_and_rejects_last_duplicate PASSED              [100%]

=================================================== tests coverage ====================================================
__________________________________ coverage: platform win32, python 3.13.17-final-0 ___________________________________

Name                                   Stmts   Miss Branch BrPart    Cover   Missing
------------------------------------------------------------------------------------
core\__init__.py                           1      0      0      0  100.00%
core\contracts.py                         79      0     34      0  100.00%
core\errors.py                             5      0      0      0  100.00%
core\events.py                            36      0     16      0  100.00%
core\status.py                             7      0      0      0  100.00%
mt5\__init__.py                            0      0      0      0  100.00%
mt5\connection\__init__.py                 3      0      0      0  100.00%
mt5\connection\client.py                 103      0     24      0  100.00%
mt5\connection\reconnect.py               37      0     20      0  100.00%
mt5\market_data\__init__.py                0      0      0      0  100.00%
mt5\market_data\adaptive_lookback.py      31      0     20      0  100.00%
mt5\market_data\candles.py                38      0      8      0  100.00%
mt5\market_data\ticks.py                  40      0     10      0  100.00%
mt5\market_data\timeframes.py             32      0      4      0  100.00%
mt5\market_data\timeutil.py               19      0      8      0  100.00%
mt5\market_data\validator.py              18      0     12      0  100.00%
mt5\symbol_metadata\__init__.py            3      0      0      0  100.00%
mt5\symbol_metadata\discovery.py          23      0      2      0  100.00%
mt5\symbol_metadata\models.py              2      0      0      0  100.00%
scripts\probe_mt5.py                      30      0      2      0  100.00%
------------------------------------------------------------------------------------
TOTAL                                    507      0    160      0  100.00%
Required test coverage of 95.0% reached. Total coverage: 100.00%
================================================= 99 passed in 2.91s ==================================================
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> python -c "from mt5.connection.client import MT5Client; from mt5.symbol_metadata.discovery import SymbolDiscovery; c=MT5Client();
>> try:
>>  c.connect()
>>  d=SymbolDiscovery(c)
>>  names=d.available_symbols()
>>  print('SYMBOL COUNT:',len(names))
>>  print('AVAILABLE SYMBOLS:')
>>  for name in names[:100]: print(name)
>> finally:
>>  c.close()"
SYMBOL COUNT: 263
AVAILABLE SYMBOLS:
A
AAL
AAPL
ADS
AF
AI
AIA
AIG
AIR
ALV
AMZN
ASXAUD.
AUDCAD.
AUDCHF.
AUDDKK.
AUDHUF.
AUDJPY.
AUDNOK.
AUDNZD.
AUDSEK.
AUDSGD.
AUDUSD.
AUDZAR.
BA
BABA
BAC
BAS
BATS
BAYN
BMW
BN
BNP
BRNUSD.
C
CADCHF.
CADDKK.
CADJPY.
CADMXN.
CADNOK.
CADSEK.
CADSGD.
CHFDKK.
CHFHUF.
CHFJPY.
CHFNOK.
CHFPLN.
CHFSEK.
CHFSGD.
CHFZAR.
CITIC
CKHutchison
CNHJPY.
CNOOC
CS
CSCO
CUCUSD.
CVX
Canon
ChinaMobile
DAXEUR.
DGE
DIS
DJIUSD.
DKKNOK.
DKKSEK.
DLPN
DTE
ESXEUR.
EURAUD.
EURCAD.
EURCHF.
EURCNH.
EURCZK.
EURDKK.
EURGBP.
EURHKD.
EURHUF.
EURILS.
EURJPY.
EURMXN.
EURNOK.
EURNZD.
EURPLN.
EURSEK.
EURSGD.
EURTRY.
EURUSD.
EURZAR.
F
F40EUR.
FDX
FNKO
FTSGBP.
GBPAUD.
GBPCAD.
GBPCHF.
GBPCZK.
GBPDKK.
GBPHKD.
GBPHUF.
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> @'
>> from mt5.connection.client import MT5Client
>> from mt5.symbol_metadata.discovery import SymbolDiscovery
>>
>> client = MT5Client()
>>
>> try:
>>     print("Connecting to MetaTrader 5...")
>>     client.connect()
>>     print("CONNECTED")
>>
>>     discovery = SymbolDiscovery(client)
>>     symbols = discovery.available_symbols()
>>
>>     print(f"\nTOTAL SYMBOLS: {len(symbols)}")
>>     print("\nFIRST 100 BROKER SYMBOLS:")
>>
>>     for index, symbol in enumerate(symbols[:100], 1):
>>         print(f"{index:03d}. {symbol}")
>>
>> finally:
>>     client.close()
>>     print("\nMT5 CONNECTION CLOSED")
>> '@ | python -
Connecting to MetaTrader 5...
CONNECTED

TOTAL SYMBOLS: 263

FIRST 100 BROKER SYMBOLS:
001. A
002. AAL
003. AAPL
004. ADS
005. AF
006. AI
007. AIA
008. AIG
009. AIR
010. ALV
011. AMZN
012. ASXAUD.
013. AUDCAD.
014. AUDCHF.
015. AUDDKK.
016. AUDHUF.
017. AUDJPY.
018. AUDNOK.
019. AUDNZD.
020. AUDSEK.
021. AUDSGD.
022. AUDUSD.
023. AUDZAR.
024. BA
025. BABA
026. BAC
027. BAS
028. BATS
029. BAYN
030. BMW
031. BN
032. BNP
033. BRNUSD.
034. C
035. CADCHF.
036. CADDKK.
037. CADJPY.
038. CADMXN.
039. CADNOK.
040. CADSEK.
041. CADSGD.
042. CHFDKK.
043. CHFHUF.
044. CHFJPY.
045. CHFNOK.
046. CHFPLN.
047. CHFSEK.
048. CHFSGD.
049. CHFZAR.
050. CITIC
051. CKHutchison
052. CNHJPY.
053. CNOOC
054. CS
055. CSCO
056. CUCUSD.
057. CVX
058. Canon
059. ChinaMobile
060. DAXEUR.
061. DGE
062. DIS
063. DJIUSD.
064. DKKNOK.
065. DKKSEK.
066. DLPN
067. DTE
068. ESXEUR.
069. EURAUD.
070. EURCAD.
071. EURCHF.
072. EURCNH.
073. EURCZK.
074. EURDKK.
075. EURGBP.
076. EURHKD.
077. EURHUF.
078. EURILS.
079. EURJPY.
080. EURMXN.
081. EURNOK.
082. EURNZD.
083. EURPLN.
084. EURSEK.
085. EURSGD.
086. EURTRY.
087. EURUSD.
088. EURZAR.
089. F
090. F40EUR.
091. FDX
092. FNKO
093. FTSGBP.
094. GBPAUD.
095. GBPCAD.
096. GBPCHF.
097. GBPCZK.
098. GBPDKK.
099. GBPHKD.
100. GBPHUF.

MT5 CONNECTION CLOSED
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> @'
>> from datetime import UTC, datetime, timedelta
>> import MetaTrader5 as mt5
>>
>> from mt5.connection.client import MT5Client
>> from mt5.symbol_metadata.discovery import SymbolDiscovery
>> from mt5.market_data.ticks import ticks_from_mt5
>> from mt5.market_data.candles import candles_from_mt5
>> from mt5.market_data.validator import validate_candles
>>
>> SYMBOL = "EURUSD."
>>
>> client = MT5Client()
>>
>> try:
>>     print("=" * 60)
>>     print("CONNECTING TO BROKER MT5")
>>     client.connect()
>>     print("CONNECTION: SUCCESS")
>>
>>     # 1. Symbol metadata
>>     print("\n--- SYMBOL METADATA ---")
>>     metadata = SymbolDiscovery(client).discover(SYMBOL)
>>     print("Name:", metadata.name)
>>     print("Digits:", metadata.digits)
>>     print("Point:", metadata.point)
>>     print("Trade tick size:", metadata.trade_tick_size)
>>     print("Contract size:", metadata.trade_contract_size)
>>     print("Base currency:", metadata.currency_base)
>>     print("Profit currency:", metadata.currency_profit)
>>
>>     # 2. Latest tick
>>     print("\n--- LIVE TICK ---")
>>     raw_tick = client.call("symbol_info_tick", SYMBOL)
>>
>>     if raw_tick is None:
>>         print("TICK: NO DATA")
>>     else:
>>         ticks = ticks_from_mt5([raw_tick])
>>         tick = ticks[0]
>>         print("Time UTC:", tick.timestamp.isoformat())
>>         print("Bid:", tick.bid)
>>         print("Ask:", tick.ask)
>>         print("Last:", tick.last)
>>         print("Volume:", tick.volume)
>>
>>     # 3. Five completed M1 candles
>>     print("\n--- LAST 5 COMPLETED M1 CANDLES ---")
>>     raw_rates = client.call(
>>         "copy_rates_from_pos",
>>         SYMBOL,
>>         mt5.TIMEFRAME_M1,
>>         1,
>>         5,
>>     )
>>
>>     if len(raw_rates) == 0:
>>         print("CANDLES: NO DATA")
>>     else:
>>         candles = candles_from_mt5(raw_rates)
>>         validate_candles(candles)
>>
>>         for candle in candles:
>>             print(
>>                 candle.timestamp.isoformat(),
>>                 "O:", candle.open,
>>                 "H:", candle.high,
>>                 "L:", candle.low,
>>                 "C:", candle.close,
>>                 "TickVolume:", candle.tick_volume,
>>             )
>>
>>         print("CANDLE VALIDATION: PASSED")
>>
>>     print("\nMARKET DATA TEST: COMPLETED")
>>
>> finally:
>>     client.close()
>>     print("MT5 CONNECTION CLOSED")
>> '@ | python -
============================================================
CONNECTING TO BROKER MT5
CONNECTION: SUCCESS

--- SYMBOL METADATA ---
Name: EURUSD.
Digits: 5
Point: 1e-05
Trade tick size: 1e-05
Contract size: 100000.0
Base currency: EUR
Profit currency: USD

--- LIVE TICK ---
Time UTC: 2026-12-04T14:08:05.245000+00:00
Bid: 1.0832600000000001
Ask: 1.08335
Last: 0.0
Volume: 0.0

--- LAST 5 COMPLETED M1 CANDLES ---
2026-12-04T14:03:00+00:00 O: 1.08363 H: 1.0836999999999999 L: 1.08332 C: 1.08355 TickVolume: 145
2026-12-04T14:04:00+00:00 O: 1.08358 H: 1.08362 L: 1.08327 C: 1.08346 TickVolume: 125
2026-12-04T14:05:00+00:00 O: 1.08345 H: 1.08363 L: 1.08331 C: 1.08331 TickVolume: 144
2026-12-04T14:06:00+00:00 O: 1.0833 H: 1.0835 L: 1.08315 C: 1.08322 TickVolume: 123
2026-12-04T14:07:00+00:00 O: 1.08325 H: 1.08342 L: 1.08325 C: 1.08333 TickVolume: 122
CANDLE VALIDATION: PASSED

MARKET DATA TEST: COMPLETED
MT5 CONNECTION CLOSED
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> @'
>> import time
>> from datetime import UTC, datetime
>>
>> from mt5.connection.client import MT5Client
>> from mt5.market_data.ticks import ticks_from_mt5
>>
>> SYMBOL = "EURUSD."
>> DURATION_SECONDS = 600
>> INTERVAL_SECONDS = 1
>>
>> client = MT5Client()
>> success = 0
>> failures = 0
>> last_tick_time = None
>>
>> try:
>>     print("CONNECTING TO MT5...")
>>     client.connect()
>>     print("CONNECTION: SUCCESS")
>>     print("SOAK TEST: 10 MINUTES")
>>
>>     deadline = time.monotonic() + DURATION_SECONDS
>>
>>     while time.monotonic() < deadline:
>>         try:
>>             raw = client.call("symbol_info_tick", SYMBOL)
>>             tick = ticks_from_mt5([raw])[0]
>>
>>             if last_tick_time and tick.timestamp < last_tick_time:
>>                 raise RuntimeError("Tick timestamp moved backwards")
>>
>>             last_tick_time = tick.timestamp
>>             success += 1
>>
>>         except Exception as exc:
>>             failures += 1
>>             print("ERROR:", repr(exc))
>>
>>         time.sleep(INTERVAL_SECONDS)
>>
>>     print("\n========== RESULTS ==========")
>>     print("Successful reads:", success)
>>     print("Failed reads:", failures)
>>     print("Last tick UTC:", last_tick_time)
>>     print("TEST COMPLETED")
>>
>> finally:
>>     client.close()
>>     print("MT5 CONNECTION CLOSED")
>> '@ | python -
CONNECTING TO MT5...
CONNECTION: SUCCESS
SOAK TEST: 10 MINUTES

========== RESULTS ==========
Successful reads: 599
Failed reads: 0
Last tick UTC: 2026-12-04 14:20:01.612000+00:00
TEST COMPLETED
MT5 CONNECTION CLOSED
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> @'
>> import time
>> from datetime import datetime, UTC
>>
>> from mt5.connection.client import MT5Client
>> from mt5.market_data.ticks import ticks_from_mt5
>>
>> SYMBOL = "EURUSD."
>> TOTAL_HOURS = 6
>> INTERVAL_SECONDS = 1
>>
>> client = MT5Client()
>>
>> total_success = 0
>> total_failures = 0
>> total_time_reversals = 0
>> total_timestamp_changes = 0
>> last_tick_time = None
>>
>> hour_success = 0
>> hour_failures = 0
>> hour_changes = 0
>> hour_number = 1
>>
>> def report(label):
>>     elapsed = time.monotonic() - start
>>     total = total_success + total_failures
>>     rate = (total_success / total * 100) if total else 0
>>
>>     print("\n" + "=" * 60, flush=True)
>>     print(label, flush=True)
>>     print("Elapsed minutes:", round(elapsed / 60, 2), flush=True)
>>     print("Total successful reads:", total_success, flush=True)
>>     print("Total failed reads:", total_failures, flush=True)
>>     print("Success rate:", f"{rate:.4f}%", flush=True)
>>     print("Timestamp reversals:", total_time_reversals, flush=True)
>>     print("Timestamp changes:", total_timestamp_changes, flush=True)
>>     print("Last tick UTC:", last_tick_time, flush=True)
>>     print("=" * 60 + "\n", flush=True)
>>
>> try:
>>     print("CONNECTING TO MT5...", flush=True)
>>     client.connect()
>>     print("CONNECTION: SUCCESS", flush=True)
>>     print("SIX-HOUR CONTINUOUS TEST STARTED", flush=True)
>>
>>     start = time.monotonic()
>>     next_report = start + 3600
>>     deadline = start + TOTAL_HOURS * 3600
>>
>>     while time.monotonic() < deadline:
>>         try:
>>             raw = client.call("symbol_info_tick", SYMBOL)
>>             tick = ticks_from_mt5([raw])[0]
>>
>>             if last_tick_time is not None:
>>                 if tick.timestamp < last_tick_time:
>>                     total_time_reversals += 1
>>                 elif tick.timestamp > last_tick_time:
>>                     total_timestamp_changes += 1
>>                     hour_changes += 1
>>
>>             last_tick_time = tick.timestamp
>>             total_success += 1
>>             hour_success += 1
>>
>>         except Exception as exc:
>>             total_failures += 1
>>             hour_failures += 1
>>             print("READ ERROR:", repr(exc), flush=True)
>>
>>         now = time.monotonic()
>>
>>         if now >= next_report:
>>             report(f"HOUR {hour_number} COMPLETED")
>>             print(
>>                 "Hour successful reads:", hour_success,
>>                 "| Hour failures:", hour_failures,
>>                 "| New tick timestamps:", hour_changes,
>>                 flush=True,
>>             )
>>
>>             hour_number += 1
>>             hour_success = 0
>>             hour_failures = 0
>>             hour_changes = 0
>>             next_report += 3600
>>
>>         time.sleep(INTERVAL_SECONDS)
>>
>>     report("SIX-HOUR TEST COMPLETED")
>>
>> finally:
>>     client.close()
>>     print("MT5 CONNECTION CLOSED", flush=True)
>> '@ | python -
CONNECTING TO MT5...
CONNECTION: SUCCESS
SIX-HOUR CONTINUOUS TEST STARTED

============================================================
HOUR 1 COMPLETED
Elapsed minutes: 60.01
Total successful reads: 3593
Total failed reads: 0
Success rate: 100.0000%
Timestamp reversals: 0
Timestamp changes: 2955
Last tick UTC: 2026-12-04 15:24:27.305000+00:00
============================================================

Hour successful reads: 3593 | Hour failures: 0 | New tick timestamps: 2955

============================================================
HOUR 2 COMPLETED
Elapsed minutes: 120.01
Total successful reads: 7184
Total failed reads: 0
Success rate: 100.0000%
Timestamp reversals: 0
Timestamp changes: 5504
Last tick UTC: 2026-12-04 16:24:27.031000+00:00
============================================================

Hour successful reads: 3591 | Hour failures: 0 | New tick timestamps: 2549
MT5 CONNECTION CLOSED
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> @'
>> import time
>> import ctypes
>> import tracemalloc
>> from ctypes import wintypes
>>
>> from mt5.connection.client import MT5Client
>> from mt5.market_data.ticks import ticks_from_mt5
>>
>> SYMBOL = "EURUSD."
>> DURATION = 30 * 60
>> INTERVAL = 1
>>
>> class PROCESS_MEMORY_COUNTERS(ctypes.Structure):
>>     _fields_ = [
>>         ("cb", wintypes.DWORD),
>>         ("PageFaultCount", wintypes.DWORD),
>>         ("PeakWorkingSetSize", ctypes.c_size_t),
>>         ("WorkingSetSize", ctypes.c_size_t),
>>         ("QuotaPeakPagedPoolUsage", ctypes.c_size_t),
>>         ("QuotaPagedPoolUsage", ctypes.c_size_t),
>>         ("QuotaPeakNonPagedPoolUsage", ctypes.c_size_t),
>>         ("QuotaNonPagedPoolUsage", ctypes.c_size_t),
>>         ("PagefileUsage", ctypes.c_size_t),
>>         ("PeakPagefileUsage", ctypes.c_size_t),
>>     ]
>>
>> kernel32 = ctypes.WinDLL("kernel32", use_last_error=True)
>> psapi = ctypes.WinDLL("psapi", use_last_error=True)
>>
>> kernel32.GetCurrentProcess.restype = wintypes.HANDLE
>>
>> psapi.GetProcessMemoryInfo.argtypes = [
>>     wintypes.HANDLE,
>>     ctypes.POINTER(PROCESS_MEMORY_COUNTERS),
>>     wintypes.DWORD,
>> ]
>> psapi.GetProcessMemoryInfo.restype = wintypes.BOOL
>>
>> def memory_mb():
>>     counters = PROCESS_MEMORY_COUNTERS()
>>     counters.cb = ctypes.sizeof(counters)
>>
>>     ok = psapi.GetProcessMemoryInfo(
>>         kernel32.GetCurrentProcess(),
>>         ctypes.byref(counters),
>>         counters.cb,
>>     )
>>
>>     if not ok:
>>         raise ctypes.WinError(ctypes.get_last_error())
>>
>>     return counters.WorkingSetSize / (1024 * 1024)
>>
>> client = MT5Client()
>> success = 0
>> failures = 0
>> last_tick_time = None
>> reversals = 0
>>
>> tracemalloc.start()
>>
>> try:
>>     print("CONNECTING TO MT5...", flush=True)
>>     client.connect()
>>     print("CONNECTION: SUCCESS", flush=True)
>>
>>     baseline_memory = memory_mb()
>>     baseline_python, _ = tracemalloc.get_traced_memory()
>>
>>     print("BASELINE PROCESS MEMORY:", round(baseline_memory, 2), "MB")
>>     print("MEMORY TEST: 30 MINUTES", flush=True)
>>
>>     start = time.monotonic()
>>     deadline = start + DURATION
>>     next_report = start + 60
>>
>>     while time.monotonic() < deadline:
>>         try:
>>             raw = client.call("symbol_info_tick", SYMBOL)
>>             tick = ticks_from_mt5([raw])[0]
>>
>>             if last_tick_time and tick.timestamp < last_tick_time:
>>                 reversals += 1
>>
>>             last_tick_time = tick.timestamp
>>             success += 1
>>
>>         except Exception as exc:
>>             failures += 1
>>             print("READ ERROR:", repr(exc), flush=True)
>>
>>         now = time.monotonic()
>>
>>         if now >= next_report:
>>             process_memory = memory_mb()
>>             python_current, python_peak = tracemalloc.get_traced_memory()
>>
>>             print(
>>                 "ELAPSED:", round((now - start) / 60, 1), "min",
>>                 "| READS:", success,
>>                 "| ERRORS:", failures,
>>                 "| PROCESS MB:", round(process_memory, 2),
>>                 "| PROCESS DELTA MB:", round(process_memory - baseline_memory, 2),
>>                 "| PYTHON MB:", round(python_current / 1048576, 2),
>>                 "| PYTHON PEAK MB:", round(python_peak / 1048576, 2),
>>                 "| TIMESTAMP REVERSALS:", reversals,
>>                 flush=True,
>>             )
>>
>>             next_report += 60
>>
>>         time.sleep(INTERVAL)
>>
>>     final_memory = memory_mb()
>>     final_python, peak_python = tracemalloc.get_traced_memory()
>>
>>     print("\n========== FINAL RESULTS ==========", flush=True)
>>     print("Successful reads:", success, flush=True)
>>     print("Failed reads:", failures, flush=True)
>>     print("Timestamp reversals:", reversals, flush=True)
>>     print("Baseline process MB:", round(baseline_memory, 2), flush=True)
>>     print("Final process MB:", round(final_memory, 2), flush=True)
>>     print("Process memory change MB:", round(final_memory - baseline_memory, 2), flush=True)
>>     print("Python current MB:", round(final_python / 1048576, 2), flush=True)
>>     print("Python peak MB:", round(peak_python / 1048576, 2), flush=True)
>>     print("TEST COMPLETED", flush=True)
>>
>> finally:
>>     client.close()
>>     tracemalloc.stop()
>>     print("MT5 CONNECTION CLOSED", flush=True)
>> '@ | python -
CONNECTING TO MT5...
CONNECTION: SUCCESS
BASELINE PROCESS MEMORY: 34.23 MB
MEMORY TEST: 30 MINUTES
ELAPSED: 1.0 min | READS: 61 | ERRORS: 0 | PROCESS MB: 34.23 | PROCESS DELTA MB: -0.01 | PYTHON MB: 5.5 | PYTHON PEAK MB: 5.5 | TIMESTAMP REVERSALS: 0
ELAPSED: 2.0 min | READS: 121 | ERRORS: 0 | PROCESS MB: 34.23 | PROCESS DELTA MB: -0.0 | PYTHON MB: 5.5 | PYTHON PEAK MB: 5.5 | TIMESTAMP REVERSALS: 0
ELAPSED: 3.0 min | READS: 181 | ERRORS: 0 | PROCESS MB: 34.24 | PROCESS DELTA MB: 0.0 | PYTHON MB: 5.51 | PYTHON PEAK MB: 5.51 | TIMESTAMP REVERSALS: 0
ELAPSED: 4.0 min | READS: 241 | ERRORS: 0 | PROCESS MB: 34.24 | PROCESS DELTA MB: 0.0 | PYTHON MB: 5.51 | PYTHON PEAK MB: 5.51 | TIMESTAMP REVERSALS: 0
ELAPSED: 5.0 min | READS: 301 | ERRORS: 0 | PROCESS MB: 34.41 | PROCESS DELTA MB: 0.18 | PYTHON MB: 5.51 | PYTHON PEAK MB: 5.51 | TIMESTAMP REVERSALS: 0
ELAPSED: 6.0 min | READS: 360 | ERRORS: 0 | PROCESS MB: 16.31 | PROCESS DELTA MB: -17.93 | PYTHON MB: 5.51 | PYTHON PEAK MB: 5.52 | TIMESTAMP REVERSALS: 0
ELAPSED: 7.0 min | READS: 420 | ERRORS: 0 | PROCESS MB: 16.36 | PROCESS DELTA MB: -17.88 | PYTHON MB: 5.52 | PYTHON PEAK MB: 5.52 | TIMESTAMP REVERSALS: 0
ELAPSED: 8.0 min | READS: 480 | ERRORS: 0 | PROCESS MB: 16.39 | PROCESS DELTA MB: -17.85 | PYTHON MB: 5.52 | PYTHON PEAK MB: 5.52 | TIMESTAMP REVERSALS: 0
ELAPSED: 9.0 min | READS: 540 | ERRORS: 0 | PROCESS MB: 16.45 | PROCESS DELTA MB: -17.79 | PYTHON MB: 5.52 | PYTHON PEAK MB: 5.52 | TIMESTAMP REVERSALS: 0
ELAPSED: 10.0 min | READS: 600 | ERRORS: 0 | PROCESS MB: 16.54 | PROCESS DELTA MB: -17.69 | PYTHON MB: 5.53 | PYTHON PEAK MB: 5.53 | TIMESTAMP REVERSALS: 0
ELAPSED: 11.0 min | READS: 660 | ERRORS: 0 | PROCESS MB: 15.96 | PROCESS DELTA MB: -18.28 | PYTHON MB: 5.53 | PYTHON PEAK MB: 5.53 | TIMESTAMP REVERSALS: 0
ELAPSED: 12.0 min | READS: 719 | ERRORS: 0 | PROCESS MB: 16.0 | PROCESS DELTA MB: -18.24 | PYTHON MB: 5.53 | PYTHON PEAK MB: 5.53 | TIMESTAMP REVERSALS: 0
ELAPSED: 13.0 min | READS: 779 | ERRORS: 0 | PROCESS MB: 16.05 | PROCESS DELTA MB: -18.18 | PYTHON MB: 5.53 | PYTHON PEAK MB: 5.53 | TIMESTAMP REVERSALS: 0
ELAPSED: 14.0 min | READS: 839 | ERRORS: 0 | PROCESS MB: 17.68 | PROCESS DELTA MB: -16.56 | PYTHON MB: 5.54 | PYTHON PEAK MB: 5.54 | TIMESTAMP REVERSALS: 0
ELAPSED: 15.0 min | READS: 899 | ERRORS: 0 | PROCESS MB: 17.69 | PROCESS DELTA MB: -16.54 | PYTHON MB: 5.54 | PYTHON PEAK MB: 5.54 | TIMESTAMP REVERSALS: 0
ELAPSED: 16.0 min | READS: 959 | ERRORS: 0 | PROCESS MB: 17.25 | PROCESS DELTA MB: -16.99 | PYTHON MB: 5.54 | PYTHON PEAK MB: 5.54 | TIMESTAMP REVERSALS: 0
ELAPSED: 17.0 min | READS: 1019 | ERRORS: 0 | PROCESS MB: 17.27 | PROCESS DELTA MB: -16.96 | PYTHON MB: 5.54 | PYTHON PEAK MB: 5.55 | TIMESTAMP REVERSALS: 0
ELAPSED: 18.0 min | READS: 1078 | ERRORS: 0 | PROCESS MB: 17.28 | PROCESS DELTA MB: -16.96 | PYTHON MB: 5.55 | PYTHON PEAK MB: 5.55 | TIMESTAMP REVERSALS: 0
ELAPSED: 19.0 min | READS: 1138 | ERRORS: 0 | PROCESS MB: 17.3 | PROCESS DELTA MB: -16.93 | PYTHON MB: 5.55 | PYTHON PEAK MB: 5.55 | TIMESTAMP REVERSALS: 0
ELAPSED: 20.0 min | READS: 1198 | ERRORS: 0 | PROCESS MB: 17.42 | PROCESS DELTA MB: -16.81 | PYTHON MB: 5.55 | PYTHON PEAK MB: 5.55 | TIMESTAMP REVERSALS: 0
ELAPSED: 21.0 min | READS: 1258 | ERRORS: 0 | PROCESS MB: 15.61 | PROCESS DELTA MB: -18.62 | PYTHON MB: 5.56 | PYTHON PEAK MB: 5.56 | TIMESTAMP REVERSALS: 0
ELAPSED: 22.0 min | READS: 1318 | ERRORS: 0 | PROCESS MB: 15.65 | PROCESS DELTA MB: -18.59 | PYTHON MB: 5.56 | PYTHON PEAK MB: 5.56 | TIMESTAMP REVERSALS: 0
ELAPSED: 23.0 min | READS: 1377 | ERRORS: 0 | PROCESS MB: 15.69 | PROCESS DELTA MB: -18.54 | PYTHON MB: 5.56 | PYTHON PEAK MB: 5.56 | TIMESTAMP REVERSALS: 0
ELAPSED: 24.0 min | READS: 1437 | ERRORS: 0 | PROCESS MB: 15.76 | PROCESS DELTA MB: -18.47 | PYTHON MB: 5.56 | PYTHON PEAK MB: 5.56 | TIMESTAMP REVERSALS: 0
ELAPSED: 25.0 min | READS: 1497 | ERRORS: 0 | PROCESS MB: 15.84 | PROCESS DELTA MB: -18.39 | PYTHON MB: 5.57 | PYTHON PEAK MB: 5.57 | TIMESTAMP REVERSALS: 0
ELAPSED: 26.0 min | READS: 1557 | ERRORS: 0 | PROCESS MB: 15.65 | PROCESS DELTA MB: -18.58 | PYTHON MB: 5.57 | PYTHON PEAK MB: 5.57 | TIMESTAMP REVERSALS: 0
ELAPSED: 27.0 min | READS: 1617 | ERRORS: 0 | PROCESS MB: 15.7 | PROCESS DELTA MB: -18.54 | PYTHON MB: 5.57 | PYTHON PEAK MB: 5.57 | TIMESTAMP REVERSALS: 0
ELAPSED: 28.0 min | READS: 1677 | ERRORS: 0 | PROCESS MB: 15.73 | PROCESS DELTA MB: -18.5 | PYTHON MB: 5.57 | PYTHON PEAK MB: 5.58 | TIMESTAMP REVERSALS: 0
ELAPSED: 29.0 min | READS: 1736 | ERRORS: 0 | PROCESS MB: 15.94 | PROCESS DELTA MB: -18.29 | PYTHON MB: 5.58 | PYTHON PEAK MB: 5.58 | TIMESTAMP REVERSALS: 0

========== FINAL RESULTS ==========
Successful reads: 1795
Failed reads: 0
Timestamp reversals: 0
Baseline process MB: 34.23
Final process MB: 15.97
Process memory change MB: -18.26
Python current MB: 5.58
Python peak MB: 5.58
TEST COMPLETED
MT5 CONNECTION CLOSED
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> @'
>> import time
>>
>> from mt5.connection.client import MT5Client
>> from mt5.connection.reconnect import ReconnectPolicy
>> from mt5.market_data.ticks import tick_from_mt5
>> from core.errors import MT5UnavailableError, MT5OperationError
>>
>> SYMBOL = "EURUSD."
>> policy = ReconnectPolicy(
>>     max_attempts=5,
>>     initial_delay_seconds=2,
>>     max_delay_seconds=16,
>>     multiplier=2,
>> )
>>
>> client = MT5Client()
>>
>> def read_tick():
>>     raw = client.call("symbol_info_tick", SYMBOL)
>>     return tick_from_mt5(raw)
>>
>> try:
>>     print("PHASE 1: INITIAL CONNECTION", flush=True)
>>     client.connect()
>>
>>     initial_tick = read_tick()
>>     print("INITIAL CONNECTION: PASS", flush=True)
>>     print("INITIAL TICK:", initial_tick, flush=True)
>>
>>     input(
>>         "\nMT5 را از رابط گرافیکی ببند. "
>>         "پس از بسته‌شدن کامل ترمینال، Enter بزن: "
>>     )
>>
>>     print("\nPHASE 2: DISCONNECTION DETECTION", flush=True)
>>
>>     try:
>>         read_tick()
>>         print(
>>             "INCONCLUSIVE: MT5 is still responding. "
>>             "Disconnect was not detected.",
>>             flush=True,
>>         )
>>         raise SystemExit(2)
>>
>>     except MT5UnavailableError as exc:
>>         print("DISCONNECTION DETECTED: PASS", flush=True)
>>         print("DETAIL:", repr(exc), flush=True)
>>
>>     except MT5OperationError as exc:
>>         print("INCONCLUSIVE: operation failed, not proof of disconnection.", flush=True)
>>         print("DETAIL:", repr(exc), flush=True)
>>         raise SystemExit(3)
>>
>>     if client.connected:
>>         print("FAIL: client still reports connected.", flush=True)
>>         raise SystemExit(4)
>>
>>     input(
>>         "\nاکنون MT5 را دوباره باز کن و منتظر اتصال به بروکر بمان. "
>>         "سپس Enter بزن: "
>>     )
>>
>>     print("\nPHASE 3: CONTROLLED RECONNECTION", flush=True)
>>
>>     recovered = False
>>
>>     for attempt in range(1, policy.max_attempts + 1):
>>         try:
>>             print(f"RECONNECT ATTEMPT {attempt}", flush=True)
>>
>>             client.connect()
>>
>>             if not client.connected:
>>                 raise RuntimeError("Client did not enter connected state")
>>
>>             tick = read_tick()
>>
>>             print("RECONNECTION: PASS", flush=True)
>>             print("RECOVERED TICK:", tick, flush=True)
>>
>>             recovered = True
>>             break
>>
>>         except MT5UnavailableError as exc:
>>             print("ATTEMPT FAILED:", repr(exc), flush=True)
>>
>>             if attempt < policy.max_attempts:
>>                 delay = policy.delay_for(attempt)
>>                 print(f"WAITING {delay} SECONDS", flush=True)
>>                 time.sleep(delay)
>>
>>         except Exception as exc:
>>             print("UNEXPECTED RECOVERY ERROR:", repr(exc), flush=True)
>>             break
>>
>>     print("\n========== FINAL RESULT ==========", flush=True)
>>     print("Initial connection: PASS", flush=True)
>>     print("Disconnection detection: PASS", flush=True)
>>     print("Reconnection:", "PASS" if recovered else "FAIL", flush=True)
>>
>>     if recovered:
>>         print("OVERALL: PASS", flush=True)
>>     else:
>>         print("OVERALL: FAIL", flush=True)
>>
>> finally:
>>     client.close()
>>     print("MT5 CLIENT CLOSED", flush=True)
>> '@ | python -
PHASE 1: INITIAL CONNECTION
INITIAL CONNECTION: PASS
INITIAL TICK: Tick(timestamp=datetime.datetime(2026, 12, 4, 17, 8, 5, 978000, tzinfo=datetime.timezone.utc), bid=1.08409, ask=1.08418, last=0.0, volume=0.0)

MT5 ?? ?? ???? ??????? ????. ?? ?? ???????? ???? ???????? Enter ???: MT5 CLIENT CLOSED
Traceback (most recent call last):
  File "<stdin>", line 30, in <module>
EOFError: EOF when reading a line
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> Read-Host "برای ادامه Enter بزن"
برای ادامه Enter بزن:

(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> $script = @'
>> import time
>> import sys
>>
>> from mt5.connection.client import MT5Client
>> from mt5.connection.reconnect import ReconnectPolicy
>> from mt5.market_data.ticks import tick_from_mt5
>> from core.errors import MT5UnavailableError, MT5OperationError
>>
>> SYMBOL = "EURUSD."
>>
>> policy = ReconnectPolicy(
>>     max_attempts=5,
>>     initial_delay_seconds=2,
>>     max_delay_seconds=16,
>>     multiplier=2,
>> )
>>
>> client = MT5Client()
>> recovered = False
>> disconnect_detected = False
>>
>> def read_tick():
>>     raw = client.call("symbol_info_tick", SYMBOL)
>>     return tick_from_mt5(raw)
>>
>> try:
>>     print("PHASE 1: INITIAL CONNECTION", flush=True)
>>
>>     client.connect()
>>     initial_tick = read_tick()
>>
>>     print("INITIAL CONNECTION: PASS", flush=True)
>>     print("INITIAL TICK:", initial_tick, flush=True)
>>
>>     input(
>>         "\nاکنون MT5 را کاملاً ببند. "
>>         "پس از بسته‌شدن ترمینال Enter بزن: "
>>     )
>>
>>     print("\nPHASE 2: DISCONNECTION DETECTION", flush=True)
>>
>>     try:
>>         read_tick()
>>         print("FAIL: MT5 still responds.", flush=True)
>>         sys.exit(2)
>>
>>     except MT5UnavailableError as exc:
>>         disconnect_detected = True
>>         print("DISCONNECTION DETECTED: PASS", flush=True)
>>         print("DETAIL:", repr(exc), flush=True)
>>
>>     except MT5OperationError as exc:
>>         print("INCONCLUSIVE: operation error:", repr(exc), flush=True)
>>         sys.exit(3)
>>
>>     if client.connected:
>>         print("FAIL: connected state is still True.", flush=True)
>>         sys.exit(4)
>>
>>     print("CLIENT STATE: DISCONNECTED", flush=True)
>>
>>     input(
>>         "\nاکنون MT5 را باز کن و منتظر اتصال به بروکر بمان. "
>>         "سپس Enter بزن: "
>>     )
>>
>>     print("\nPHASE 3: RECONNECTION", flush=True)
>>
>>     for attempt in range(1, policy.max_attempts + 1):
>>         try:
>>             print(f"RECONNECT ATTEMPT: {attempt}", flush=True)
>>
>>             client.connect()
>>             tick = read_tick()
>>
>>             print("RECONNECTION: PASS", flush=True)
>>             print("RECOVERED TICK:", tick, flush=True)
>>
>>             recovered = True
>>             break
>>
>>         except MT5UnavailableError as exc:
>>             print("ATTEMPT FAILED:", repr(exc), flush=True)
>>
>>             if attempt < policy.max_attempts:
>>                 delay = policy.delay_for(attempt)
>>                 print(f"WAITING {delay} SECONDS", flush=True)
>>                 time.sleep(delay)
>>
>>         except Exception as exc:
>>             print("UNEXPECTED ERROR:", repr(exc), flush=True)
>>             break
>>
>>     print("\n========== FINAL RESULT ==========", flush=True)
>>     print("INITIAL CONNECTION: PASS", flush=True)
>>     print("DISCONNECTION DETECTION:",
>>           "PASS" if disconnect_detected else "FAIL", flush=True)
>>     print("RECONNECTION:", "PASS" if recovered else "FAIL", flush=True)
>>
>>     print(
>>         "OVERALL:",
>>         "PASS" if disconnect_detected and recovered else "FAIL",
>>         flush=True,
>>     )
>>
>> finally:
>>     try:
>>         client.close()
>>         print("MT5 CLIENT CLOSED", flush=True)
>>     except Exception as exc:
>>         print("CLIENT CLOSE ERROR:", repr(exc), flush=True)
>> '@
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> $testFile = Join-Path $env:TEMP "mt5_recovery_test.py"
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> Set-Content -Path $testFile -Value $script -Encoding utf8
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> python $testFile
PHASE 1: INITIAL CONNECTION
INITIAL CONNECTION: PASS
INITIAL TICK: Tick(timestamp=datetime.datetime(2026, 12, 4, 17, 11, 52, 54000, tzinfo=datetime.timezone.utc), bid=1.084, ask=1.08411, last=0.0, volume=0.0)

اکنون MT5 را کاملاً ببند. پس از بسته‌شدن ترمینال Enter بزن:

PHASE 2: DISCONNECTION DETECTION
DISCONNECTION DETECTED: PASS
DETAIL: MT5UnavailableError("MT5 terminal is unavailable: (-10001, 'IPC send failed')")
CLIENT STATE: DISCONNECTED

اکنون MT5 را باز کن و منتظر اتصال به بروکر بمان. سپس Enter بزن:

PHASE 3: RECONNECTION
RECONNECT ATTEMPT: 1
RECONNECTION: PASS
RECOVERED TICK: Tick(timestamp=datetime.datetime(2026, 12, 4, 17, 15, 13, 469000, tzinfo=datetime.timezone.utc), bid=1.08379, ask=1.08389, last=0.0, volume=0.0)

========== FINAL RESULT ==========
INITIAL CONNECTION: PASS
DISCONNECTION DETECTION: PASS
RECONNECTION: PASS
OVERALL: PASS
MT5 CLIENT CLOSED
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> $script = @'
>> import json
>> import subprocess
>> import time
>> from datetime import datetime, timezone
>> from pathlib import Path
>>
>> from mt5.connection.client import MT5Client
>> from mt5.connection.reconnect import ReconnectPolicy
>> from mt5.market_data.ticks import tick_from_mt5
>> from core.errors import MT5UnavailableError, MT5OperationError
>>
>> TERMINAL = Path(r"C:\Program Files\MetaTrader 5\terminal64.exe")
>> SYMBOL = "EURUSD."
>> CYCLES = 20
>> MAX_TICK_AGE_SECONDS = 300
>>
>> policy = ReconnectPolicy(
>>     max_attempts=12,
>>     initial_delay_seconds=2,
>>     max_delay_seconds=10,
>>     multiplier=2,
>> )
>>
>> client = MT5Client(terminal_path=str(TERMINAL))
>> results = []
>> unexpected_errors = 0
>> close_errors = 0
>> test_error = None
>> baseline_login = None
>> baseline_server = None
>>
>>
>> def log(message):
>>     print(
>>         f"[{datetime.now(timezone.utc).isoformat()}] {message}",
>>         flush=True,
>>     )
>>
>>
>> def powershell(command, timeout=40):
>>     result = subprocess.run(
>>         [
>>             "powershell.exe",
>>             "-NoProfile",
>>             "-NonInteractive",
>>             "-ExecutionPolicy",
>>             "Bypass",
>>             "-Command",
>>             command,
>>         ],
>>         capture_output=True,
>>         text=True,
>>         timeout=timeout,
>>     )
>>
>>     if result.returncode != 0:
>>         raise RuntimeError(
>>             f"PowerShell failed: {result.stderr.strip()} "
>>             f"{result.stdout.strip()}"
>>         )
>>
>>     return result.stdout.strip()
>>
>>
>> def exact_pids():
>>     target = str(TERMINAL).replace("'", "''")
>>
>>     command = (
>>         "$ErrorActionPreference = 'Stop'; "
>>         f"$target = '{target}'; "
>>         "$items = @(Get-CimInstance Win32_Process "
>>         "-Filter \"Name='terminal64.exe'\" | "
>>         "Where-Object { $_.ExecutablePath -and "
>>         "$_.ExecutablePath.Equals("
>>         "$target, [StringComparison]::OrdinalIgnoreCase) }); "
>>         "$items | ForEach-Object { $_.ProcessId }"
>>     )
>>
>>     output = powershell(command)
>>
>>     if not output:
>>         return []
>>
>>     return [int(line.strip()) for line in output.splitlines() if line.strip()]
>>
>>
>> def wait_for_process_count(expected, timeout=30):
>>     deadline = time.monotonic() + timeout
>>
>>     while time.monotonic() < deadline:
>>         pids = exact_pids()
>>
>>         if len(pids) > 1:
>>             raise RuntimeError(
>>                 f"Multiple matching terminal processes found: {pids}"
>>             )
>>
>>         if len(pids) == expected:
>>             return pids
>>
>>         time.sleep(0.5)
>>
>>     raise TimeoutError(
>>         f"Expected {expected} terminal process(es); "
>>         f"last observed: {exact_pids()}"
>>     )
>>
>>
>> def close_terminal(pid):
>>     command = (
>>         "$ErrorActionPreference = 'Stop'; "
>>         f"$p = Get-Process -Id {pid} -ErrorAction Stop; "
>>         "if (-not $p.CloseMainWindow()) { "
>>         "throw 'Terminal did not accept graceful close request' "
>>         "}; "
>>         "if (-not $p.WaitForExit(30000)) { "
>>         "throw 'Terminal did not close within 30 seconds' "
>>         "}; "
>>         "'TERMINAL_CLOSED'"
>>     )
>>
>>     output = powershell(command, timeout=40)
>>
>>     if "TERMINAL_CLOSED" not in output:
>>         raise RuntimeError(f"Unexpected close result: {output}")
>>
>>
>> def launch_terminal():
>>     subprocess.Popen(
>>         [str(TERMINAL)],
>>         cwd=str(TERMINAL.parent),
>>         close_fds=True,
>>     )
>>
>>     return wait_for_process_count(expected=1, timeout=30)[0]
>>
>>
>> def read_tick():
>>     raw = client.call("symbol_info_tick", SYMBOL)
>>     return tick_from_mt5(raw)
>>
>>
>> def validate_tick(tick):
>>     now = datetime.now(timezone.utc)
>>
>>     if tick.timestamp.tzinfo is None:
>>         raise ValueError("Tick timestamp is not timezone-aware")
>>
>>     age = (now - tick.timestamp).total_seconds()
>>
>>     if age < -10:
>>         raise ValueError(f"Tick timestamp is in the future: {age:.2f}s")
>>
>>     if age > MAX_TICK_AGE_SECONDS:
>>         raise ValueError(f"Tick is stale: {age:.2f}s old")
>>
>>     if tick.bid <= 0 or tick.ask <= 0:
>>         raise ValueError("Invalid bid/ask")
>>
>>     if tick.ask < tick.bid:
>>         raise ValueError("Ask is lower than bid")
>>
>>     return round(age, 2)
>>
>>
>> def verify_account():
>>     account = client.call("account_info")
>>
>>     if account.login != baseline_login:
>>         raise RuntimeError("Account login changed")
>>
>>     if account.server != baseline_server:
>>         raise RuntimeError("Broker server changed")
>>
>>
>> def recover_connection():
>>     global unexpected_errors, close_errors
>>
>>     for attempt in range(1, policy.max_attempts + 1):
>>         log(f"RECOVERY ATTEMPT {attempt}/{policy.max_attempts}")
>>
>>         try:
>>             client.connect()
>>             verify_account()
>>
>>             tick = read_tick()
>>             age = validate_tick(tick)
>>
>>             return tick, age, attempt
>>
>>         except (MT5UnavailableError, MT5OperationError) as exc:
>>             log(f"EXPECTED RECOVERY FAILURE: {exc!r}")
>>
>>             if client.connected:
>>                 try:
>>                     client.close()
>>                 except Exception as close_exc:
>>                     close_errors += 1
>>                     raise RuntimeError(
>>                         f"Cleanup after failed attempt failed: {close_exc!r}"
>>                     ) from close_exc
>>
>>             if attempt < policy.max_attempts:
>>                 delay = policy.delay_for(attempt)
>>                 log(f"WAITING {delay} SECONDS")
>>                 time.sleep(delay)
>>
>>         except Exception:
>>             unexpected_errors += 1
>>             raise
>>
>>     raise TimeoutError("All recovery attempts failed")
>>
>>
>> def main():
>>     global baseline_login, baseline_server, test_error
>>
>>     log("AUTOMATED 20-CYCLE RECOVERY TEST STARTED")
>>
>>     if not TERMINAL.is_file():
>>         raise FileNotFoundError(f"Terminal not found: {TERMINAL}")
>>
>>     initial_pids = exact_pids()
>>
>>     if len(initial_pids) != 1:
>>         raise RuntimeError(
>>             f"Expected exactly one matching MT5 process; found: {initial_pids}"
>>         )
>>
>>     log(f"INITIAL TERMINAL PID: {initial_pids[0]}")
>>
>>     client.connect()
>>
>>     account = client.call("account_info")
>>     baseline_login = account.login
>>     baseline_server = account.server
>>
>>     initial_tick = read_tick()
>>     initial_age = validate_tick(initial_tick)
>>
>>     log("INITIAL CONNECTION: PASS")
>>     log(f"INITIAL TICK: {initial_tick}")
>>     log(f"INITIAL TICK AGE: {initial_age}s")
>>     log("ACCOUNT IDENTITY CAPTURED (values not printed)")
>>
>>     for cycle in range(1, CYCLES + 1):
>>         cycle_start = time.monotonic()
>>
>>         log(f"========== CYCLE {cycle}/{CYCLES} ==========")
>>
>>         verify_account()
>>
>>         before_tick = read_tick()
>>         before_age = validate_tick(before_tick)
>>
>>         pids = exact_pids()
>>
>>         if len(pids) != 1:
>>             raise RuntimeError(
>>                 f"Expected one terminal process before shutdown: {pids}"
>>             )
>>
>>         old_pid = pids[0]
>>
>>         log(f"CLOSING TERMINAL PID: {old_pid}")
>>         close_terminal(old_pid)
>>
>>         wait_for_process_count(expected=0, timeout=15)
>>         log("TERMINAL PROCESS EXIT: PASS")
>>
>>         # The real IPC check must mark the client disconnected.
>>         try:
>>             read_tick()
>>             raise RuntimeError(
>>                 "MT5 still responded after terminal process exit"
>>             )
>>
>>         except MT5UnavailableError as exc:
>>             log(f"IPC DISCONNECTION DETECTED: PASS | {exc!r}")
>>
>>         except MT5OperationError as exc:
>>             raise RuntimeError(
>>                 f"Disconnection was inconclusive: {exc!r}"
>>             ) from exc
>>
>>         if client.connected:
>>             raise RuntimeError(
>>                 "Client did not change to disconnected state"
>>             )
>>
>>         log("CLIENT DISCONNECTED STATE: PASS")
>>
>>         new_pid = launch_terminal()
>>         log(f"TERMINAL RESTARTED: PID {new_pid}")
>>
>>         tick, tick_age, attempts = recover_connection()
>>
>>         elapsed = round(time.monotonic() - cycle_start, 2)
>>
>>         result = {
>>             "cycle": cycle,
>>             "result": "PASS",
>>             "old_pid": old_pid,
>>             "new_pid": new_pid,
>>             "recovery_attempts": attempts,
>>             "elapsed_seconds": elapsed,
>>             "tick_age_seconds": tick_age,
>>             "account_identity_match": True,
>>             "tick_valid": True,
>>         }
>>
>>         results.append(result)
>>
>>         log(
>>             f"CYCLE {cycle}: PASS | "
>>             f"attempts={attempts} | "
>>             f"elapsed={elapsed}s | "
>>             f"tick_age={tick_age}s"
>>         )
>>
>>     log("ALL 20 CYCLES COMPLETED")
>>
>>
>> try:
>>     main()
>>
>> except Exception as exc:
>>     test_error = repr(exc)
>>     log(f"TEST STOPPED: {test_error}")
>>
>> finally:
>>     try:
>>         client.close()
>>         log("MT5 CLIENT CLOSED")
>>     except Exception as exc:
>>         close_errors += 1
>>         log(f"CLIENT CLOSE ERROR: {exc!r}")
>>
>>     passed = sum(r["result"] == "PASS" for r in results)
>>
>>     report = {
>>         "test": "MT5 automated disconnect and recovery",
>>         "timestamp_utc": datetime.now(timezone.utc).isoformat(),
>>         "terminal": str(TERMINAL),
>>         "symbol": SYMBOL,
>>         "planned_cycles": CYCLES,
>>         "completed_cycles": len(results),
>>         "passed_cycles": passed,
>>         "failed_or_incomplete_cycles": CYCLES - passed,
>>         "unexpected_errors": unexpected_errors,
>>         "close_errors": close_errors,
>>         "test_error": test_error,
>>         "results": results,
>>     }
>>
>>     overall = (
>>         len(results) == CYCLES
>>         and passed == CYCLES
>>         and unexpected_errors == 0
>>         and close_errors == 0
>>         and test_error is None
>>     )
>>
>>     report["overall"] = "PASS" if overall else "FAIL"
>>
>>     report_path = Path.cwd() / (
>>         "mt5_recovery_20_cycles_"
>>         + datetime.now(timezone.utc).strftime("%Y%m%d_%H%M%S")
>>         + ".json"
>>     )
>>
>>     report_path.write_text(
>>         json.dumps(report, indent=2, ensure_ascii=False),
>>         encoding="utf-8",
>>     )
>>
>>     print("\n========== FINAL REPORT ==========", flush=True)
>>     print(f"COMPLETED: {len(results)}/{CYCLES}", flush=True)
>>     print(f"PASSED: {passed}", flush=True)
>>     print(f"UNEXPECTED ERRORS: {unexpected_errors}", flush=True)
>>     print(f"CLOSE ERRORS: {close_errors}", flush=True)
>>     print(f"OVERALL: {report['overall']}", flush=True)
>>     print(f"REPORT FILE: {report_path}", flush=True)
>> '@
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> $testFile = Join-Path $env:TEMP "mt5_automated_20_cycle_test.py"

(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> Set-Content -Path $testFile -Value $script -Encoding utf8
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> python $testFile
[2026-12-04T17:24:21.693027+00:00] AUTOMATED 20-CYCLE RECOVERY TEST STARTED
[2026-12-04T17:24:22.338368+00:00] INITIAL TERMINAL PID: 3380
[2026-12-04T17:24:22.440498+00:00] TEST STOPPED: MT5OperationError("Unsupported or non-read-only MT5 operation: 'account_info'")
[2026-12-04T17:24:22.440572+00:00] MT5 CLIENT CLOSED

========== FINAL REPORT ==========
COMPLETED: 0/20
PASSED: 0
UNEXPECTED ERRORS: 0
CLOSE ERRORS: 0
OVERALL: FAIL
REPORT FILE: C:\Users\DENIZ\Downloads\MetaTrader5-Phase1\mt5_recovery_20_cycles_20261204_172422.json
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> Get-Content ".\mt5_recovery_20_cycles_20261204_172422.json" -Raw

{
  "test": "MT5 automated disconnect and recovery",
  "timestamp_utc": "2026-12-04T17:24:22.440623+00:00",
  "terminal": "C:\\Program Files\\MetaTrader 5\\terminal64.exe",
  "symbol": "EURUSD.",
  "planned_cycles": 20,
  "completed_cycles": 0,
  "passed_cycles": 0,
  "failed_or_incomplete_cycles": 20,
  "unexpected_errors": 0,
  "close_errors": 0,
  "test_error": "MT5OperationError(\"Unsupported or non-read-only MT5 operation: 'account_info'\")",
  "results": [],
  "overall": "FAIL"
}
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> Get-Process terminal64 -ErrorAction SilentlyContinue |
>> Select-Object Id, ProcessName, Path

  Id ProcessName Path
  -- ----------- ----
3380 terminal64  C:\Program Files\MetaTrader 5\terminal64.exe


(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> python .\scripts\test_mt5_recovery.py
[2026-12-04T17:32:05.884369+00:00] INITIAL TERMINAL PID: 3380
[2026-12-04T17:32:06.067838+00:00] INITIAL CONNECTION OK | EURUSD. | 2026-12-04 17:31:47.295000+00:00
[2026-12-04T17:32:06.387132+00:00] CYCLE 1/20: CLOSING PID 3380
[2026-12-04T17:32:09.094056+00:00] CYCLE 1: DISCONNECTION CONFIRMED
[2026-12-04T17:32:09.422564+00:00] CYCLE 1: TERMINAL STARTED | PID 3112
[2026-12-04T17:32:11.886061+00:00] CYCLE 1: PASS | RECOVERY 5.818s | TICK 2026-12-04 17:32:00.227000+00:00
[2026-12-04T17:32:12.284251+00:00] CYCLE 2/20: CLOSING PID 3112
[2026-12-04T17:32:14.558307+00:00] CYCLE 2: DISCONNECTION CONFIRMED
[2026-12-04T17:32:14.872940+00:00] CYCLE 2: TERMINAL STARTED | PID 320
[2026-12-04T17:32:17.422734+00:00] CYCLE 2: PASS | RECOVERY 5.536s | TICK 2026-12-04 17:32:01.428000+00:00
[2026-12-04T17:32:17.765099+00:00] CYCLE 3/20: CLOSING PID 320
[2026-12-04T17:32:20.105980+00:00] CYCLE 3: DISCONNECTION CONFIRMED
[2026-12-04T17:32:20.434052+00:00] CYCLE 3: TERMINAL STARTED | PID 13748
[2026-12-04T17:32:22.826198+00:00] CYCLE 3: PASS | RECOVERY 5.403s | TICK 2026-12-04 17:32:04.429000+00:00
[2026-12-04T17:32:23.213901+00:00] CYCLE 4/20: CLOSING PID 13748
[2026-12-04T17:32:25.559744+00:00] CYCLE 4: DISCONNECTION CONFIRMED
[2026-12-04T17:32:25.882856+00:00] CYCLE 4: TERMINAL STARTED | PID 3048
[2026-12-04T17:32:28.354486+00:00] CYCLE 4: PASS | RECOVERY 5.527s | TICK 2026-12-04 17:32:11.042000+00:00
[2026-12-04T17:32:28.785271+00:00] CYCLE 5/20: CLOSING PID 3048
[2026-12-04T17:32:31.073890+00:00] CYCLE 5: DISCONNECTION CONFIRMED
[2026-12-04T17:32:31.413926+00:00] CYCLE 5: TERMINAL STARTED | PID 6444
[2026-12-04T17:32:33.841745+00:00] CYCLE 5: PASS | RECOVERY 5.486s | TICK 2026-12-04 17:32:17.972000+00:00
[2026-12-04T17:32:34.176117+00:00] CYCLE 6/20: CLOSING PID 6444
[2026-12-04T17:32:36.512918+00:00] CYCLE 6: DISCONNECTION CONFIRMED
[2026-12-04T17:32:36.840914+00:00] CYCLE 6: TERMINAL STARTED | PID 9720
[2026-12-04T17:32:39.326392+00:00] CYCLE 6: PASS | RECOVERY 5.484s | TICK 2026-12-04 17:32:24.287000+00:00
[2026-12-04T17:32:39.659764+00:00] CYCLE 7/20: CLOSING PID 9720
[2026-12-04T17:32:41.973968+00:00] CYCLE 7: DISCONNECTION CONFIRMED
[2026-12-04T17:32:42.293113+00:00] CYCLE 7: TERMINAL STARTED | PID 14208
[2026-12-04T17:32:46.753141+00:00] CYCLE 7: PASS | RECOVERY 7.426s | TICK 2026-12-04 17:32:32.692000+00:00
[2026-12-04T17:32:47.101134+00:00] CYCLE 8/20: CLOSING PID 14208
[2026-12-04T17:32:49.434155+00:00] CYCLE 8: DISCONNECTION CONFIRMED
[2026-12-04T17:32:49.752912+00:00] CYCLE 8: TERMINAL STARTED | PID 11408
[2026-12-04T17:32:54.276206+00:00] CYCLE 8: PASS | RECOVERY 7.521s | TICK 2026-12-04 17:32:40.215000+00:00
[2026-12-04T17:32:54.625701+00:00] CYCLE 9/20: CLOSING PID 11408
[2026-12-04T17:32:56.924680+00:00] CYCLE 9: DISCONNECTION CONFIRMED
[2026-12-04T17:32:57.250159+00:00] CYCLE 9: TERMINAL STARTED | PID 1612
[2026-12-04T17:33:01.690786+00:00] CYCLE 9: PASS | RECOVERY 7.412s | TICK 2026-12-04 17:32:48.629000+00:00
[2026-12-04T17:33:02.034252+00:00] CYCLE 10/20: CLOSING PID 1612
[2026-12-04T17:33:04.443127+00:00] CYCLE 10: DISCONNECTION CONFIRMED
[2026-12-04T17:33:04.762096+00:00] CYCLE 10: TERMINAL STARTED | PID 6544
[2026-12-04T17:33:07.210309+00:00] CYCLE 10: PASS | RECOVERY 5.517s | TICK 2026-12-04 17:32:51.646000+00:00
[2026-12-04T17:33:07.548398+00:00] CYCLE 11/20: CLOSING PID 6544
[2026-12-04T17:33:09.892118+00:00] CYCLE 11: DISCONNECTION CONFIRMED
[2026-12-04T17:33:10.214505+00:00] CYCLE 11: TERMINAL STARTED | PID 6140
[2026-12-04T17:33:12.632166+00:00] CYCLE 11: PASS | RECOVERY 5.42s | TICK 2026-12-04 17:32:56.744000+00:00
[2026-12-04T17:33:12.974403+00:00] CYCLE 12/20: CLOSING PID 6140
[2026-12-04T17:33:15.370285+00:00] CYCLE 12: DISCONNECTION CONFIRMED
[2026-12-04T17:33:15.685243+00:00] CYCLE 12: TERMINAL STARTED | PID 13748
[2026-12-04T17:33:18.129090+00:00] CYCLE 12: PASS | RECOVERY 5.496s | TICK 2026-12-04 17:33:00.068000+00:00
[2026-12-04T17:33:18.543021+00:00] CYCLE 13/20: CLOSING PID 13748
[2026-12-04T17:33:20.844582+00:00] CYCLE 13: DISCONNECTION CONFIRMED
[2026-12-04T17:33:21.166489+00:00] CYCLE 13: TERMINAL STARTED | PID 9720
[2026-12-04T17:33:23.598697+00:00] CYCLE 13: PASS | RECOVERY 5.469s | TICK 2026-12-04 17:33:08.476000+00:00
[2026-12-04T17:33:23.959051+00:00] CYCLE 14/20: CLOSING PID 9720
[2026-12-04T17:33:26.360709+00:00] CYCLE 14: DISCONNECTION CONFIRMED
[2026-12-04T17:33:26.680750+00:00] CYCLE 14: TERMINAL STARTED | PID 11968
[2026-12-04T17:33:29.115331+00:00] CYCLE 14: PASS | RECOVERY 5.516s | TICK 2026-12-04 17:33:14.193000+00:00
[2026-12-04T17:33:29.442901+00:00] CYCLE 15/20: CLOSING PID 11968
[2026-12-04T17:33:31.845314+00:00] CYCLE 15: DISCONNECTION CONFIRMED
[2026-12-04T17:33:32.169775+00:00] CYCLE 15: TERMINAL STARTED | PID 2348
[2026-12-04T17:33:34.625955+00:00] CYCLE 15: PASS | RECOVERY 5.51s | TICK 2026-12-04 17:33:19.615000+00:00
[2026-12-04T17:33:34.985851+00:00] CYCLE 16/20: CLOSING PID 2348
[2026-12-04T17:33:37.399435+00:00] CYCLE 16: DISCONNECTION CONFIRMED
[2026-12-04T17:33:37.730002+00:00] CYCLE 16: TERMINAL STARTED | PID 1524
[2026-12-04T17:33:40.289953+00:00] CYCLE 16: PASS | RECOVERY 5.663s | TICK 2026-12-04 17:33:24.422000+00:00
[2026-12-04T17:33:40.700150+00:00] CYCLE 17/20: CLOSING PID 1524
[2026-12-04T17:33:42.936666+00:00] CYCLE 17: DISCONNECTION CONFIRMED
[2026-12-04T17:33:43.257078+00:00] CYCLE 17: TERMINAL STARTED | PID 9316
[2026-12-04T17:33:45.813918+00:00] CYCLE 17: PASS | RECOVERY 5.521s | TICK 2026-12-04 17:33:33.140000+00:00
[2026-12-04T17:33:46.161443+00:00] CYCLE 18/20: CLOSING PID 9316
[2026-12-04T17:33:48.458305+00:00] CYCLE 18: DISCONNECTION CONFIRMED
[2026-12-04T17:33:48.775684+00:00] CYCLE 18: TERMINAL STARTED | PID 3864
[2026-12-04T17:33:51.229490+00:00] CYCLE 18: PASS | RECOVERY 5.413s | TICK 2026-12-04 17:33:35.839000+00:00
[2026-12-04T17:33:51.557607+00:00] CYCLE 19/20: CLOSING PID 3864
[2026-12-04T17:33:53.908212+00:00] CYCLE 19: DISCONNECTION CONFIRMED
[2026-12-04T17:33:54.235351+00:00] CYCLE 19: TERMINAL STARTED | PID 684
[2026-12-04T17:33:56.581529+00:00] CYCLE 19: PASS | RECOVERY 5.351s | TICK 2026-12-04 17:33:42.462000+00:00
[2026-12-04T17:33:56.937498+00:00] CYCLE 20/20: CLOSING PID 684
[2026-12-04T17:33:59.326137+00:00] CYCLE 20: DISCONNECTION CONFIRMED
[2026-12-04T17:33:59.647167+00:00] CYCLE 20: TERMINAL STARTED | PID 13128
[2026-12-04T17:34:02.100993+00:00] CYCLE 20: PASS | RECOVERY 5.518s | TICK 2026-12-04 17:33:47.879000+00:00
[2026-12-04T17:34:02.102099+00:00] MT5 CLIENT CLOSED

========== FINAL REPORT ==========
COMPLETED: 20/20
PASSED: 20
UNEXPECTED ERRORS: 0
CLOSE ERRORS: 0
OVERALL: PASS
REPORT FILE: C:\Users\DENIZ\Downloads\MetaTrader5-Phase1\mt5_recovery_20_cycles_20261204_173205.json
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> Get-Content ".\mt5_recovery_20_cycles_20261204_173205.json" -Raw

{
  "test": "MT5 automated disconnect and recovery",
  "timestamp_utc": "2026-12-04T17:32:05.428332+00:00",
  "terminal": "C:\\Program Files\\MetaTrader 5\\terminal64.exe",
  "symbol": "EURUSD.",
  "planned_cycles": 20,
  "completed_cycles": 20,
  "passed_cycles": 20,
  "failed_or_incomplete_cycles": 0,
  "unexpected_errors": 0,
  "close_errors": 0,
  "test_error": null,
  "results": [
    {
      "cycle": 1,
      "status": "PASS",
      "old_pid": 3380,
      "new_pid": 3112,
      "recovery_seconds": 5.818,
      "tick_timestamp_before": "2026-12-04 17:31:47.295000+00:00",
      "tick_timestamp_after": "2026-12-04 17:32:00.227000+00:00",
      "error": null
    },
    {
      "cycle": 2,
      "status": "PASS",
      "old_pid": 3112,
      "new_pid": 320,
      "recovery_seconds": 5.536,
      "tick_timestamp_before": "2026-12-04 17:32:00.227000+00:00",
      "tick_timestamp_after": "2026-12-04 17:32:01.428000+00:00",
      "error": null
    },
    {
      "cycle": 3,
      "status": "PASS",
      "old_pid": 320,
      "new_pid": 13748,
      "recovery_seconds": 5.403,
      "tick_timestamp_before": "2026-12-04 17:32:01.428000+00:00",
      "tick_timestamp_after": "2026-12-04 17:32:04.429000+00:00",
      "error": null
    },
    {
      "cycle": 4,
      "status": "PASS",
      "old_pid": 13748,
      "new_pid": 3048,
      "recovery_seconds": 5.527,
      "tick_timestamp_before": "2026-12-04 17:32:04.429000+00:00",
      "tick_timestamp_after": "2026-12-04 17:32:11.042000+00:00",
      "error": null
    },
    {
      "cycle": 5,
      "status": "PASS",
      "old_pid": 3048,
      "new_pid": 6444,
      "recovery_seconds": 5.486,
      "tick_timestamp_before": "2026-12-04 17:32:11.042000+00:00",
      "tick_timestamp_after": "2026-12-04 17:32:17.972000+00:00",
      "error": null
    },
    {
      "cycle": 6,
      "status": "PASS",
      "old_pid": 6444,
      "new_pid": 9720,
      "recovery_seconds": 5.484,
      "tick_timestamp_before": "2026-12-04 17:32:17.972000+00:00",
      "tick_timestamp_after": "2026-12-04 17:32:24.287000+00:00",
      "error": null
    },
    {
      "cycle": 7,
      "status": "PASS",
      "old_pid": 9720,
      "new_pid": 14208,
      "recovery_seconds": 7.426,
      "tick_timestamp_before": "2026-12-04 17:32:24.287000+00:00",
      "tick_timestamp_after": "2026-12-04 17:32:32.692000+00:00",
      "error": null
    },
    {
      "cycle": 8,
      "status": "PASS",
      "old_pid": 14208,
      "new_pid": 11408,
      "recovery_seconds": 7.521,
      "tick_timestamp_before": "2026-12-04 17:32:32.692000+00:00",
      "tick_timestamp_after": "2026-12-04 17:32:40.215000+00:00",
      "error": null
    },
    {
      "cycle": 9,
      "status": "PASS",
      "old_pid": 11408,
      "new_pid": 1612,
      "recovery_seconds": 7.412,
      "tick_timestamp_before": "2026-12-04 17:32:40.215000+00:00",
      "tick_timestamp_after": "2026-12-04 17:32:48.629000+00:00",
      "error": null
    },
    {
      "cycle": 10,
      "status": "PASS",
      "old_pid": 1612,
      "new_pid": 6544,
      "recovery_seconds": 5.517,
      "tick_timestamp_before": "2026-12-04 17:32:48.629000+00:00",
      "tick_timestamp_after": "2026-12-04 17:32:51.646000+00:00",
      "error": null
    },
    {
      "cycle": 11,
      "status": "PASS",
      "old_pid": 6544,
      "new_pid": 6140,
      "recovery_seconds": 5.42,
      "tick_timestamp_before": "2026-12-04 17:32:51.646000+00:00",
      "tick_timestamp_after": "2026-12-04 17:32:56.744000+00:00",
      "error": null
    },
    {
      "cycle": 12,
      "status": "PASS",
      "old_pid": 6140,
      "new_pid": 13748,
      "recovery_seconds": 5.496,
      "tick_timestamp_before": "2026-12-04 17:32:56.744000+00:00",
      "tick_timestamp_after": "2026-12-04 17:33:00.068000+00:00",
      "error": null
    },
    {
      "cycle": 13,
      "status": "PASS",
      "old_pid": 13748,
      "new_pid": 9720,
      "recovery_seconds": 5.469,
      "tick_timestamp_before": "2026-12-04 17:33:00.068000+00:00",
      "tick_timestamp_after": "2026-12-04 17:33:08.476000+00:00",
      "error": null
    },
    {
      "cycle": 14,
      "status": "PASS",
      "old_pid": 9720,
      "new_pid": 11968,
      "recovery_seconds": 5.516,
      "tick_timestamp_before": "2026-12-04 17:33:08.476000+00:00",
      "tick_timestamp_after": "2026-12-04 17:33:14.193000+00:00",
      "error": null
    },
    {
      "cycle": 15,
      "status": "PASS",
      "old_pid": 11968,
      "new_pid": 2348,
      "recovery_seconds": 5.51,
      "tick_timestamp_before": "2026-12-04 17:33:14.193000+00:00",
      "tick_timestamp_after": "2026-12-04 17:33:19.615000+00:00",
      "error": null
    },
    {
      "cycle": 16,
      "status": "PASS",
      "old_pid": 2348,
      "new_pid": 1524,
      "recovery_seconds": 5.663,
      "tick_timestamp_before": "2026-12-04 17:33:19.615000+00:00",
      "tick_timestamp_after": "2026-12-04 17:33:24.422000+00:00",
      "error": null
    },
    {
      "cycle": 17,
      "status": "PASS",
      "old_pid": 1524,
      "new_pid": 9316,
      "recovery_seconds": 5.521,
      "tick_timestamp_before": "2026-12-04 17:33:24.422000+00:00",
      "tick_timestamp_after": "2026-12-04 17:33:33.140000+00:00",
      "error": null
    },
    {
      "cycle": 18,
      "status": "PASS",
      "old_pid": 9316,
      "new_pid": 3864,
      "recovery_seconds": 5.413,
      "tick_timestamp_before": "2026-12-04 17:33:33.140000+00:00",
      "tick_timestamp_after": "2026-12-04 17:33:35.839000+00:00",
      "error": null
    },
    {
      "cycle": 19,
      "status": "PASS",
      "old_pid": 3864,
      "new_pid": 684,
      "recovery_seconds": 5.351,
      "tick_timestamp_before": "2026-12-04 17:33:35.839000+00:00",
      "tick_timestamp_after": "2026-12-04 17:33:42.462000+00:00",
      "error": null
    },
    {
      "cycle": 20,
      "status": "PASS",
      "old_pid": 684,
      "new_pid": 13128,
      "recovery_seconds": 5.518,
      "tick_timestamp_before": "2026-12-04 17:33:42.462000+00:00",
      "tick_timestamp_after": "2026-12-04 17:33:47.879000+00:00",
      "error": null
    }
  ],
  "overall": "PASS",
  "finished_utc": "2026-12-04T17:34:02.102481+00:00"
}
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> notepad .\scripts\test_mt5_network_recovery.py
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> python .\scripts\test_mt5_network_recovery.py
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> cd C:\Users\DENIZ\Downloads\MetaTrader5-Phase1
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> .\.venv\Scripts\Activate.ps1
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> python .\scripts\test_mt5_network_recovery.py
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> python .\scripts\test_mt5_network_recovery.py
[2026-12-04T17:39:27.797700+00:00] INITIAL BROKER CONNECTION OK | TICK=2026-12-04 17:39:16.860000+00:00
[2026-12-04T17:39:27.797767+00:00] CYCLE 1/3: BLOCKING MT5 OUTBOUND NETWORK
[2026-12-04T17:39:29.758146+00:00] CYCLE 1: BROKER DISCONNECTION CONFIRMED
[2026-12-04T17:39:59.758904+00:00] CYCLE 1: RESTORING MT5 NETWORK
[2026-12-04T17:40:07.457616+00:00] CYCLE 1: PASS | RECOVERY=37.701s
[2026-12-04T17:40:07.460329+00:00] CYCLE 2/3: BLOCKING MT5 OUTBOUND NETWORK
[2026-12-04T17:40:08.295023+00:00] CYCLE 2: BROKER DISCONNECTION CONFIRMED
[2026-12-04T17:40:38.295332+00:00] CYCLE 2: RESTORING MT5 NETWORK
[2026-12-04T17:40:43.536304+00:00] CYCLE 2: PASS | RECOVERY=35.243s
[2026-12-04T17:40:43.538848+00:00] CYCLE 3/3: BLOCKING MT5 OUTBOUND NETWORK
[2026-12-04T17:40:44.401244+00:00] CYCLE 3: BROKER DISCONNECTION CONFIRMED
[2026-12-04T17:41:14.401892+00:00] CYCLE 3: RESTORING MT5 NETWORK
[2026-12-04T17:41:19.670698+00:00] CYCLE 3: PASS | RECOVERY=35.271s
[2026-12-04T17:41:19.672915+00:00] MT5 CLIENT CLOSED

========== NETWORK RECOVERY REPORT ==========
COMPLETED: 3/3
PASSED: 3
FAILED: 0
FIREWALL CLEANUP: True
OVERALL: PASS
REPORT: C:\Users\DENIZ\Downloads\MetaTrader5-Phase1\mt5_network_recovery_20261204_173927.json
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> notepad .\scripts\test_mt5_network_recovery_100.py
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> cd C:\Users\DENIZ\Downloads\MetaTrader5-Phase1
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> .\.venv\Scripts\Activate.ps1
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1> python .\scripts\test_mt5_network_recovery_100.py
[2026-12-04T17:45:37.617931+00:00] CONNECTING TO MT5
[2026-12-04T17:45:38.496220+00:00] INITIAL CONNECTION: PASS | PID=13128
[2026-12-04T17:45:38.496312+00:00] INITIAL TICK: 2026-12-04 17:45:26.681000+00:00
[2026-12-04T17:45:38.799178+00:00] CYCLE 1/100: START
[2026-12-04T17:45:41.755080+00:00] CYCLE 1: DISCONNECT CONFIRMED IN 2.007s
[2026-12-04T17:46:02.599171+00:00] CYCLE 1: PASS | RECOVERY=5.296s
[2026-12-04T17:46:02.904709+00:00] CYCLE 2/100: START
[2026-12-04T17:46:03.736951+00:00] CYCLE 2: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:46:24.498896+00:00] CYCLE 2: PASS | RECOVERY=5.226s
[2026-12-04T17:46:24.812954+00:00] CYCLE 3/100: START
[2026-12-04T17:46:25.654295+00:00] CYCLE 3: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:46:46.444809+00:00] CYCLE 3: PASS | RECOVERY=5.238s
[2026-12-04T17:46:46.757384+00:00] CYCLE 4/100: START
[2026-12-04T17:46:47.609106+00:00] CYCLE 4: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:47:08.379066+00:00] CYCLE 4: PASS | RECOVERY=5.237s
[2026-12-04T17:47:08.682074+00:00] CYCLE 5/100: START
[2026-12-04T17:47:09.520869+00:00] CYCLE 5: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:47:30.327797+00:00] CYCLE 5: PASS | RECOVERY=5.257s
[2026-12-04T17:47:30.644539+00:00] CYCLE 6/100: START
[2026-12-04T17:47:31.501047+00:00] CYCLE 6: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:47:52.297853+00:00] CYCLE 6: PASS | RECOVERY=5.253s
[2026-12-04T17:47:52.602621+00:00] CYCLE 7/100: START
[2026-12-04T17:47:53.444031+00:00] CYCLE 7: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:48:14.326708+00:00] CYCLE 7: PASS | RECOVERY=5.312s
[2026-12-04T17:48:14.658693+00:00] CYCLE 8/100: START
[2026-12-04T17:48:17.575560+00:00] CYCLE 8: DISCONNECT CONFIRMED IN 2.004s
[2026-12-04T17:48:38.368206+00:00] CYCLE 8: PASS | RECOVERY=5.24s
[2026-12-04T17:48:38.670526+00:00] CYCLE 9/100: START
[2026-12-04T17:48:39.515892+00:00] CYCLE 9: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:49:00.288356+00:00] CYCLE 9: PASS | RECOVERY=5.238s
[2026-12-04T17:49:00.608037+00:00] CYCLE 10/100: START
[2026-12-04T17:49:01.459460+00:00] CYCLE 10: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:49:22.221315+00:00] CYCLE 10: PASS | RECOVERY=5.222s
[2026-12-04T17:49:22.524959+00:00] CYCLE 11/100: START
[2026-12-04T17:49:23.359820+00:00] CYCLE 11: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:49:44.139026+00:00] CYCLE 11: PASS | RECOVERY=5.232s
[2026-12-04T17:49:44.452440+00:00] CYCLE 12/100: START
[2026-12-04T17:49:47.296317+00:00] CYCLE 12: DISCONNECT CONFIRMED IN 2.007s
[2026-12-04T17:50:06.061458+00:00] CYCLE 12: PASS | RECOVERY=3.222s
[2026-12-04T17:50:06.378880+00:00] CYCLE 13/100: START
[2026-12-04T17:50:09.237324+00:00] CYCLE 13: DISCONNECT CONFIRMED IN 2.006s
[2026-12-04T17:50:30.014390+00:00] CYCLE 13: PASS | RECOVERY=5.24s
[2026-12-04T17:50:30.317307+00:00] CYCLE 14/100: START
[2026-12-04T17:50:33.169702+00:00] CYCLE 14: DISCONNECT CONFIRMED IN 2.007s
[2026-12-04T17:50:53.942375+00:00] CYCLE 14: PASS | RECOVERY=5.231s
[2026-12-04T17:50:54.250374+00:00] CYCLE 15/100: START
[2026-12-04T17:50:55.091453+00:00] CYCLE 15: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:51:15.880393+00:00] CYCLE 15: PASS | RECOVERY=5.23s
[2026-12-04T17:51:16.182721+00:00] CYCLE 16/100: START
[2026-12-04T17:51:17.031970+00:00] CYCLE 16: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:51:37.798614+00:00] CYCLE 16: PASS | RECOVERY=5.239s
[2026-12-04T17:51:38.100649+00:00] CYCLE 17/100: START
[2026-12-04T17:51:38.950403+00:00] CYCLE 17: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:51:59.749397+00:00] CYCLE 17: PASS | RECOVERY=5.24s
[2026-12-04T17:52:00.050691+00:00] CYCLE 18/100: START
[2026-12-04T17:52:00.893794+00:00] CYCLE 18: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:52:21.742512+00:00] CYCLE 18: PASS | RECOVERY=5.304s
[2026-12-04T17:52:22.046967+00:00] CYCLE 19/100: START
[2026-12-04T17:52:22.903043+00:00] CYCLE 19: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:52:43.676287+00:00] CYCLE 19: PASS | RECOVERY=5.238s
[2026-12-04T17:52:43.973939+00:00] CYCLE 20/100: START
[2026-12-04T17:52:44.823076+00:00] CYCLE 20: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:53:07.600736+00:00] CYCLE 20: PASS | RECOVERY=7.238s
[2026-12-04T17:53:07.909651+00:00] CYCLE 21/100: START
[2026-12-04T17:53:08.754978+00:00] CYCLE 21: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:53:29.559286+00:00] CYCLE 21: PASS | RECOVERY=5.261s
[2026-12-04T17:53:29.867976+00:00] CYCLE 22/100: START
[2026-12-04T17:53:30.713853+00:00] CYCLE 22: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:53:51.479124+00:00] CYCLE 22: PASS | RECOVERY=5.232s
[2026-12-04T17:53:51.778621+00:00] CYCLE 23/100: START
[2026-12-04T17:53:52.630514+00:00] CYCLE 23: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:54:15.398470+00:00] CYCLE 23: PASS | RECOVERY=7.228s
[2026-12-04T17:54:15.703312+00:00] CYCLE 24/100: START
[2026-12-04T17:54:16.540808+00:00] CYCLE 24: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:54:37.293111+00:00] CYCLE 24: PASS | RECOVERY=5.214s
[2026-12-04T17:54:37.591242+00:00] CYCLE 25/100: START
[2026-12-04T17:54:40.447194+00:00] CYCLE 25: DISCONNECT CONFIRMED IN 2.007s
[2026-12-04T17:54:59.197135+00:00] CYCLE 25: PASS | RECOVERY=3.213s
[2026-12-04T17:54:59.512084+00:00] CYCLE 26/100: START
[2026-12-04T17:55:00.364579+00:00] CYCLE 26: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:55:23.152658+00:00] CYCLE 26: PASS | RECOVERY=7.238s
[2026-12-04T17:55:23.452703+00:00] CYCLE 27/100: START
[2026-12-04T17:55:24.298116+00:00] CYCLE 27: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:55:45.072173+00:00] CYCLE 27: PASS | RECOVERY=5.241s
[2026-12-04T17:55:45.387353+00:00] CYCLE 28/100: START
[2026-12-04T17:55:46.228844+00:00] CYCLE 28: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:56:06.995252+00:00] CYCLE 28: PASS | RECOVERY=5.228s
[2026-12-04T17:56:07.314609+00:00] CYCLE 29/100: START
[2026-12-04T17:56:08.155793+00:00] CYCLE 29: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:56:28.935002+00:00] CYCLE 29: PASS | RECOVERY=5.23s
[2026-12-04T17:56:29.247795+00:00] CYCLE 30/100: START
[2026-12-04T17:56:30.085413+00:00] CYCLE 30: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:56:50.876618+00:00] CYCLE 30: PASS | RECOVERY=5.245s
[2026-12-04T17:56:51.182215+00:00] CYCLE 31/100: START
[2026-12-04T17:56:52.018876+00:00] CYCLE 31: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:57:12.788409+00:00] CYCLE 31: PASS | RECOVERY=5.218s
[2026-12-04T17:57:13.095748+00:00] CYCLE 32/100: START
[2026-12-04T17:57:13.938178+00:00] CYCLE 32: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:57:34.709826+00:00] CYCLE 32: PASS | RECOVERY=5.229s
[2026-12-04T17:57:35.010507+00:00] CYCLE 33/100: START
[2026-12-04T17:57:35.843089+00:00] CYCLE 33: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:57:56.595543+00:00] CYCLE 33: PASS | RECOVERY=5.215s
[2026-12-04T17:57:56.907615+00:00] CYCLE 34/100: START
[2026-12-04T17:57:57.747674+00:00] CYCLE 34: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:58:18.509413+00:00] CYCLE 34: PASS | RECOVERY=5.226s
[2026-12-04T17:58:18.819386+00:00] CYCLE 35/100: START
[2026-12-04T17:58:19.663331+00:00] CYCLE 35: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:58:38.424792+00:00] CYCLE 35: PASS | RECOVERY=3.212s
[2026-12-04T17:58:38.730683+00:00] CYCLE 36/100: START
[2026-12-04T17:58:39.572748+00:00] CYCLE 36: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:59:00.379262+00:00] CYCLE 36: PASS | RECOVERY=5.242s
[2026-12-04T17:59:00.688359+00:00] CYCLE 37/100: START
[2026-12-04T17:59:01.527273+00:00] CYCLE 37: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T17:59:22.306192+00:00] CYCLE 37: PASS | RECOVERY=5.234s
[2026-12-04T17:59:22.614450+00:00] CYCLE 38/100: START
[2026-12-04T17:59:25.469132+00:00] CYCLE 38: DISCONNECT CONFIRMED IN 2.007s
[2026-12-04T17:59:46.250042+00:00] CYCLE 38: PASS | RECOVERY=5.228s
[2026-12-04T17:59:46.552388+00:00] CYCLE 39/100: START
[2026-12-04T17:59:49.406502+00:00] CYCLE 39: DISCONNECT CONFIRMED IN 2.007s
[2026-12-04T18:00:08.214539+00:00] CYCLE 39: PASS | RECOVERY=3.247s
[2026-12-04T18:00:08.515902+00:00] CYCLE 40/100: START
[2026-12-04T18:00:11.354107+00:00] CYCLE 40: DISCONNECT CONFIRMED IN 2.003s
[2026-12-04T18:00:30.134847+00:00] CYCLE 40: PASS | RECOVERY=3.234s
[2026-12-04T18:00:30.441370+00:00] CYCLE 41/100: START
[2026-12-04T18:00:31.279843+00:00] CYCLE 41: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:00:52.055681+00:00] CYCLE 41: PASS | RECOVERY=5.226s
[2026-12-04T18:00:52.361425+00:00] CYCLE 42/100: START
[2026-12-04T18:00:53.202658+00:00] CYCLE 42: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:01:13.987315+00:00] CYCLE 42: PASS | RECOVERY=5.225s
[2026-12-04T18:01:14.290690+00:00] CYCLE 43/100: START
[2026-12-04T18:01:15.134648+00:00] CYCLE 43: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:01:35.978648+00:00] CYCLE 43: PASS | RECOVERY=5.289s
[2026-12-04T18:01:36.293261+00:00] CYCLE 44/100: START
[2026-12-04T18:01:37.155041+00:00] CYCLE 44: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:01:57.984333+00:00] CYCLE 44: PASS | RECOVERY=5.261s
[2026-12-04T18:01:58.297972+00:00] CYCLE 45/100: START
[2026-12-04T18:01:59.173569+00:00] CYCLE 45: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:02:20.015974+00:00] CYCLE 45: PASS | RECOVERY=5.289s
[2026-12-04T18:02:20.322662+00:00] CYCLE 46/100: START
[2026-12-04T18:02:21.169181+00:00] CYCLE 46: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:02:41.942510+00:00] CYCLE 46: PASS | RECOVERY=5.225s
[2026-12-04T18:02:42.249335+00:00] CYCLE 47/100: START
[2026-12-04T18:02:43.088778+00:00] CYCLE 47: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:03:03.877089+00:00] CYCLE 47: PASS | RECOVERY=5.23s
[2026-12-04T18:03:04.186516+00:00] CYCLE 48/100: START
[2026-12-04T18:03:05.020107+00:00] CYCLE 48: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:03:25.787742+00:00] CYCLE 48: PASS | RECOVERY=5.227s
[2026-12-04T18:03:26.089232+00:00] CYCLE 49/100: START
[2026-12-04T18:03:26.932552+00:00] CYCLE 49: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:03:47.694425+00:00] CYCLE 49: PASS | RECOVERY=5.22s
[2026-12-04T18:03:48.004070+00:00] CYCLE 50/100: START
[2026-12-04T18:03:48.839059+00:00] CYCLE 50: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:04:09.635431+00:00] CYCLE 50: PASS | RECOVERY=5.236s
[2026-12-04T18:04:09.940477+00:00] CYCLE 51/100: START
[2026-12-04T18:04:10.776599+00:00] CYCLE 51: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:04:31.546688+00:00] CYCLE 51: PASS | RECOVERY=5.22s
[2026-12-04T18:04:31.854473+00:00] CYCLE 52/100: START
[2026-12-04T18:04:32.695868+00:00] CYCLE 52: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:04:53.475203+00:00] CYCLE 52: PASS | RECOVERY=5.224s
[2026-12-04T18:04:53.774922+00:00] CYCLE 53/100: START
[2026-12-04T18:04:56.610615+00:00] CYCLE 53: DISCONNECT CONFIRMED IN 2.007s
[2026-12-04T18:05:17.388384+00:00] CYCLE 53: PASS | RECOVERY=5.237s
[2026-12-04T18:05:17.692337+00:00] CYCLE 54/100: START
[2026-12-04T18:05:18.526076+00:00] CYCLE 54: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:05:39.299677+00:00] CYCLE 54: PASS | RECOVERY=5.227s
[2026-12-04T18:05:39.604434+00:00] CYCLE 55/100: START
[2026-12-04T18:05:42.443461+00:00] CYCLE 55: DISCONNECT CONFIRMED IN 2.007s
[2026-12-04T18:06:03.217212+00:00] CYCLE 55: PASS | RECOVERY=5.231s
[2026-12-04T18:06:03.518140+00:00] CYCLE 56/100: START
[2026-12-04T18:06:04.354806+00:00] CYCLE 56: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:06:25.147911+00:00] CYCLE 56: PASS | RECOVERY=5.225s
[2026-12-04T18:06:25.457437+00:00] CYCLE 57/100: START
[2026-12-04T18:06:26.288412+00:00] CYCLE 57: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:06:47.071119+00:00] CYCLE 57: PASS | RECOVERY=5.238s
[2026-12-04T18:06:47.371881+00:00] CYCLE 58/100: START
[2026-12-04T18:06:48.211268+00:00] CYCLE 58: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:07:08.978741+00:00] CYCLE 58: PASS | RECOVERY=5.226s
[2026-12-04T18:07:09.278014+00:00] CYCLE 59/100: START
[2026-12-04T18:07:12.118352+00:00] CYCLE 59: DISCONNECT CONFIRMED IN 2.007s
[2026-12-04T18:07:32.885021+00:00] CYCLE 59: PASS | RECOVERY=5.223s
[2026-12-04T18:07:33.196642+00:00] CYCLE 60/100: START
[2026-12-04T18:07:34.031324+00:00] CYCLE 60: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:07:54.819847+00:00] CYCLE 60: PASS | RECOVERY=5.238s
[2026-12-04T18:07:55.125947+00:00] CYCLE 61/100: START
[2026-12-04T18:07:55.971861+00:00] CYCLE 61: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:08:18.750216+00:00] CYCLE 61: PASS | RECOVERY=7.214s
[2026-12-04T18:08:19.054989+00:00] CYCLE 62/100: START
[2026-12-04T18:08:19.895764+00:00] CYCLE 62: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:08:40.692994+00:00] CYCLE 62: PASS | RECOVERY=5.231s
[2026-12-04T18:08:41.011616+00:00] CYCLE 63/100: START
[2026-12-04T18:08:41.883212+00:00] CYCLE 63: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:09:02.717382+00:00] CYCLE 63: PASS | RECOVERY=5.289s
[2026-12-04T18:09:03.033306+00:00] CYCLE 64/100: START
[2026-12-04T18:09:03.885525+00:00] CYCLE 64: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:09:22.708421+00:00] CYCLE 64: PASS | RECOVERY=3.251s
[2026-12-04T18:09:23.012654+00:00] CYCLE 65/100: START
[2026-12-04T18:09:23.856744+00:00] CYCLE 65: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:09:44.641191+00:00] CYCLE 65: PASS | RECOVERY=5.223s
[2026-12-04T18:09:44.955679+00:00] CYCLE 66/100: START
[2026-12-04T18:09:45.807606+00:00] CYCLE 66: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:10:06.587951+00:00] CYCLE 66: PASS | RECOVERY=5.233s
[2026-12-04T18:10:06.893304+00:00] CYCLE 67/100: START
[2026-12-04T18:10:07.750095+00:00] CYCLE 67: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:10:28.535555+00:00] CYCLE 67: PASS | RECOVERY=5.224s
[2026-12-04T18:10:28.842031+00:00] CYCLE 68/100: START
[2026-12-04T18:10:29.690949+00:00] CYCLE 68: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:10:50.482185+00:00] CYCLE 68: PASS | RECOVERY=5.244s
[2026-12-04T18:10:50.793094+00:00] CYCLE 69/100: START
[2026-12-04T18:10:51.636272+00:00] CYCLE 69: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:11:12.430420+00:00] CYCLE 69: PASS | RECOVERY=5.231s
[2026-12-04T18:11:12.743161+00:00] CYCLE 70/100: START
[2026-12-04T18:11:13.614870+00:00] CYCLE 70: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:11:34.397888+00:00] CYCLE 70: PASS | RECOVERY=5.238s
[2026-12-04T18:11:34.708401+00:00] CYCLE 71/100: START
[2026-12-04T18:11:35.549692+00:00] CYCLE 71: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:11:56.344734+00:00] CYCLE 71: PASS | RECOVERY=5.24s
[2026-12-04T18:11:56.650500+00:00] CYCLE 72/100: START
[2026-12-04T18:11:57.502158+00:00] CYCLE 72: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:12:18.301449+00:00] CYCLE 72: PASS | RECOVERY=5.244s
[2026-12-04T18:12:18.615097+00:00] CYCLE 73/100: START
[2026-12-04T18:12:19.472089+00:00] CYCLE 73: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:12:40.254843+00:00] CYCLE 73: PASS | RECOVERY=5.23s
[2026-12-04T18:12:40.558482+00:00] CYCLE 74/100: START
[2026-12-04T18:12:43.410774+00:00] CYCLE 74: DISCONNECT CONFIRMED IN 2.007s
[2026-12-04T18:13:02.200980+00:00] CYCLE 74: PASS | RECOVERY=3.218s
[2026-12-04T18:13:02.504936+00:00] CYCLE 75/100: START
[2026-12-04T18:13:03.360067+00:00] CYCLE 75: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:13:22.218893+00:00] CYCLE 75: PASS | RECOVERY=3.235s
[2026-12-04T18:13:22.579900+00:00] CYCLE 76/100: START
[2026-12-04T18:13:23.475960+00:00] CYCLE 76: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:13:44.241861+00:00] CYCLE 76: PASS | RECOVERY=5.228s
[2026-12-04T18:13:44.558702+00:00] CYCLE 77/100: START
[2026-12-04T18:13:45.405728+00:00] CYCLE 77: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:14:06.270279+00:00] CYCLE 77: PASS | RECOVERY=5.295s
[2026-12-04T18:14:06.577992+00:00] CYCLE 78/100: START
[2026-12-04T18:14:07.431501+00:00] CYCLE 78: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:14:30.233489+00:00] CYCLE 78: PASS | RECOVERY=7.252s
[2026-12-04T18:14:30.538822+00:00] CYCLE 79/100: START
[2026-12-04T18:14:31.388199+00:00] CYCLE 79: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:14:54.345587+00:00] CYCLE 79: PASS | RECOVERY=7.413s
[2026-12-04T18:14:54.656174+00:00] CYCLE 80/100: START
[2026-12-04T18:14:55.491049+00:00] CYCLE 80: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:15:18.361723+00:00] CYCLE 80: PASS | RECOVERY=7.325s
[2026-12-04T18:15:18.670424+00:00] CYCLE 81/100: START
[2026-12-04T18:15:19.509644+00:00] CYCLE 81: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:15:40.292388+00:00] CYCLE 81: PASS | RECOVERY=5.236s
[2026-12-04T18:15:40.605584+00:00] CYCLE 82/100: START
[2026-12-04T18:15:41.447153+00:00] CYCLE 82: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:16:02.222121+00:00] CYCLE 82: PASS | RECOVERY=5.227s
[2026-12-04T18:16:02.545651+00:00] CYCLE 83/100: START
[2026-12-04T18:16:03.390244+00:00] CYCLE 83: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:16:24.166751+00:00] CYCLE 83: PASS | RECOVERY=5.228s
[2026-12-04T18:16:24.482006+00:00] CYCLE 84/100: START
[2026-12-04T18:16:27.327699+00:00] CYCLE 84: DISCONNECT CONFIRMED IN 2.007s
[2026-12-04T18:16:48.113276+00:00] CYCLE 84: PASS | RECOVERY=5.239s
[2026-12-04T18:16:48.417875+00:00] CYCLE 85/100: START
[2026-12-04T18:16:51.263593+00:00] CYCLE 85: DISCONNECT CONFIRMED IN 2.006s
[2026-12-04T18:17:10.042349+00:00] CYCLE 85: PASS | RECOVERY=3.222s
[2026-12-04T18:17:10.345152+00:00] CYCLE 86/100: START
[2026-12-04T18:17:11.197048+00:00] CYCLE 86: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:17:31.975699+00:00] CYCLE 86: PASS | RECOVERY=5.213s
[2026-12-04T18:17:32.275114+00:00] CYCLE 87/100: START
[2026-12-04T18:17:33.128571+00:00] CYCLE 87: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:17:53.900205+00:00] CYCLE 87: PASS | RECOVERY=5.227s
[2026-12-04T18:17:54.210400+00:00] CYCLE 88/100: START
[2026-12-04T18:17:55.054567+00:00] CYCLE 88: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:18:17.853240+00:00] CYCLE 88: PASS | RECOVERY=7.238s
[2026-12-04T18:18:18.167896+00:00] CYCLE 89/100: START
[2026-12-04T18:18:19.015185+00:00] CYCLE 89: DISCONNECT CONFIRMED IN 0.002s
[2026-12-04T18:18:39.834460+00:00] CYCLE 89: PASS | RECOVERY=5.227s
[2026-12-04T18:18:40.139225+00:00] CYCLE 90/100: START
[2026-12-04T18:18:40.981639+00:00] CYCLE 90: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:18:59.747980+00:00] CYCLE 90: PASS | RECOVERY=3.213s
[2026-12-04T18:19:00.050922+00:00] CYCLE 91/100: START
[2026-12-04T18:19:00.903094+00:00] CYCLE 91: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:19:19.675345+00:00] CYCLE 91: PASS | RECOVERY=3.223s
[2026-12-04T18:19:19.982955+00:00] CYCLE 92/100: START
[2026-12-04T18:19:20.815999+00:00] CYCLE 92: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:19:41.595603+00:00] CYCLE 92: PASS | RECOVERY=5.215s
[2026-12-04T18:19:41.899741+00:00] CYCLE 93/100: START
[2026-12-04T18:19:44.742228+00:00] CYCLE 93: DISCONNECT CONFIRMED IN 2.007s
[2026-12-04T18:20:05.520489+00:00] CYCLE 93: PASS | RECOVERY=5.236s
[2026-12-04T18:20:05.826395+00:00] CYCLE 94/100: START
[2026-12-04T18:20:08.679507+00:00] CYCLE 94: DISCONNECT CONFIRMED IN 2.007s
[2026-12-04T18:20:27.453944+00:00] CYCLE 94: PASS | RECOVERY=3.209s
[2026-12-04T18:20:27.763079+00:00] CYCLE 95/100: START
[2026-12-04T18:20:28.610949+00:00] CYCLE 95: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:21:39.519661+00:00] CYCLE 95: PASS | RECOVERY=55.332s
[2026-12-04T18:21:39.869206+00:00] CYCLE 96/100: START
[2026-12-04T18:21:40.732949+00:00] CYCLE 96: DISCONNECT CONFIRMED IN 0.002s
[2026-12-04T18:22:01.557895+00:00] CYCLE 96: PASS | RECOVERY=5.268s
[2026-12-04T18:22:01.884739+00:00] CYCLE 97/100: START
[2026-12-04T18:22:02.735089+00:00] CYCLE 97: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:22:23.549931+00:00] CYCLE 97: PASS | RECOVERY=5.226s
[2026-12-04T18:22:23.860845+00:00] CYCLE 98/100: START
[2026-12-04T18:22:26.721396+00:00] CYCLE 98: DISCONNECT CONFIRMED IN 2.003s
[2026-12-04T18:22:47.538626+00:00] CYCLE 98: PASS | RECOVERY=5.253s
[2026-12-04T18:22:47.855360+00:00] CYCLE 99/100: START
[2026-12-04T18:22:48.700566+00:00] CYCLE 99: DISCONNECT CONFIRMED IN 0.001s
[2026-12-04T18:23:09.487585+00:00] CYCLE 99: PASS | RECOVERY=5.228s
[2026-12-04T18:23:09.796712+00:00] CYCLE 100/100: START
[2026-12-04T18:23:10.648696+00:00] CYCLE 100: DISCONNECT CONFIRMED IN 0.002s
[2026-12-04T18:23:29.431111+00:00] CYCLE 100: PASS | RECOVERY=3.225s
[2026-12-04T18:23:30.651337+00:00] MT5 CLIENT CLOSED

==========================================================
MT5 100-CYCLE NETWORK RECOVERY TEST
==========================================================
COMPLETED: 100/100
PASSED: 100
FAILED: 0
FIREWALL CLEANUP: True
RESOURCE GUARDRAILS: True
RECOVERY STATISTICS: {'count': 100, 'mean_seconds': 5.64, 'median_seconds': 5.231, 'minimum_seconds': 3.209, 'maximum_seconds': 55.332}
OVERALL: PASS
REPORT: C:\Users\DENIZ\Downloads\MetaTrader5-Phase1\mt5_network_recovery_100_20261204_174537.json
(.venv) PS C:\Users\DENIZ\Downloads\MetaTrader5-Phase1>
