#This is a wiki for assignment 1 in CS738
##Weekly Progress
##Week 1 (, 2020)
* 
## Week 2 (, 2020)
* removed ns-3-dev from docker and cloned ns-3-dev from [here](https://github.com/apoorvabhargava/ns-3-dev)
* built TCP Scalable both in linux and ns-3 and got the following graph.
![graph before making any changes](https://github.com/manvitha-t/TICN/blob/master/CwndA_old.png)
* Analysing the above graph we were unclear with the reduction factor. In linux and ns-3, when the first packet got lost cwnd went down from 413 to 200 instead of (413*0.875) 375. Then we realised that that time is being spent in recovery phase to get the ACK of retransmitted packet.
* We looked into TCP Scalable code to know that there is no slow start class. We later found it in tcp-congestion-ops.cc. We searched for the class which made calls to congestion avoidance, ssthresh in tcp-scalable.cc and slow start in tcp-congestion-ops.cc and found out that the calls are coming from tcp-scoket-base.cc.
* We analyzed logs for tcp-socket-base.cc and came to know that there is a timeout. We looked into tcp-socket-base.cc to see where ACK-timer is being set. We increased Ack-timer=Ack-timer*100 and got the following graph.

* In tcp-socket-base.cc in ProcessAck function we changed the line if(m_isFirstPartialAck) to if(m_isFirstPartialAck&&m_tcb->congState==TcpSocketState::CA_LOSS). This resulted in a graph close to the graph shown above. So we dropped the change Ack-timer=Ack-timer*100.
