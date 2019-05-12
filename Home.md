## Results for Alignment of ns-3 TCP New Reno with Linux Reno using DCE

**Following topology was used for the validation:**

![](images/dumbbell.png)


**Configuration:**

|  Parameter                                     |  Value                              |
| ---------------------------------------------- | ----------------------------------- |
| Application                                    | Bulk Send (Unlimited Traffic)       |
| Transport Protocol                             | TCP New Reno                        |
| Queue Disc                                     | FIFO                                |
| Packet Size                                    | 524 bytes payload (578 bytes total) |
| Simulation Time                                | 10 to 300 seconds                   |
| Buffer Capacity (On outgoing link of Router 1) | 100 packets
| SACK                                           | On                                  |
| Window Scaling                                 | On                                  |
| FACK (For Linux stack)                         | Off                                 |
| DSACK (For Linux stack)                        | Off                                 |
| BQL                                            | Enabled                             |
| Delay Ack Count                                | 1                                   |
| Initial Congestion Window                      | 10                                  |
| Receive Buffer Size (For ns-3 stack)           | 1MB                                 |
| Send Buffer Size (For ns-3 stack)              | 1MB                                 |


**Graphs (Before Alignment of Slow Start and AIMD phase)**

**Congestion Window Plot for Sender:**

![](images/CwndA-before.png)


**Queue Length Plot for Outgoing Link of Router 1:**

![](images/queueSize-before.png)

**Graphs (After Alignment of Slow Start and AIMD phase)**

**Congestion Window Plot for Sender:**

![](images/CwndA-after.png)


**Queue Length Plot for Outgoing Link of Router 1:**

![](images/queueSize-after.png)
