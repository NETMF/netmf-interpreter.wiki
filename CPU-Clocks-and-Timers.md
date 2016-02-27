#### CPU Clocks and Timers
```C++
UINT32  CPU_SystemClock( );
UINT32  CPU_TicksPerSecond( );
UINT64  CPU_MillisecondsToTicks( UINT64 mSec );
UINT64  CPU_MillisecondsToTicks( UINT32 mSec );
UINT32  CPU_MicrosecondsToTicks( UINT32 uSec );
UINT64  CPU_MicrosecondsToTicks( UINT64 uSec );
UINT32  CPU_MicrosecondsToSystemClocks( UINT32 uSec );
UINT64  CPU_TicksToTime( UINT64 Ticks   );
UINT64  CPU_TicksToTime( UINT32 Ticks32 );
```

Declared in: [Time_decl.h](https://github.com/NETMF/netmf-interpreter/blob/dev/DeviceCode/include/Time_decl.h)
