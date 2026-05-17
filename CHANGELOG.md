
1.3.0 REAL-TIME SUPPORT May 2026

* Highlights
  - bdsim can run in real-time, good performance upto tens of Hz
  - same programming model
  - various configurations including native Raspberry Pi, or serial-connected Arduino
  - `TELEMETRY` block and `telemetry_client` supports remote real-time viewing of i/o signals

* Code
  - bdsim refactor in `BDSim()` and `BDRealTime()` runners
  - same block factory model
  - started refactor to avoid importing heavy packages like MPL unless absolutely needed.
  - timing controlled by thread timers, POSIX timers or GCD (MacOS)
  - analytics on sample latency and skips
  - block metadata interface used by editors (bdedit) has changed, this is a heavyweight operation that is now
    longer routinely performed by bdsim

* i/o provider framework
  - exposes generic ANALOGIN, ANALOGOUT, DIGITALIN, DIGTIALOUT, PWMOUT blocks
  - provider framework provides hardware specific coding, eg. pyserial for serial-connected devices,
    gpiozero, pigpio, etc. for Raspberry Pi
  - configured using a .toml file to keep device specific params away from the user's model
  - "mock" provider allows code to be run on a device with no i/o for testing purposes, outputs are lost, inputs are all zero.
  - safe shutdown attempts to catch all terminating signals and set specifified outputs to specified values.
  - currently supports:
    - Raspberry Pi hardware: native PWM (GPIO18), analog input via MC3008 SPI-connected ADC
    - TCLab serial protocol
    - Firmata sketches serial protocol

* Telemetry
  - `Matplotlib` is not suitable for embedded control on a Raspberry Pi, too heavyweight, might be no screen, forwarding
    a graphics window is expensive.
  - `TELEMETRY` block sends data at sample rate as line JSON (JSONL) over UDP, periodically sends the data schema as JSON to be robust to lossy connections
  - `telemetry_client` is a TkInter app that receives telemetry data and displays it with a scope-like interface.  It listens on a specific port, and 
    on commencement of packets starts plotting.  `TELEMETRY` block points to the client's listen port, via block parameter, config tile or environent variable.

1.2.1

* fix bug in bdedit roundtrip, load then save gave a broken model

1.2.0 May 2026

* Highlights
  - reworked integration engine to use solve_ivp from SciPy which supports events
  - more notebooks and examples
  - much faster dynamic block loading
  - type hinting throughout
  - bdedit reliability improved, now uses PySide6
  - massive use of CoPilot
  - runs in Jupyter and JupyterLite
  
* Code quality
  - more unit tests
  - comperehensive type hinting
  - reengineered supporting classes to build on native container classes
  - counters replaced by itertools.count
  - better repr and str functions
  - custom exceptions
  - all data attributes in Block are now protected (prefixed by _).  The only public attributes are set by block constructors.  This allows for discovery of parameters for possible run-time changing.

* Option handling
  - sys.argv passed through to user code
  - better -h display: use option grouping and subheadings
  - better argparse handling, use exclusive options to simplify
  - unused options are passed through to user code in sys.argv
  - attempt to catch mispelt options 

  * Runtime
  - lazy block loading, greatly speeds startup
  - better tracebacks for run-time errors
  - more options can be passed to integration engine
  - can save results to JSON

* Compile
  - wire errors include the file:linenum where the offending wire was created
  - scheduler now allows feedthrough blocks
  - reworked the algebraic loop detector, previously could miss a loop or recurse infinitely
  - depth option on report_summary

* Subsystem
  - can import .bd file as a subsystem

* bdload safety checks

* examples and notebooks

  - added cart pole demo
  - added bouncing ball demo to showcase EVENT block
  - lots more examples, with minimum documentation
  - set of notebooks that can be run in JupyterLite with animations

* Graphics
  - tiling, wide/tall options
  - tiles within a container window
  - data cursor
  - dark styling
  - MPL backend handling, works with %matplotlib in Jupyter
  - animations work in JupyterLite

* Integration engine
  - using `solve_ivp`
  - EVENT block
  - system state handling
  - context/simstate completely reengineered
  - periodic stops for compatability
  - reduce indirection in moving values from output port to input port, now use a PortValue object referred to by both ends.

* Blocks
  - EVENT uses the crossing-event machinery
  - STOP now uses the crossing-event machinery
  - ANIMATION block for simple custom graphics
  - added _safe methods
  - state handling x
  - continuous time
    - working DERIV and PID blocks
    - LTI_SISO supports various state space model structures
  - discrete time
    - mirror the full set of continuous time blocks (INTEG_S, DERIV_S, LTI_SS_S, LTI_SISO_S, POSEINTEGRATOR_S) + ZOH

* Testing
  - more testing
  - smoke tests for examples and notebooks

* bdedit
  - fix crashes, code changes, more exception catching
  - periodic saves, crash save
  - new block_library interface
  - uses PySide6 rather than PyQt.  More permissive licence.
  - 'V' will shift and scale the diagram to fill the canvas
  - uses new block_library interface
  - dialogs for export save
  - SVG output
  - handle dark/light themes
  - distributed as an app bundle.

1.1.0 May 2023

## 2021-06-06

* arithmetic operators autogenerate blocks
* `*` operator replaced by `>>` operator, thanks to [Cal Hays](https://github.com/CallumJHays) for both suggestions
* simple [event handling](Event-handling) allow more accurate results for discontinuous inputs, eg. STEP block
* new RAMP and NULL block, the latter useful for testing
* new DICT block, like a mux but with names, works with ITEM block
* PRINT block now has better formatting
* SCOPEXY block has named input ports now: `x` and `y`
* unit tests working again
* `len(blockdiagram)` is the number of blocks
* fix bug with `BDSim()` being instantiated multiple times
* new way to schedule execution of blocks, now a [data flow graph](Evaluation)
* updates to wiki documentation, some documentation polish


Coming soon, a GUI-based editor.

## 2021-03-28  commit 2296858

### Major syntax change. 

The old syntax

```python
import bdsim

bd = bdsim.BlockDiagram()  # create an empty block diagram

 .
 .
 .
out = bd(5)  # simulate the model
```

is now

```python
import bdsim

sim = bdsim.BDSim(animation=True)  # create simulator
bd = sim.blockdiagram()  # create an empty block diagram

 .
 .
 .
out = sim.run(bd, 5)  # simulate the model
```

Trying to separate out all the operating specific stuff (matplotlib, argparse, SciPy) from the blocks and wires.  Longer term aim is to make the blocks stateless, but not there yet.

### Clocked blocks

```python
clock = bd.clock(2, 'Hz')  # create a 2Hz clock
zoh = bd.ZOH(clock)  # create a ZOH block that samples on this clock
```

A clock can drive multiple clocked blocks.  The discrete state associated with a particular clock is kept within the `Clock` block.# Getting started

# 1.0.0 Jan 2023

# 0.9.0 July 2022


# 2021-06-06

* arithmetic operators autogenerate blocks
* `*` operator replaced by `>>` operator, thanks to [Cal Hays](https://github.com/CallumJHays) for both suggestions
* simple [event handling](Event-handling) allow more accurate results for discontinuous inputs, eg. STEP block
* new RAMP and NULL block, the latter useful for testing
* new DICT block, like a mux but with names, works with ITEM block
* PRINT block now has better formatting
* SCOPEXY block has named input ports now: `x` and `y`
* unit tests working again
* `len(blockdiagram)` is the number of blocks
* fix bug with `BDSim()` being instantiated multiple times
* new way to schedule execution of blocks, now a [data flow graph](Evaluation)
* updates to wiki documentation, some documentation polish

# 2021-03-28  commit 2296858

### Major syntax change. 

The old syntax

```python
import bdsim

bd = bdsim.BlockDiagram()  # create an empty block diagram

 .
 .
 .
out = bd(5)  # simulate the model
```

is now

```python
import bdsim

sim = bdsim.BDSim(animation=True)  # create simulator
bd = sim.blockdiagram()  # create an empty block diagram

 .
 .
 .
out = sim.run(bd, 5)  # simulate the model
```

Trying to separate out all the operating specific stuff (matplotlib, argparse, SciPy) from the blocks and wires.  Longer term aim is to make the blocks stateless, but not there yet.

### Clocked blocks

```python
clock = bd.clock(2, 'Hz')  # create a 2Hz clock
zoh = bd.ZOH(clock)  # create a ZOH block that samples on this clock
```

A clock can drive multiple clocked blocks.  The discrete state associated with a particular clock is kept within the `Clock` block.# Getting started


# 0.7.0 June 2020

* New blocks: PRINT, INTEGRATOR, MUX, DEMUX, MULTIROTOR, MULTIROTORPLOT
* top level block diagram class becomes BlockDiagram

# 0.6.0 June 2020

* movie generation
* LTI_SS, LTI_SS_SISO, CLIP, PROD
* update examples, create RVC2 examples

# 0.5.0 May 2020

* First release to PyPI

