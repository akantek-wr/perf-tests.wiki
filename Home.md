Welcome to the perf-tests wiki!

This version contains some improvements:

1. UDP tests are also executed with packet size (it was fixed to the maximum packet, 1460B)
2. Kubernetes service also adds a TCP port for the data plane (it was only creating a port for the control plane)
3. Added a scalability test
* > xxxx