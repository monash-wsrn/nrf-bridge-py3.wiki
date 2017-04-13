# Network initialization
* Discover the eBugs by calling **assign_addresses()**, which leads to:
   * forgetting old (stale) addresses if there are any stored
   * sending a broadcast packet (\xb0 or \xb1)
   * receiving from eBugs their 64-bit long PseudoID (master PSoC) (done by the function neighbour_discovery() **check this** XXXX
   * assigning a 1-byte long unsigned integer session address to each eBug by set_unicast_address(PseudoID, integer)
   * sending a "dummy" packet to see whether the address assignment worked
* Now the eBug network is ready for operation

# Communicating with an eBug

In order to send a command to a specific eBug, you first need to say explicitly to which robot you want to talk with. This can be done by calling **set_TX_address(eBug_addr)**, where eBug_addr is the 1-byte session address assigned to the eBug we want to talk to. Then every packet sent with the function **send_packet(packet)** or every other similar functions will be processed by this eBug and ignored by the others.

# Example python code
```python
from nrf import bridge
nrf = bridge()
nrf.assign_addresses // Discover eBugs and assign them 1-byte unique session addresses
```
