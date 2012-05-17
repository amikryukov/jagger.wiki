# Jagger Deployment
## Introduction to the System Configuration
Jagger is pretty configurable system. It could be launched in local or distributed mode, with internal or external DBMS, with or without monitoring agents.

All specified could be be configured with corresponding properties. 

The main configuration Jagger's file is `default.environment.properties` . 
It contains properties for managing:

<ul>
<li>roles with that Jagger instance could be launched (<b>MASTER</b>, <b>KERNEL</b>, <b>RDB_SERVER</b>, <b>REPORTER</b>, <b>COORDINATION_SERVER</b> and so on).
<p><ul>
<li><b>MASTER</b> is a node that distributes tests execution between <b>KERNEL</b>s, decides when workload should be stopped, gathers hi-level statistics.. Could exist only one instance within configuration.</li>
<li><b>KERNEL</b> is a node that creates workload on a tested system. In the distributed mode any count of <b>KERNEL</b>s could be present.</li>
<li><b>COORDINATION_SERVER</b> is a node that used for communication purpose between <b>MASTER</b>, <b>KERNEL</b>s, monitoring agents. Could exist only one instance within configuration.</li>
<li><b>RDB_SERVER</b> is a node that responsible for storing aggregated data and execution summary. Currently MySQL and H2 could be used. Could exist only one instance within configuration.</li>
<li><b>REPORTER</b> is a node that responsible for reports building. Could be used for building reports on existing in DBMS data. Could exist only one instance within configuration.</li>
</ul></p>
</li>
<li>DBMS settings.</li>
<li>settings for coordinator server.</li>
<li>settings for file system storage.</li>
</ul>
Every property from `default.environment.properties` could be overridden in profile or from a command line during system start.

## Jagger Profiles

Currently existing profiles:

* **local** - profile for running Jagger in local mode on developer's machine.
* **ci-local** - profile for running Jagger in local mode on virtual machine.
* **ci-distributed** - profile for running Jagger in distributed mode on virtual machines.
* **ci-report** - profile for running Jagger in report generation mode on virtual machine.

Samples of profile choosing for Jagger start:

    ./start.sh profiles/local/environment.properties
    ./start.sh profiles/ci-**REPORTER**/environment-**REPORTER**.properties

### Local Mode

Local mode is a mode within that whole infrastructure is launched in single JVM.

Local profile location is `JAGGER_HOME/profiles/local`. That directory contains file `environment.properties` that overrides some properties from `default.environment.properties`.

* chassis.roles setting value specifies what roles should be launched within one JVM. E.g. `chassis.roles=MASTER,KERNEL,RDB_SERVER,HTTP_COORDINATION_SERVER`
* `chassis.coordination.bean=memoryCoordinator` means that no external coordinator will be used for communication between **MASTER** and **KERNEL**. Coordinator with in-memory implementation will be used for that mode.
* `chassis.log.storage.bean=localFileStorage` means that information for aggregation will be stored in local FileSystem.
* `chassis.log.storage.file.workspace=${chassis.workspace}/storage` specifies path where information for aggregation should be stored.

### External RDBMS for Storing Test Results

Jagger can store final results in its own embedded database or in external database. The last alternative slightly complicates deployment (you need to deploy and configure standalone RDBMS), but enable you to browse and manage test results at any time using any DB visualization tool.

To make Jagger use external database the next properties should be overridden in profile's `environment.properties` file:

    chassis.storage.rdb.client.driver
    chassis.storage.rdb.client.url
    chassis.storage.rdb.username
    chassis.storage.rdb.password
    chassis.storage.hibernate.dialect

MySQL is a typical choice for external DB. Configuration for MySQL looks as follows:

    chassis.storage.rdb.client.driver=com.mysql.jdbc.Driver
    chassis.storage.rdb.client.url=jdbc:mysql://macys-jagger1.vm.griddynamics.net:3306/jaggerdb
    chassis.storage.rdb.username=******
    chassis.storage.rdb.password=******
    chassis.storage.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect

###Distributed Mode

For extensive workload creation Jagger could be launched on multiple servers.

Next roles are needed for distributed mode:

* one instance with **MASTER** role
* one instance with **COORDINATION_SERVER** role
* one or more instances with **KERNEL** role

Communication between **MASTER** and **KERNEL**s comes through **COORDINATION_SERVER**. 

**MASTER** doesn't have information about **KERNEL**s that will do workload before its start. **KERNEL** has an address of **COORDINATION_SERVER** (`chassis.coordinator.zookeeper.endpoint`) in it's config and registers on **COORDINATION_SERVER** after start. **MASTER** gets list of available **KERNEL**s from **COORDINATION_SERVER** and distributes tasks for execution among registered **KERNEL**s after start. Report with execution results available on **MASTER** after execution finished.

###**KERNEL** Configuration

Typical `environment.properties` file for **KERNEL** role:

    chassis.roles=KERNEL
    chassis.coordinator.zookeeper.endpoint=macys-jagger1.vm.griddynamics.net:2181
    chassis.workspace=./jaggerworkspace
    chassis.storage.fs.default.name=hdfs://macys-jagger1.vm.griddynamics.net/
    chassis.storage.rdb.client.driver=com.mysql.jdbc.Driver
    chassis.storage.rdb.client.url=jdbc:mysql://macys-jagger1.vm.griddynamics.net:3306/jaggerdb
    chassis.storage.rdb.username=******
    chassis.storage.rdb.password=******
    chassis.storage.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect
    jagger.default.environment.properties=./configuration/basic/default.environment.properties

Typical scenario of launching Jagger in a distributed mode:

* Multiple Jagger instances with **KERNEL** role (`chassis.roles=KERNEL`) are launched. 
* **KERNEL**s are waiting for **COORDINATION_SERVER** to register. 
* Optional One or more monitoring agents start and wait for **COORDINATION_SERVER** to register. 
* **MASTER** starts, parses tasks for execution list and waits for **COORDINATION_SERVER**. 
* After **COORDINATION_SERVER** started **MASTER** retrieves list of active **KERNEL**s and monitoring agents. 
* If active **KERNEL**s count < `chassis.conditions.min.kernels.count` **MASTER** waits till more **KERNEL**s registered. 
* If monitoring enabled (`chassis.conditions.monitoring.enable=true) and active agents count < `chassis.conditions.min.agents.count` **MASTER** waits till more monitoring agents registered. 
* **MASTER** distributes tasks between active **KERNEL**s. 
* After all tasks execution finished **MASTER** stores data about execution to DB and generates report. 
* **MASTER** and **COORDINATION_SERVER** could be launched on the same server.

### Deploy Scripts

Shell scripts that currently used for deploy located in `JAGGER_HOME/trunk/distribution/*.sh`

* local mode - `deploy_local_mode.sh`
* distributed mode - `deploy_multiple_kernels.sh`
* report only mode - `deploy_local_mode_ReportOnly.sh`