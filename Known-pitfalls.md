# Known pitfalls

* Throughput and latency plots could have ZERO points at the same time. That means Jagger hasn't done any request to SuT (system under test) in that period.
* Jagger test could increase SuT load many times. Test configuration contains test that increase CPU load average to (26.66, 13.92, 6.46). Under that load SuT couldn't return
monitoring and profiling information correctly. That is why some monitoring and profiling plots could be missed in resulting report.
