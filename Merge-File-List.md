leon@ubuntu:~/vnpy192$ git merge vnpy_org192
Auto-merging vnpy/trader/gateway/ctpGateway/ctpGateway.py
Auto-merging vnpy/trader/app/ctaStrategy/ctaBacktesting.py
Merge made by the 'recursive' strategy.
 examples/CtaBacktesting/runBacktesting.py          |     2 +-
 examples/CtaBacktesting/runOptimization.py         |     2 +-
 examples/VnTrader/MINITEST_connect.json            |     9 +
 examples/VnTrader/MINI_connect.json                |     9 +
 examples/VnTrader/run.py                           |    15 +-
 vnpy/api/mini/CMakeLists.txt                       |   106 +
 vnpy/api/mini/__init__.py                          |     6 +
 vnpy/api/mini/build.sh                             |    15 +
 vnpy/api/mini/ctp_data_type.py                     |  6659 ++++++++++++
 vnpy/api/mini/ctpapi/ThostFtdcMdApi.h              |   159 +
 vnpy/api/mini/ctpapi/ThostFtdcTraderApi.h          |   629 ++
 vnpy/api/mini/ctpapi/ThostFtdcUserApiDataType.h    |  6420 ++++++++++++
 vnpy/api/mini/ctpapi/ThostFtdcUserApiStruct.h      |  8796 ++++++++++++++++
 vnpy/api/mini/ctpapi/libthostmduserapi.so          |   Bin 0 -> 802697 bytes
 vnpy/api/mini/ctpapi/libthosttraderapi.so          |   Bin 0 -> 3586721 bytes
 vnpy/api/mini/ctpapi/thostmduserapi.dll            |   Bin 0 -> 406528 bytes
 vnpy/api/mini/ctpapi/thostmduserapi.lib            |   Bin 0 -> 3710 bytes
 vnpy/api/mini/ctpapi/thosttraderapi.dll            |   Bin 0 -> 1768448 bytes
 vnpy/api/mini/ctpapi/thosttraderapi.lib            |   Bin 0 -> 3846 bytes
 vnpy/api/mini/pyscript/ThostFtdcMdApi.h            |   159 +
 vnpy/api/mini/pyscript/ThostFtdcTraderApi.h        |   629 ++
 vnpy/api/mini/pyscript/ThostFtdcUserApiDataType.h  |  6420 ++++++++++++
 vnpy/api/mini/pyscript/ThostFtdcUserApiStruct.h    |  8796 ++++++++++++++++
 vnpy/api/mini/pyscript/ctp_data_type.py            |  6416 ++++++++++++
 vnpy/api/mini/pyscript/ctp_md_define.cpp           |    13 +
 vnpy/api/mini/pyscript/ctp_md_function.cpp         |    29 +
 vnpy/api/mini/pyscript/ctp_md_header_function.h    |     4 +
 vnpy/api/mini/pyscript/ctp_md_header_on.h          |    23 +
 vnpy/api/mini/pyscript/ctp_md_header_process.h     |    26 +
 vnpy/api/mini/pyscript/ctp_md_process.cpp          |   214 +
 vnpy/api/mini/pyscript/ctp_md_switch.cpp           |    78 +
 vnpy/api/mini/pyscript/ctp_md_task.cpp             |   283 +
 vnpy/api/mini/pyscript/ctp_md_wrap.cpp             |   120 +
 vnpy/api/mini/pyscript/ctp_struct.py               |  8800 ++++++++++++++++
 vnpy/api/mini/pyscript/ctp_td_define.cpp           |   107 +
 vnpy/api/mini/pyscript/ctp_td_function.cpp         |  1090 ++
 vnpy/api/mini/pyscript/ctp_td_header_function.h    |   132 +
 vnpy/api/mini/pyscript/ctp_td_header_on.h          |   211 +
 vnpy/api/mini/pyscript/ctp_td_header_process.h     |   214 +
 vnpy/api/mini/pyscript/ctp_td_process.cpp          |  3959 +++++++
 vnpy/api/mini/pyscript/ctp_td_switch.cpp           |   642 ++
 vnpy/api/mini/pyscript/ctp_td_task.cpp             |  2907 ++++++
 vnpy/api/mini/pyscript/ctp_td_wrap.cpp             |  1248 +++
 vnpy/api/mini/pyscript/generate_data_type.py       |   103 +
 vnpy/api/mini/pyscript/generate_md_functions.py    |   292 +
 vnpy/api/mini/pyscript/generate_struct.py          |    57 +
 vnpy/api/mini/pyscript/generate_td_functions.py    |   299 +
 vnpy/api/mini/readme.md                            |    79 +
 vnpy/api/mini/thostmduserapi.dll                   |   Bin 0 -> 406528 bytes
 vnpy/api/mini/thosttraderapi.dll                   |   Bin 0 -> 1768448 bytes
 vnpy/api/mini/vnctpmd.pyd                          |   Bin 0 -> 374272 bytes
 vnpy/api/mini/vnctpmd/vnctpmd.sln                  |    22 +
 vnpy/api/mini/vnctpmd/vnctpmd/ReadMe.txt           |    48 +
 vnpy/api/mini/vnctpmd/vnctpmd/dllmain.cpp          |    19 +
 vnpy/api/mini/vnctpmd/vnctpmd/stdafx.cpp           |     8 +
 vnpy/api/mini/vnctpmd/vnctpmd/stdafx.h             |    16 +
 vnpy/api/mini/vnctpmd/vnctpmd/targetver.h          |     8 +
 vnpy/api/mini/vnctpmd/vnctpmd/vnctpmd.cpp          |   979 ++
 vnpy/api/mini/vnctpmd/vnctpmd/vnctpmd.h            |   314 +
 vnpy/api/mini/vnctpmd/vnctpmd/vnctpmd.vcxproj      |   122 +
 .../mini/vnctpmd/vnctpmd/vnctpmd.vcxproj.filters   |    70 +
 vnpy/api/mini/vnctpmd/vnctpmd/vnctpmd.vcxproj.user |     4 +
 vnpy/api/mini/vnctptd.pyd                          |   Bin 0 -> 954368 bytes
 vnpy/api/mini/vnctptd/vnctptd.sln                  |    22 +
 vnpy/api/mini/vnctptd/vnctptd/ReadMe.txt           |    48 +
 vnpy/api/mini/vnctptd/vnctptd/dllmain.cpp          |    19 +
 vnpy/api/mini/vnctptd/vnctptd/stdafx.cpp           |     8 +
 vnpy/api/mini/vnctptd/vnctptd/stdafx.h             |    16 +
 vnpy/api/mini/vnctptd/vnctptd/targetver.h          |     8 +
 vnpy/api/mini/vnctptd/vnctptd/vnctptd.cpp          | 10282 +++++++++++++++++++
 vnpy/api/mini/vnctptd/vnctptd/vnctptd.h            |  1196 +++
 vnpy/api/mini/vnctptd/vnctptd/vnctptd.vcxproj      |   121 +
 .../mini/vnctptd/vnctptd/vnctptd.vcxproj.filters   |    70 +
 vnpy/trader/app/ctaStrategy/ctaBacktesting.py      |     3 +-
 vnpy/trader/gateway/ctpGateway/ctpGateway.py       |     1 +
 vnpy/trader/gateway/miniGateway/__init__.py        |    11 +
 .../gateway/miniGateway/language/__init__.py       |    16 +
 .../miniGateway/language/chinese/__init__.py       |     0
 .../gateway/miniGateway/language/chinese/text.py   |    18 +
 .../miniGateway/language/english/__init__.py       |     0
 .../gateway/miniGateway/language/english/text.py   |    18 +
 vnpy/trader/gateway/miniGateway/miniGateway.py     |  1532 +++
 vnpy/trader/gateway/minitestGateway/__init__.py    |    11 +
 .../gateway/minitestGateway/language/__init__.py   |    16 +
 .../minitestGateway/language/chinese/__init__.py   |     0
 .../minitestGateway/language/chinese/text.py       |    18 +
 .../minitestGateway/language/english/__init__.py   |     0
 .../minitestGateway/language/english/text.py       |    18 +
 .../gateway/minitestGateway/minitestGateway.py     |  1533 +++
 .../gateway/minitestGateway/thostmduserapi.dll     |   Bin 0 -> 406528 bytes
 .../gateway/minitestGateway/thosttraderapi.dll     |   Bin 0 -> 1768448 bytes
 vnpy/trader/gateway/minitestGateway/vnctpmd.pyd    |   Bin 0 -> 374272 bytes
 vnpy/trader/gateway/minitestGateway/vnctptd.pyd    |   Bin 0 -> 954368 bytes
 93 files changed, 82766 insertions(+), 6 deletions(-)
 create mode 100644 examples/VnTrader/MINITEST_connect.json
 create mode 100644 examples/VnTrader/MINI_connect.json
 create mode 100644 vnpy/api/mini/CMakeLists.txt
 create mode 100644 vnpy/api/mini/__init__.py
 create mode 100644 vnpy/api/mini/build.sh
 create mode 100644 vnpy/api/mini/ctp_data_type.py
 create mode 100644 vnpy/api/mini/ctpapi/ThostFtdcMdApi.h
 create mode 100644 vnpy/api/mini/ctpapi/ThostFtdcTraderApi.h
 create mode 100644 vnpy/api/mini/ctpapi/ThostFtdcUserApiDataType.h
 create mode 100644 vnpy/api/mini/ctpapi/ThostFtdcUserApiStruct.h
 create mode 100644 vnpy/api/mini/ctpapi/libthostmduserapi.so
 create mode 100644 vnpy/api/mini/ctpapi/libthosttraderapi.so
 create mode 100644 vnpy/api/mini/ctpapi/thostmduserapi.dll
 create mode 100644 vnpy/api/mini/ctpapi/thostmduserapi.lib
 create mode 100644 vnpy/api/mini/ctpapi/thosttraderapi.dll
 create mode 100644 vnpy/api/mini/ctpapi/thosttraderapi.lib
 create mode 100644 vnpy/api/mini/pyscript/ThostFtdcMdApi.h
 create mode 100644 vnpy/api/mini/pyscript/ThostFtdcTraderApi.h
 create mode 100644 vnpy/api/mini/pyscript/ThostFtdcUserApiDataType.h
 create mode 100644 vnpy/api/mini/pyscript/ThostFtdcUserApiStruct.h
 create mode 100644 vnpy/api/mini/pyscript/ctp_data_type.py
 create mode 100644 vnpy/api/mini/pyscript/ctp_md_define.cpp
 create mode 100644 vnpy/api/mini/pyscript/ctp_md_function.cpp
 create mode 100644 vnpy/api/mini/pyscript/ctp_md_header_function.h
 create mode 100644 vnpy/api/mini/pyscript/ctp_md_header_on.h
 create mode 100644 vnpy/api/mini/pyscript/ctp_md_header_process.h
 create mode 100644 vnpy/api/mini/pyscript/ctp_md_process.cpp
 create mode 100644 vnpy/api/mini/pyscript/ctp_md_switch.cpp
 create mode 100644 vnpy/api/mini/pyscript/ctp_md_task.cpp
 create mode 100644 vnpy/api/mini/pyscript/ctp_md_wrap.cpp
 create mode 100644 vnpy/api/mini/pyscript/ctp_struct.py
 create mode 100644 vnpy/api/mini/pyscript/ctp_td_define.cpp
 create mode 100644 vnpy/api/mini/pyscript/ctp_td_function.cpp
 create mode 100644 vnpy/api/mini/pyscript/ctp_td_header_function.h
 create mode 100644 vnpy/api/mini/pyscript/ctp_td_header_on.h
 create mode 100644 vnpy/api/mini/pyscript/ctp_td_header_process.h
 create mode 100644 vnpy/api/mini/pyscript/ctp_td_process.cpp
 create mode 100644 vnpy/api/mini/pyscript/ctp_td_switch.cpp
 create mode 100644 vnpy/api/mini/pyscript/ctp_td_task.cpp
 create mode 100644 vnpy/api/mini/pyscript/ctp_td_wrap.cpp
 create mode 100644 vnpy/api/mini/pyscript/generate_data_type.py
 create mode 100644 vnpy/api/mini/pyscript/generate_md_functions.py
 create mode 100644 vnpy/api/mini/pyscript/generate_struct.py
 create mode 100644 vnpy/api/mini/pyscript/generate_td_functions.py
 create mode 100644 vnpy/api/mini/readme.md
 create mode 100644 vnpy/api/mini/thostmduserapi.dll
 create mode 100644 vnpy/api/mini/thosttraderapi.dll
 create mode 100644 vnpy/api/mini/vnctpmd.pyd
 create mode 100644 vnpy/api/mini/vnctpmd/vnctpmd.sln
 create mode 100644 vnpy/api/mini/vnctpmd/vnctpmd/ReadMe.txt
 create mode 100644 vnpy/api/mini/vnctpmd/vnctpmd/dllmain.cpp
 create mode 100644 vnpy/api/mini/vnctpmd/vnctpmd/stdafx.cpp
 create mode 100644 vnpy/api/mini/vnctpmd/vnctpmd/stdafx.h
 create mode 100644 vnpy/api/mini/vnctpmd/vnctpmd/targetver.h
 create mode 100644 vnpy/api/mini/vnctpmd/vnctpmd/vnctpmd.cpp
 create mode 100644 vnpy/api/mini/vnctpmd/vnctpmd/vnctpmd.h
 create mode 100644 vnpy/api/mini/vnctpmd/vnctpmd/vnctpmd.vcxproj
 create mode 100644 vnpy/api/mini/vnctpmd/vnctpmd/vnctpmd.vcxproj.filters
 create mode 100644 vnpy/api/mini/vnctpmd/vnctpmd/vnctpmd.vcxproj.user
 create mode 100644 vnpy/api/mini/vnctptd.pyd
 create mode 100644 vnpy/api/mini/vnctptd/vnctptd.sln
 create mode 100644 vnpy/api/mini/vnctptd/vnctptd/ReadMe.txt
 create mode 100644 vnpy/api/mini/vnctptd/vnctptd/dllmain.cpp
 create mode 100644 vnpy/api/mini/vnctptd/vnctptd/stdafx.cpp
 create mode 100644 vnpy/api/mini/vnctptd/vnctptd/stdafx.h
 create mode 100644 vnpy/api/mini/vnctptd/vnctptd/targetver.h
 create mode 100644 vnpy/api/mini/vnctptd/vnctptd/vnctptd.cpp
 create mode 100644 vnpy/api/mini/vnctptd/vnctptd/vnctptd.h
 create mode 100644 vnpy/api/mini/vnctptd/vnctptd/vnctptd.vcxproj
 create mode 100644 vnpy/api/mini/vnctptd/vnctptd/vnctptd.vcxproj.filters
 create mode 100644 vnpy/trader/gateway/miniGateway/__init__.py
 create mode 100644 vnpy/trader/gateway/miniGateway/language/__init__.py
 create mode 100644 vnpy/trader/gateway/miniGateway/language/chinese/__init__.py
 create mode 100644 vnpy/trader/gateway/miniGateway/language/chinese/text.py
 create mode 100644 vnpy/trader/gateway/miniGateway/language/english/__init__.py
 create mode 100644 vnpy/trader/gateway/miniGateway/language/english/text.py
 create mode 100644 vnpy/trader/gateway/miniGateway/miniGateway.py
 create mode 100644 vnpy/trader/gateway/minitestGateway/__init__.py
 create mode 100644 vnpy/trader/gateway/minitestGateway/language/__init__.py
 create mode 100644 vnpy/trader/gateway/minitestGateway/language/chinese/__init__.py
 create mode 100644 vnpy/trader/gateway/minitestGateway/language/chinese/text.py
 create mode 100644 vnpy/trader/gateway/minitestGateway/language/english/__init__.py
 create mode 100644 vnpy/trader/gateway/minitestGateway/language/english/text.py
 create mode 100644 vnpy/trader/gateway/minitestGateway/minitestGateway.py
 create mode 100644 vnpy/trader/gateway/minitestGateway/thostmduserapi.dll
 create mode 100644 vnpy/trader/gateway/minitestGateway/thosttraderapi.dll
 create mode 100644 vnpy/trader/gateway/minitestGateway/vnctpmd.pyd
 create mode 100644 vnpy/trader/gateway/minitestGateway/vnctptd.pyd
