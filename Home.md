Welcome to the network/benchmarks/netperf extended tests wiki!

Code available on extended_tests branch

This version contains some improvements:

1. UDP tests are also executed with packet size (it was fixed to the maximum packet, 1460B)
2. Kubernetes service also adds a TCP port for the netperf tool dataplane (it was only creating a port for the control plane)
3. Added a scalability test
> * the pods netperf-w1, netperf-w2, and netperf-w3 are grouped 
> * it is possible to launch many groups
> * each test flow is started in parallel on each group
4. Added more test control parameters:
> * cooldown int : test cooldown time between test steps (default 10)
> * duration int : iperf3 test duration (in seconds) (default 10)
> * groups int :	how many groups of {w1, w2, w3} the test must launch (for scalability tests) (default 1)
> * proto string : select iperf test protocol (all, tcp, sctp or udp) (default "all")
> * sctprate string :Tx rate (in Mbps) to be applied on iperf SCTP test for each of the 5 test flows, up to five comma separated values (e.g. 23,45,23,67,78) 
> * step int: MSS step size (in bytes) (default 64)
> * tcprate string : Tx rates (in Mbps) to be applied on iperf for each of the 5 test flow, up to five comma separated values (e.g. 23,45,23,67,78) 
> * tool string : select test tool (all, iperf or netperf) (default "all")
> * udprate string : Tx rate (in Mbps) to be applied on iperf UDP test for each of the 4 test flows, up to four comma separated values (e.g. 23,45,23,67) 


The orchestrator:
* first waits for all pods to announce themselves
* then sleeps for (number of groups * 3 pods + 5 seconds) to have all requesting worker pods locked on the RPC queue, to help synchronization
* finally starts replying to the job requests, starting in parallel between groups

For example, the log below (collected on the orchestrator) show the operation of a test in parallel for 3 groups

    controller-0:/home/sysadmin# kubectl -n netperf logs -f netperf-orch-vf8kj 
    Running as orchestrator ...
    Number of groups :  3
    2021/11/03 09:29:17 log state false
    2021/11/03 09:29:17 ====>>> init testcases testGroups=3
    2021/11/03 09:29:17 ====>>> init testcases len=3
    [Nov  3 09:29:21.051] got 1/9 pods announced
    [Nov  3 09:29:24.036] got 2/9 pods announced
    ...
    [Nov  3 09:29:42.520] got 8/9 pods announced
    [Nov  3 09:29:45.030] got 9/9 pods announced
    [Nov  3 09:29:45.064] sleep for 14 seconds to have all pods locked waiting for a response, to help test syncing
    finished sleep for 14
    [Nov  3 09:29:59.078] Requesting jobrun '1 iperf TCP. Same VM using Pod IP' from g001-netperf-w1 to g001-netperf-w2 for MSS 96
    [Nov  3 09:29:59.079] Requesting jobrun '1 iperf TCP. Same VM using Pod IP' from g000-netperf-w1 to g000-netperf-w2 for MSS 96
    [Nov  3 09:29:59.087] Requesting jobrun '1 iperf TCP. Same VM using Pod IP' from g002-netperf-w1 to g002-netperf-w2 for MSS 96
    Nov  3 09:30:09.177  GROUP= 000 Jobdone from worker g000-netperf-w1 Bandwidth was 13796 Mbits/sec. CPU usage sender was 15.7 %. CPU usage receiver was 5.1 %.
    Nov  3 09:30:09.184  GROUP= 002 Jobdone from worker g002-netperf-w1 Bandwidth was 13290 Mbits/sec. CPU usage sender was 15.0 %. CPU usage receiver was 8.3 %.
    Nov  3 09:30:09.225  GROUP= 001 Jobdone from worker g001-netperf-w1 Bandwidth was 13198 Mbits/sec. CPU usage sender was 15.3 %. CPU usage receiver was 6.0 %.
    [Nov  3 09:30:19.194] Requesting jobrun '1 iperf TCP. Same VM using Pod IP' from g000-netperf-w1 to g000-netperf-w2 for MSS 608
    [Nov  3 09:30:19.196] Requesting jobrun '1 iperf TCP. Same VM using Pod IP' from g002-netperf-w1 to g002-netperf-w2 for MSS 608
    [Nov  3 09:30:19.238] Requesting jobrun '1 iperf TCP. Same VM using Pod IP' from g001-netperf-w1 to g001-netperf-w2 for MSS 608
    Nov  3 09:30:29.262  GROUP= 000 Jobdone from worker g000-netperf-w1 Bandwidth was 13831 Mbits/sec. CPU usage sender was 14.9 %. CPU usage receiver was 11.0 %.
    Nov  3 09:30:29.278  GROUP= 002 Jobdone from worker g002-netperf-w1 Bandwidth was 15179 Mbits/sec. CPU usage sender was 16.2 %. CPU usage receiver was 11.9 %.
    Nov  3 09:30:29.290  GROUP= 001 Jobdone from worker g001-netperf-w1 Bandwidth was 15082 Mbits/sec. CPU usage sender was 15.7 %. CPU usage receiver was 11.8 %.


Improvements to be added later:
> * measure latency
> * find a better way to enforce pod synchronization

