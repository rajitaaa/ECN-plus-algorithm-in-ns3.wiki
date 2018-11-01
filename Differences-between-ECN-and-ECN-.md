## **Drawbacks of ECN **
Absence of ECN indications in TCP control packets can dramatically hinder system performance. Applying ECN to TCP
SYN ACK packets can significantly improve system performance without introducing any novel security or stability side-effects.

## **ECN+**
The main difference between ECN and ECN+ is that ECN+ allows endpoints to set the ECT bit in the IP headers of
TCP SYN or SYN ACK packets. That would enable ECN-based AQM schemes at routers to mark TCP control packets.