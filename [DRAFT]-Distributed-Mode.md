##Distributed Mode

For extensive workload creation Jagger could be launched on multiple servers.

Next roles are needed for distributed mode:

* one instance with **MASTER** role
* one instance with **COORDINATION_SERVER** role usually on the same node as **MASTER**
* one or more instances with **KERNEL** role

Communication between **MASTER** and **KERNEL**s comes through **COORDINATION_SERVER**. 

Please refer to the diagram with [Jagger structure overview](https://github.com/griddynamics/jagger/wiki/Structure%2C-Test-flow-overview#structure) for more details.

**MASTER** doesn't have information about **KERNEL**s that will do workload before its start. **KERNEL** has an address of **COORDINATION_SERVER** (`chassis.coordinator.zookeeper.endpoint`) in it's config and registers on **COORDINATION_SERVER** after start. **MASTER** gets list of available **KERNEL**s from **COORDINATION_SERVER** and distributes tasks for execution among registered **KERNEL**s after start. Report with execution results available on **MASTER** after execution finished.

## Run Jagger in Distributed Mode

In order to start Jagger in distributed mode two set of properties should be created. Properties for Master node and properties for Kernel nodes.
Below you can find Simple configuration to start Jagger in Distributed mode.
You can start Master, Kernel nodes in any order.

To start Kernel or Master simply follow the steps from the [Getting Started guide](https://github.com/griddynamics/jagger/wiki/Getting-Started#2-step---launch-test-suite) with appropriate set of properties.

Monitoring capabilities are not present in the document in purpose of simplification and can be found on separate page. [Monitoring Capabilities](http://griddynamics.github.io/jagger/doc/MonitoringMain.html)

###**KERNEL** Configuration

Simple `environment.properties` file for **KERNEL** role:

    # role
    chassis.roles=KERNEL
    # coordinator access point
    chassis.coordinator.zookeeper.endpoint=test-jagger1.vm.griddynamics.net:2181
    # hdfs properties.
    chassis.workspace=./jaggerworkspace
    chassis.storage.fs.default.name=hdfs://test-jagger1.vm.griddynamics.net/


###**MASTER** Configuration

Simple `environment.properties` file for **MASTER** role:

    # role
    chassis.roles=MASTER,COORDINATION_SERVER,HTTP_COORDINATION_SERVER
    # test configuration to execute
    chassis.master.session.configuration.bean.name=testConfiguration
    # coordinator access point
    chassis.coordinator.zookeeper.endpoint=test-jagger1.vm.griddynamics.net:2181
    # hdfs properties.
    chassis.workspace=./jaggerworkspace
    chassis.storage.fs.default.name=hdfs://test-jagger1.vm.griddynamics.net/
    # data base properties
    chassis.storage.rdb.client.driver=com.mysql.jdbc.Driver
    chassis.storage.rdb.client.url=jdbc:mysql://test-jagger1.vm.griddynamics.net:3306/jaggerdb
    chassis.storage.rdb.username=******
    chassis.storage.rdb.password=******
    chassis.storage.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect
    # how many KERNELs to wait before test execution
    chassis.conditions.min.kernels.count=2

###**KERNEL** Life cycle

#### Registration
![Kernel life cycle - registration](http://gdurl.com/OqDZ)

#### Test Execution
![Kernel life cycle - test execution](http://gdurl.com/GCDa)

#### Monitoring

###**MASTER** Life cycle
// todo

Make your own profiles, and launch Jagger with it.
> [more about configuration properties](http://griddynamics.github.io/jagger/doc/group__Main__Properties__group.html)

link to the initial page: https://github.com/griddynamics/jagger/wiki/Jagger-Deployment#distributed-mode
    