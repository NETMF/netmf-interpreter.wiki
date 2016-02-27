#### CPU Power and Reset APIs
```C
BOOL CPU_Initialize();
void CPU_Reset();
void CPU_Sleep(SLEEP_LEVEL level, UINT64 wakeEvents);
void CPU_ChangePowerLevel(POWER_LEVEL level);
void CPU_Halt();
BOOL CPU_IsSoftRebootSupported();
```

Declared in: [power_decl.h](https://github.com/NETMF/netmf-interpreter/blob/dev/DeviceCode/include/power_decl.h)
