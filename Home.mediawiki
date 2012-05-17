__TOC__

== Obtaining Jagger ==
=== Distribution Download ===
Jagger is distributed as a zip archive that contains Jagger binaries, configuration, and all the dependencies. Distribution .zip could be retrieved from [[https://github.com/griddynamics/jagger/downloads]].

Available distributions:

=== Building from Sources ===
If you are going to customize or extend Jagger beyond standard configuration tweaks you should deal with its sources. It's easy to checkout and build the project:

* Checkout Jagger
** Make sure that GIT client, Maven 2, and Oracle JDK 1.6 are installed.
** Create your Jagger home directory (a directory where code base will be downloaded to) and set it as an active directory: <pre>cd JAGGER_HOME</pre>
** Checkout code using the following command: <pre>git clone git@github.com:griddynamics/jagger.git</pre>

* Build Jagger
<pre>
cd JAGGER_HOME/
mvn clean install 
</pre>

h2. Getting Started
This section describes how to run a simple test configuration that is bundled with the Jagger distribution.

* Unpack the distribution {code}unzip jagger-distribution-_&RELEASE_TYPE_-full.zip -d jagger-distribution-_&RELEASE_TYPE_-full{code}

File jagger/trunk/distribution/target/jagger-distribution-_&RELEASE_TYPE_-full.zip contains:
* configuration - Configuration for Jagger modules.
* libs - third party libraries used by Jagger.
* modules - Jagger core logic.
* profiles - instruction to Jagger about modules that should be launched (local, ci-report, distributed).
* shell scripts for launching.

Steps for running Jagger in the local mode with configuration for Google requesting with pool of queries are specified below.
* {code}vi JAGGER_HOME/jagger/trunk/distribution/target/jagger-distribution-_&RELEASE_TYPE_-full/jagger-distribution-_&RELEASE_TYPE_/configuration/master/session.properties{code}
** change chassis.master.session.configuration.bean.name value to testHttpTargetConfiguration
* run Jagger
** go to the directory with shell scripts {code}cd JAGGER_HOME/jagger/trunk/distribution/target/jagger-distribution-_&RELEASE_TYPE_-full/jagger-distribution-_&RELEASE_TYPE_{code}
** launch Jagger
*** under Linux {code}./start.sh profiles/local/environment.properties{code}
*** under Windows {code}java -Xmx2048m -Xms2048m -classpath "modules/chassis/*;modules/diagnostics/*;lib/*;configuration/boot/" -Dlog4j.configuration=jagger.log4j.properties com.griddynamics.jagger.JaggerLauncher profiles/local/environment.properties{code}
* After execution finished *report.pdf* is available in the current directory {code}JAGGER_HOME/jagger/trunk/distribution/target/jagger-distribution-_&RELEASE_TYPE_-full/jagger-distribution-_&RELEASE_TYPE_{code}

== Jagger Deployment ==
=== Introduction to the System Configuration ===
Jagger is pretty configurable system. It could be launched in local or distributed mode, with internal or external DBMS, with or without monitoring agents.
All specified could be be configured with corresponding properties.
The main configuration Jagger's file is *default.environment.properties*.
It contains properties for managing:
* roles with that Jagger instance could be launched (MASTER, KERNEL, RDB_SERVER, REPORTER, COORDINATION_SERVER and so on).
** *MASTER* is a node that distributes tests execution between KERNELs, decides when workload should be stopped, gathers hi-level statistics.. Could exist only one instance within configuration.
** *KERNEL* is a node that creates workload on a tested system. In the _distributed mode_ any count of KERNELs could be present.
** *COORDINATION_SERVER* is a node that used for communication purpose between MASTER, KERNELs, monitoring agents. Could exist only one instance within configuration.
** *RDB_SERVER* is a node that responsible for storing aggregated data and execution summary. Currently MySQL and H2(http://www.h2database.com/html/main.html) could be used. Could exist only one instance within configuration.
** *REPORTER* is a node that responsible for reports building. Could be used for building reports on existing in DBMS data. Could exist only one instance within configuration.
* DBMS settings.
* settings for coordinator server.
* settings for file system storage.

Every property from *default.environment.properties* could be overridden in *profile* or from a command line during system start.

=== Jagger Profiles ===
Currently existing profiles:
* local - profile for running Jagger in local mode on developer's machine.
* ci-local - profile for running Jagger in local mode on virtual machine.
* ci-distributed - profile for running Jagger in distributed mode on virtual machines.
* ci-report - profile for running Jagger in report generation mode on virtual machine.

Samples of profile choosing for Jagger start: {code}./start.sh profiles/local/environment.properties{code} {code}./start.sh profiles/ci-reporter/environment-reporter.properties{code}

=== Local Mode ===
Local mode is a mode within that whole infrastructure is launched in single JVM.
Local profile location: {code}JAGGER_HOME/jagger/trunk/distribution/target/jagger-distribution-_&RELEASE_TYPE_-full/jagger-distribution-_&RELEASE_TYPE_/profiles/local{code}
That directory contains file *environment.properties* that overrides some properties from *default.environment.properties*.
*
{code}chassis.roles=MASTER,KERNEL,RDB_SERVER,HTTP_COORDINATION_SERVER{code} *chassis.roles* setting value specifies what roles should be launched within one JVM.
*
{code}chassis.coordination.bean=memoryCoordinator{code} means that no external coordinator will be used for communication between MASTER and KERNEL. Coordinator with in-memory implementation will be used for that mode.
*
{code}chassis.log.storage.bean=localFileStorage{code} means that information for aggregation will be stored in local FileSystem.
*
{code}chassis.log.storage.file.workspace=${chassis.workspace}/storage{code} specifies path where information for aggregation should be stored.

=== External RDBMS for Storing Test Results ===
Jagger can store final results in its own embedded database or in external database. The last alternative slightly complicates deployment (you need to deploy and configure standalone RDBMS), but enable you to browse and manage test results at any time using any DB visualization tool.

To make Jagger use external database the next properties should be overridden in profile's *environment.properties* file:
* chassis.storage.rdb.client.driver
* chassis.storage.rdb.client.url
* chassis.storage.rdb.username
* chassis.storage.rdb.password
* chassis.storage.hibernate.dialect

MySQL is a typical choice for external DB. Configuration for MySQL looks as follows:
{code}
chassis.storage.rdb.client.driver=com.mysql.jdbc.Driver
chassis.storage.rdb.client.url=jdbc:mysql://macys-jagger1.vm.griddynamics.net:3306/jaggerdb
chassis.storage.rdb.username=******
chassis.storage.rdb.password=******
chassis.storage.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect
{code}

=== Distributed Mode ===
For extensive workload creation Jagger could be launched on multiple servers.
Next roles are needed for distributed mode:
* one instance with MASTER role
* one instance with COORDINATION_SERVER role
* one or more instances with KERNEL role

Communication between MASTER and KERNELs comes through COORDINATION_SERVER. MASTER doesn't have information about KERNELs that will do workload before its start.
KERNEL has an address of COORDINATION_SERVER (chassis.coordinator.zookeeper.endpoint) in it's config and registers on COORDINATION_SERVER after start. MASTER gets list of available KERNELs from COORDINATION_SERVER and distributes tasks for execution among registered KERNELs after start. Report with execution results available on MASTER after execution finished.

h4. KERNEL Configuration
Typical environment.properties file for KERNEL role
{code}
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
{code}

Typical scenario of launching Jagger in a distributed mode:
* Multiple Jagger instances with KERNEL role (_chassis.roles=KERNEL_) are launched.
** KERNELs wait for COORDINATION_SERVER to register.
** _Optional_ One or more monitoring agents start and wait for COORDINATION_SERVER to register.
** MASTER starts, parses tasks for execution list and waits for COORDINATION_SERVER. After COORDINATION_SERVER started MASTER retrieves list of active KERNELs and monitoring agents.
*** If active KERNELs count < _chassis.conditions.min.kernels.count_ MASTER waits till more KERNELs registered.
*** If monitoring enabled (_chassis.conditions.monitoring.enable=true_) and active agents count < _chassis.conditions.min.agents.count_ MASTER waits till more monitoring agents registered.
** MASTER distributes tasks between active KERNELs.
** After all tasks execution finished MASTER stores data about execution to DB and generates report.

_MASTER and COORDINATION_SERVER could be launched on the same server._

=== Deploy Scripts ===
Shell scripts that currently used for deploy located in *JAGGER_HOME*/trunk/distribution/*.sh

* local mode - deploy_local_mode.sh
* distributed mode - deploy_multiple_kernels.sh
* report only mode - deploy_local_mode_ReportOnly.sh

== Workload Generation ==

To start working with Jagger you have to define configuration, a list of tasks that will be executed one-by-one. Jagger at nutshell is an extensible tool that can execute tasks of different nature.

To be able to execute the task special object called Distributor should be defined is spring configuration. Distributor is responsible for  distributes tasks across the nodes.

One of the tasks shipped with Jagger out of the box is a workload task. WorkloadTask is used to configure workload on a system under test.

Example of workload task that creates workload on http://google.com server is listed below:

{code:xml}
    <bean id="googleHomePageWorkload" class="com.griddynamics.jagger.engine.e1.scenario.WorkloadTask">
        <property name="name" value="google-home-page-workload"/>
        <property name="version" value="1"/>
        <property name="scenarioFactory">
	    <bean class="com.griddynamics.jagger.invoker.QueryPoolScenarioFactory">

		<property name="loadBalancer">
		    <bean class="com.griddynamics.jagger.invoker.SimpleLoadBalancer">

		        <constructor-arg index="0">
				<value type="com.griddynamics.jagger.util.Nothing">INSTANCE</value>
			</constructor>
		        <constructor-arg index="1" value="http://google.com" />
		    </bean>
		</property>
		<property name="invokerClass" value="com.griddynamics.jagger.invoker.http.HttpVisitorInvoker"/>
	    </bean>
	</property>
        <property name="collectors">
            <list>
			<ref bean="durationCollector"/>
	                <ref bean="informationCollector"/>
	    </list>
	</property>
	<property name="clockConfiguration">
		<bean class="com.griddynamics.jagger.engine.e1.scenario.VirtualUsersClockConfiguration">
	        	<property name="tickInterval" value="1000"/>
			<property name="users" value="50"/>
	            </bean>
	</property>
	<property name="terminateStrategyConfiguration">
    		<bean class="com.griddynamics.jagger.engine.e1.scenario.TerminateByDuration">
        		<property name="seconds" value="30"/>
                </bean>
	</property>
    </bean>
{code}

* name and version -- Task is named as "google-home-page-workload" and it's version is "1". Name and version are used for report generation and session comparation
* scenarioFactory -- Defines algorithm of workload. Invocation of google.com page via http protocol is specified. See invokers API.
* collectors -- List of collectors responsible for gathering information during workload. Duration and inforamtion collectors are specified.
* clockConfiguration -- Workload clock configuration. Jagger will simulate 50 virtual users workload.
* terminateStrategyConfiguration -- Termination strategy configuration. Workload will be terminated after 30 seconds.


h4. Invokers and Scenarios

Jagger has a flexible configuration of remote services invocation strategy. Invokers and Scenarios are the core concepts to work with.

Invoker is responsible for invocation of services on SuT with specified query and endpoint. It encapsulates protocol and transport of remote service execution. Jagger allows to invoke rest, soap and hessian services out of the box.

*com.griddynamics.jagger.invoker.http.HttpInvoker* and *com.griddynamics.jagger.invoker.soap.SOAPInvoker* can be simply used for configuartion but
*com.griddynamics.jagger.invoker.hessian.HessianInvoker* is an abstract class and you have to create your own implementation and override *invokeService* method. For example:

{code}
public class SearchProductsInvoker extends HessianInvoker<CatalogService, ProductQueryDTO, ProductIDResultSetDTO> {
    @Override
    protected Class<CatalogService> getClazz() {
        return CatalogService.class;
    }

    @Override
    protected ProductIDResultSetDTO invokeService(CatalogService service, ProductQueryDTO query) {
        try {
            return service.searchProducts(query);
        } catch (DataObjectNotFoundException e) {
            throw Throwables.propagate(e);
        }
    }
}
{code}

Scenario is responsible for interaction with the SuT. It holds state of communicaion and is not thread safe. ScenarioFactory creates scenario instance for each thread during workload task execution. QueryPoolScenarioFactory is default implementation of ScenarioFactory. It allows to perform workload with multiple queries across several endpoints.


Query pool scenario requires load balancer algorithm to be defined. Two load balancers can be used:

* RoundRobinLoadBalancer:

{code}
Encapsulates round robin algorithm. For input: endpoints [e1, e2] and queries [q1, q2, q3] returns (invoker, query) pairs in following order: (e1, q1), (e2, q2), (e1, q3), (e2, q1), (e1, q2), (e2, q3).
{code}

* OneByOneLoadBalancer:

{code}
Schedules queries across endpoints one by one. For input: endpoints [e1, e2] and queries [q1, q2, q3] executes actions in following order: (e1, q1),
(e2, q1), (e1, q2), (e2, q2), (e1, q3), (e2, q3).
{code}

h4. Collectors
Tasks and scenarios in jagger are able to emit events during execution. This events are processed by special objects called Collectors. For workload tasks following collectors are available in with jagger distribution:

* DurationCollector
	 Collects duration of the invocation.

* InformationCollector
	 Collects number of failures and total invocations count.

* ValidationCollector
	Allows to validate responses using custom validator

h4. Clocks

Workload generation strategy is plugable. WorkloadTask distributor uses WorkloadClock to adjust workload strategy. It can be configured using clockConfiguration property. Two clocks are available out of the box:

* com.griddynamics.jagger.engine.e1.scenario.TpsClockConfiguration
	Maintains a certain level of total throughput controlled by feedback from kernel. Total throughput can be specified as an arbitrary function of time.

* com.griddynamics.jagger.engine.e1.scenario.VirtualUsersClockConfiguration
	Allows to specify fixed number of virtual users


h4. Termination Strategies

Workload tasks allows to configure termination strategy. Termination strategy defines workload stop condition. There is two default termination strategies available with jagger distribution:

* TerminateByTotalSampling
	stops when total number of invocations reached the limit

* TerminateByDuration
	performs execution in specified time interval

h4. Session Configuration

1. Define invoker

At kernel side spring configuration file define bean that implements com.griddynamics.jagger.invoker.Invoker interface
{code:xml}
    <bean id="searchProductsInvoker" class="com.griddynamics.jagger.demo.macys.SearchProductsInvoker">
    </bean>
{code}

2. Define scenario factory

In spring configuration file define bean that implements com.griddynamics.jagger.invoker.ScenarioFactory. QueryPoolScenarioFactory can be used.

{code:xml}
    <bean id="searchProductScenario" class="com.griddynamics.jagger.invoker.QueryPoolScenarioFactory">

        <property name="loadBalancer">
            <bean class="com.griddynamics.jagger.invoker.RoundRobinLoadBalancer">

                <constructor-arg>
                    <bean class="com.griddynamics.jagger.demo.macys.SearchProductsQueryPool">
                    </bean>
                </constructor-arg>
                <constructor-arg>
                    <list>
                        <value>http://172.16.72.19:8080/sdp/services/CatalogService/v1</value>
                    </list>
                </constructor-arg>
            </bean>
        </property>
        <property name="invokerClass" ref="com.griddynamics.jagger.demo.macys.SearchProductsInvoker"/>
    </bean>
{code}

3. Define workload task

In spring configuration define instance of class com.griddynamics.jagger.engine.e1.scenario.WorkloadTask. Define workload clock configuration and termination strategy.

{code:xml}
    <bean id="searchProducts" class="com.griddynamics.jagger.engine.e1.scenario.WorkloadTask">
        <property name="name" value="search-products"/>
        <property name="version" value="1" />
        <property name="scenarioFactory" ref="searchProductScenario" />
        <property name="clockConfiguration">
            <bean class="com.griddynamics.jagger.engine.e1.scenario.VirtualUsersClockConfiguration">
                <property name="tickInterval" value="1000"/>
                <property name="users" value="10"/>
            </bean>
        </property>
        <property name="terminateStrategyConfiguration">
            <bean class="com.griddynamics.jagger.engine.e1.scenario.TerminateByDuration">
                <property name="seconds" value="180"/>
            </bean>
        </property>
    </bean>
{code}

4. Define configuration

In spring configuration define instance of class com.griddynamics.jagger.master.configuration.Configuration and specify list of tasks. com.griddynamics.jagger.master.CompositeTask can be used to define parallel task execution.

{code:xml}
	<bean id="configuration"
		class="com.griddynamics.jagger.master.configuration.Configuration">
	        <property name="tasks">
			<list>
				<ref id="searchProducts"/>
			</list>
		</property>
	</bean>
{code}

== Monitoring Capabilities ==
Monitoring agent is functionality that allows to
* gather information about available system resources
** CPU
** Memory
** Network
* gather information about testing system via JMX
** Heap memory and non heap memory
** Minor and major GC runs.

Monitoring agent codebase {code}*JAGGER_HOME*/trunk/monitoring/agent/{code}
Current implementation uses Sigar (http://www.hyperic.com/products/sigar) for system resources monitoring and uses javax.management.MBeanServerConnection for information about System Under Test (_SUT_) gathering.

=== Monitoring agent life-cycle. ===
# Monitoring agent is launched on the same server with _SUT_.
# Pinging _cometd_ (http://cometd.org/) COORDINATION_SERVER implementation {code}chassis.coordination.cometd.url{code}
## Registers on COORDINATION_SERVER after it's available.
# Receives Start command from COORDINATION_SERVER.
# Processes received through COORDINATION_SERVER commands and sends responses.
# Receives Stop command from COORDINATION_SERVER.
# goto 2)

=== Monitoring configuration ===
Agent(s) will register on COORDINATION_SERVER if agent(s) started on _SUT_ server.
To make MASTER wait for agent(s) set properties in corresponding environment.properties
{code}
chassis.conditions.monitoring.enable=true
chassis.conditions.min.agents.count=2
{code}
Polling interval (how often KERNEL sends commands to monitoring agent) could be configured with property
{code}chassis.monitoring.pollinginterval{code}
Default value (value defined in default.environment.properties) is 100 milliseconds.

h4. Sigar configuration.
Sigar doesn't need any configuration. It analyzes whole localhost resources (irrespective how many processes except _SUT_ are launched there).
h4. JMX monitoring configuration.
To enable _SUT_ monitoring via JMX {code}jmx.enabled{code} should be set in *true* and opened port (ports) added to {code}jmx.ports{code} in *agent.properties*.
h5. Open jmx port during _SUT_ start.
Add properties to application server start script.
{code}-Dcom.sun.management.jmxremote.port=9870 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false{code}

=== Monitoring agent start ===
Monitoring agent could be launched using maven:
{code}mvn -f JAGGER_HOME/trunk/monitoring/agent/pom.xml clean install -e -Prun{code}
Or from command line:
{code}java -classpath "./modules/chassis/*:./modules/diagnostics/*:./lib/*:./configuration/boot/" -Djava.library.path=./lib/native com.griddynamics.jagger.agent.AgentStarter{code}

=== Monitoring task configuration ===
Monitoring can used as standalone task or as attendant to workload.

To run monitoring as a standalone task you have to specify the MonitoringTask in a configuration.

{code}
                <bean id="monitoring" class="com.griddynamics.jagger.monitoring.MonitoringTask">
                    <property name="name" value="Monitoring" />
                    <property name="terminationStrategy">
                        <bean class="com.griddynamics.jagger.monitoring.TerminateMonitoringByDuration">
                            <property name="seconds" value="180"/>
                        </bean>
                    </property>
                </bean>
{code}

To use monitoring as an attendant to workload task you have to use CompositeTask. Children of composite task will be executed in parallel.

Here is a sample composite configuration:

{code}
    <bean id="composite" class="com.griddynamics.jagger.master.CompositeTask">
        <property name="leading">
            <bean>
    		...
		Some workload configuration
		...
            </bean>
        </property>

        <property name="attendant">
            <list>
                <bean class="com.griddynamics.jagger.monitoring.MonitoringTask">
                    <property name="name" value="Monitoring"/>
                    <property name="terminationStrategy">
                        <bean class="com.griddynamics.jagger.monitoring.InfiniteDuration"/>
                    </property>

                </bean>
            </list>
        </property>

    </bean>

{code}

Not that execution of the task will be completed when all leading tasks are done, attendant tasks will be forced to shut down so you can specify InfiniteDuration as a termination strategy.

To be able to view monitoring reporting monitoringAggregator have to added to configuration task execution listeners list:

{code}
    <bean id="configuration"
          class="com.griddynamics.jagger.master.configuration.Configuration" abstract="true">
        <property name="sessionExecutionListeners">
            <list>
                ...
                listeners list
                ...
            </list>
        </property>
        <property name="taskExecutionListeners">
            <list>
                ...
                other listeners
                ...
                <ref bean="monitoringAggregator"/>
            </list>
        </property>
    </bean>

{code}

== Profiling Capabilities ==
Profiling collects information about methods execution on _SUT_ via JMX. To enable profiling use *jmx.enabled*.
Profiled methods list could be configured in {code}JAGGER_HOME/trunk/monitoring/agent/src/main/resources/spring/diagnostics.conf.xml{code} bean name: *samplingProfiler*.

=== Jagger Diagnostics as a Component ===
One can use Jagger Diagnostics as a an independent profiling library. Jagger R1 provides sampling CPU profiler that works via JMX and able to collect statistics about methods invocation and detect hot spots. See [JavaDocs|http://ci.macys.griddynamics.net/view/Jagger/job/Jagger4Giants-smoke-Distribution/ws/diagnostics/target/apidocs/index.html] for more information.

== Reporting ==
After tests execution Jagger generates report. Reports could be generated in pdf(recommended) and html formats.
Output format could be set using properties:
{code}
chassis.master.reporting.report.format=PDF
chassis.master.reporting.report.file.name=report.pdf
{code}

=== Report sections description ===
* Session summary
** Session id. Unique identifier that could be used for session comparison.
** Session's start and end time
** Session's duration
** Number of tasks
** Number of tasks failures
** Number of kernels that executed tasks.
* Session comparison. That section compares current section with {code}chassis.engine.e1.reporting.session.comparison.baseline.session.id{code}. _Note: only tests with same termination strategy could be compared._ If {code}chassis.engine.e1.reporting.session.comparison.baseline.session.id=#IDENTITY{code} or isn't present in environment.properties than session comparison section is skipped.
* _Section status_ section is a summary of executed tests statuses. If one or more tests have failed invocations that section will have "fail indication".
* _Tests summary_ table contains information about tests execution
** _Scenario name_
** _Clock_ - count of threads in what test was executed.
** _Throughput (TPS)_ - number of executions per second.
** _Details_ section
*** _Version_ - manually edited field for tasks that tells if tests could be compared.
*** _Samples_ - number of times test was executed.
*** _Termination strategy_ - indicates what termination strategy was used for test (time or samples count).
*** _Duration_ - tests duration
*** _Average Latency(sec)_ - average invocation duration
*** _StdDev Latency (sec)_ - latency's deviation
*** _Number of failures_
*** _Success Rate_ - successInvocationsCount/totalInvocationsCount
* _Scalability Plots_ - section contains throughput/thread count, latency/thread count plots.
* _Test Details_ - contains more detailed plots of throughput/time, latency/time, total system resources utilization (CPU, memory, TCP connections, TCP traffic, GC runs), system resources utilization by _SUT_ (memory, GC runs), profiler results (only top methods traces are in the report).

=== Decision makers ===
For specifying rules for session comparison and session status treating
{code}
com.griddynamics.jagger.engine.e1.reporting.DefaultSessionComparisonDecisionMaker
com.griddynamics.jagger.engine.e1.reporting.DefaultSessionStatusDecisionMaker
{code}
could be used. If default strategy and strategy that could be achieved by spring configuration editing
{code}
    <bean id="sessionComparisonDecisionMaker"
          class="com.griddynamics.jagger.engine.e1.reporting.DefaultSessionComparisonDecisionMaker">
        <property name="warningDeviationThreshold"
                  value="${chassis.engine.e1.reporting.session.comparison.decision.maker.warning.deviation.threshold}"/>
        <property name="fatalDeviationThreshold"
                  value="${chassis.engine.e1.reporting.session.comparison.decision.maker.fatal.deviation.threshold}"/>
        <property name="description"
                  value="Status is based on throughput. Session status is a status of the worst test."/>
    </bean>

    <bean id="sessionStatusDecisionMaker"
          class="com.griddynamics.jagger.engine.e1.reporting.DefaultSessionStatusDecisionMaker">
        <property name="description"
                  value="Status is based on success rate. Session status is a status of the worst test."/>
    </bean>

{code}
is not enough {code}com.griddynamics.jagger.engine.e1.reporting.DecisionMaker{code} should be implemented.

=== Configuring plots list ===
It's possible to configure plots list that should be present in final report. For more information see {code}JAGGER_HOME/trunk/chassis/configuration/configuration/reporter/monitoring.reporting.conf.xml{code}
Bean name is *monitoringPlotGroups*

== Database schema. ==
Two types of tables are present in schema.
* _KeyValue_ table represents key-value storage and holds intermediate information to be aggregated after test execution finished.
It currently stored in common DB (H2 in local mode and MySQL in distributed mode) but could be easily moved to some key-value implementation in case of necessity.
* All other tables store aggregated summary for reports generation. That information could be used for report building and sessions comparison. That tables could be divided by mission.
** _TaskData_ - used for task description (workload, composites are also tasks).
** _WorkloadData_, _WorkloadTaskData_, _WorkloadDetails_ - used for storing aggregated info about Workload for report.
** _Percentile_, _TimeLatencyPercentile_, _TimeInvocationStatistics_, _WorkloadProcessDescriptiveStatistics_, _WorkloadProcessLatencyPercentile_. - used for percentiles summary calculation and throughput/latency plots drawing.
** _ProfilingSuT_, _MonitoringStatistics_ - monitoring summary.
** _Session_, _SessionData_ - session summary.
** _ValidationResultEntity_ - validation results summary.

== Known pitfalls. ==
* Throughput and latency plots could have ZERO points at the same time. That means Jagger hasn't done any request to SuT (system under test) in that period.
* Jagger test could increase SuT load many times. Test configuration contains test that increase CPU load average to (26.66, 13.92, 6.46). Under that load SuT couldn't return
monitoring and profiling information correctly. That is why some monitoring and profiling plots could be missed in resulting report.

== Architecture and Design ==
You can find information about Jagger architecture and design in [Jagger R1 White Paper|Home^jagger-r1-white-paper.pdf]