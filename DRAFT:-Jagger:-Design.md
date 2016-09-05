## Content
* Structure
* Test flow
* Nodes communication
* Data processing flow
* Monitoring collecting

## Structure

On the picture below you can find simplified jagger structure.

![simplified-jagger-structure](http://gdurl.com/1QAH)

Jagger consists of 3 main components:
* **Master**
  * Read test configuration.
  * Distribute test execution between **Kernels**. _(Dedicated role COORDINATOR that controls communication between *Master* and *Kernel*)_
  * Aggregate and store test metrics into the database. _(Dedicated role RDB_SERVER exists)_.
  * Generate test report after test execution. _(Dedicated role REPORTER exists)_.
* **Kernel**
  * Create workload on the system under test(SUT).
* **Agent**
  * Collect system metrics on the system under test.

## Test flow

![main test flow](http://gdurl.com/XRak)



