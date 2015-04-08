### Minimum Kafka system test setup 
* a little set of scripts and tools in kafka repo
* basic reporting and log gathering
* a few mvp tests implemented
* documentation on the wiki
* concrete outlines of other tests we plan to implement

One barrier - vagrant is very useful, but also slow and brittle in the sense that it’s easy for vagrant tools to lose track of state when various errors occur - just slows down iteration

options to help with this - packer to reduce initial provision time?
docker cluster?

### Ducktape - user experience

#### Command-line interface

Command | Effect
--------|--------
`ducktape --version` | display current version
`ducktape <test_location>` | Discover and run tests. `<test_location>` can be a directory, a python module, a test class, or a method in a class
`ducktape ./muckrake/tests` |  discover and run all tests in muckrake/tests
`ducktape muckrake/tests/everything_runs_test.py` | run all tests in everything_runs_test.py
`ducktape muckrake/tests/everything_runs_test.py::TestClass` |  run tests in `TestClass`
`ducktape muckrake/tests/everything_runs_test.py::TestClass.test_method` | run `test_method`
`ducktape muckrake/tests/everything_runs_test.py::TestClass.test_method --count <N>` | run test_method N times. Should be able to parallelize this and run a bunch of the same test simultaneously

Signal catching
Ctrl-c should be caught and handled gracefully - end tests when possible, do cleanup etc

Output
ducktape outputs results to a top level directory <test_id>_results, and aliases the directory latest_results to this directory



<test_id>_results
summary - top level summary - indicates single aggregate PASS/FAIL and all individual PASS/FAIL results. Each entry gives enough information to easily 
<test_class> 
<test_method> (e.g. test_thing) or <test_method>__<param> (e.g. test_thing__1) The second form is used for parametrized tests
metadata - e.g. parameters present in parametrized case, a simple file with parameter values (might be more complex than a simple count)
summary - PASS/FAIL 
test_logs - log(s) from logic in test driver go here
log.info
log.debug
service_logs
<service_name>[__<num>]/<instance_id>  - e.g. kafka_service__1/3 - means 1st kafka service in test on
metadata

Questions:
What do performance stats look like in this scheme?

Can a service be expanded dynamically? Using logical designator for a node in a service is tricky if nodes can be added and removed

When do we grab full logs and when not?

What about gathering cpu, heapsize etc. on machines? naarad provides a way to snapshot this

First milestone - when is the code self testable? ;)


Developer stuff

Concepts
Broadly there are two tasks - cluster management and test running

TestId - each run of ducktape is assigned a unique id which is used in part as a way to group test results together
TestSuite - a logical grouping of tests - this concept isn’t formalized as a class, but tests that are grouped together in the same class will be grouped together in reports
TestCase - this is a concept, not a class - refers to a ‘single test thing’ (need a better word for smallest atomic test unit)
Cluster, Node, Service


Test run control 
What do we need out of test running?
run one, run a subset of tests, discover tests
automation
parallelization across many machines - allocate machines to tests when available
parametrizable tests


Test discovery
what is a test?
a test is a test method in a test class
a test class is a leafy subclass of ‘Test’ in a module that looks like a test
a test method is a method in a test class that looks like a test
a test class can have multiple test methods - these will be grouped together

Parametrize test
decorators? Want an easy way to run a given test multiple times with different configurations (from files, dynamically generated etc)


Collection/summary
summary/reporting, performance stats
machine stats during run (naarad style - cpu usage, heap, etc)
log collection
regression checks


Cluster management

Cluster stuff
kill, bounce, individual nodes
multiple service instances (e.g. two kafka clusters)
individual nodes in the same logical service can have different binary versions
can change 

services

configuration
jinja2??
Basic templates are easy: http://jinja.pocoo.org/docs/dev/intro/#basic-api-usage, if you use something like template.render(self.__dict__) from within a test you can just use any member fields on the Test when rendering the template.
We could use their Loader infrastructure to standardize test asset layouts http://jinja.pocoo.org/docs/dev/api/#loaders Can probably support pulling from multiple sources so, e.g., templates can be located with services, not just tests, which further encourages reuse without having to embed templates directly into tests/services
Jinja2 is a very commonly used templating engine within the Python community and is more than flexible enough for our needs. We could consider other options, but I think this is a pretty minor decision



Will want eventually
chaos-monkey-like functionality
network control (simulate partitions, latency, dropped packets)






