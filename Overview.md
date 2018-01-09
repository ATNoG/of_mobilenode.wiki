OpenFlow within the Mobile Node (OFMN) is an open-source project that implements flow-based mobility on the end-nodes through OpenFlow-based tools.

OFMN does not modify the source code of such OpenFlow agents. Instead, OFMN exploits specific configurations of the OvS and POX, in order to enable the OpenFlow control path to be extended all the way to mobile user (i.e., MN).

As such, instead of presenting how to install the software we will rather present the required configuration to reproduce an experience.

# Required Software
OFMN aims to implement flow-based mobility on the end-nodes via the OpenFlow protocol. For that, OFMN uses the OpenFlow agents Open vSwitch (OvS) on the end-nodes (mobile wireless nodes inclusive) and POX OpenFlow controller for flow managing.

* [Open vSwitch (OvS)] (https://github.com/openvswitch/ovs)
* [Pox Controller] (https://github.com/noxrepo/pox)
