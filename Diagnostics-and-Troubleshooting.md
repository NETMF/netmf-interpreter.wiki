## Diagnostics and Troubleshooting

The NETMF provides two communication channels for debugging and tracing messages:

| HAL Name      | Symbolic Name     |
| ------------- | ----------------- |
| DebugTextPort | `DEBUG_TEXT_PORT` |
| stdio         | `STDIO`           |

**DebugTextPort** is communication channel for debug messages in the debugger and is accessed via `debug_printf()` function in the HAL/PAL and `System.Diagnostic.Debug.Print()` method in managed code.

**stdio** is an internal HAL/PAL debug and tracing channel accessed via `hal_printf()` function and allows messages in the _Debugger_ and _DebugTextPort_ transport drivers.

### Instrumentation Trace Macrocell (ITM) Transport

The Cortex-M3/M4/M7 incorporates [Instrumentation Trace Macrocell (ITM)](http://infocenter.arm.com/help/topic/com.arm.doc.ddi0489d/BIICGJAF.html) unit that provides together with the Serial Viewer Output (SVO) trace capabilities. The ITM has 32 communication channels, the current version of NETMF support only channel 0 (defined as `ITM0`).

#### Solution Configuration

To configure **DebugTextPort** and **stdio** for ITM transport, define the following symbols in the `platform_selector.h`:
```C++
#define DEBUG_TEXT_PORT     ITM0
#define STDIO               ITM0
```

#### Viewing the ITM output - STM32 Discovery and Nucleo boards

The ITM output is delivered through the onboard ST-LINK/V2 debugger and can be
easily viewed in [STM32 ST-LINK utility](http://www.st.com/content/st_com/en/products/embedded-software/development-tool-software/stsw-link004.html)
application:

1. Launch STM32 ST-LINK Utility
2. On the **ST-LINK** menu select **Printf via SWO viewer**
3. In the **Serial Wire Viewer** dialog enter **System Clock** value (`SYSTEM_CLOCK_HZ` from `platform_selector.h`) and set **Stimulus port** to _0_ or _All_
4. Press the **Start** button

Example ITM output from STM32F746-Nucleo board running at 192 MHz

![STM32 ST-LINK SWV](https://github.com/cw2/netmf-wiki-images/blob/master/ST-LINK32-SWV.png)

For additional information please refer to [UM0892: STM32 ST-LINK utility software description (PDF)](http://www.st.com/resource/en/user_manual/cd00262073.pdf).