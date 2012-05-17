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