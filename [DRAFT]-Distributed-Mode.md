

link to the source: https://github.com/griddynamics/jagger/wiki/Jagger-Deployment#distributed-mode


##Distributed Mode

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
    chassis.coordinator.zookeeper.endpoint=test-jagger1.vm.griddynamics.net:2181
    chassis.workspace=./jaggerworkspace
    chassis.storage.fs.default.name=hdfs://test-jagger1.vm.griddynamics.net/
    chassis.storage.rdb.client.driver=com.mysql.jdbc.Driver
    chassis.storage.rdb.client.url=jdbc:mysql://test-jagger1.vm.griddynamics.net:3306/jaggerdb
    chassis.storage.rdb.username=******
    chassis.storage.rdb.password=******
    chassis.storage.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect

###**KERNEL** Life cycle

#### Registration
![Kernel life cycle - registration](http://gdurl.com/OqDZ)

#### Test Execution


###**MASTER** Configuration

Typical `environment.properties` file for **MASTER** role:

    chassis.roles=MASTER,COORDINATION_SERVER,HTTP_COORDINATION_SERVER
    chassis.master.session.configuration.bean.name=testConfiguration
    chassis.coordinator.zookeeper.endpoint=test-jagger1.vm.griddynamics.net:2181
    chassis.workspace=./jaggerworkspace
    chassis.storage.fs.default.name=hdfs://test-jagger1.vm.griddynamics.net/
    chassis.storage.rdb.client.driver=com.mysql.jdbc.Driver
    chassis.storage.rdb.client.url=jdbc:mysql://test-jagger1.vm.griddynamics.net:3306/jaggerdb
    chassis.storage.rdb.username=******
    chassis.storage.rdb.password=******
    chassis.storage.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect
    chassis.conditions.monitoring.enable=true
    chassis.conditions.min.agents.count=2
    chassis.conditions.min.kernels.count=2

###**MASTER** Life cycle
    
Make your own profiles, and launch Jagger with it.
> [more about configuration properties](http://griddynamics.github.io/jagger/doc/group__Main__Properties__group.html)
    