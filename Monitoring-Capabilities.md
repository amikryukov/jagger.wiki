# Monitoring Capabilities

Monitoring agent is functionality that allows to

1. gather information about available system resources
   * CPU
   * Memory
   * Network
1. gather information about testing system via JMX
   * Heap memory and non heap memory
   * Minor and major GC runs.

Monitoring agent is located at `JAGGER_HOME/monitoring/agent/`

Current implementation uses [Sigar](http://www.hyperic.com/products/sigar) for system resources monitoring and `javax.management.MBeanServerConnection` for information about System Under Test (*SUT*) gathering.

## Monitoring agent life-cycle.

1. Monitoring agent is launched on the same server with *SUT*.  
2. Pinging [cometd](http://cometd.org/) **COORDINATION_SERVER** implementation `chassis.coordination.cometd.url` and registers on **COORDINATION_SERVER** after it's available.
3. Receives Start command from **COORDINATION_SERVER**.
4. Processes received through **COORDINATION_SERVER** commands and sends responses.
5. Receives Stop command from **COORDINATION_SERVER**.
6. goto 2)
