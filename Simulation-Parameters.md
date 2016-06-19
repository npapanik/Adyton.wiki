**Syntax**

```
$ ./Adyton -TRACE <contact trace> -RT <routing protocol> 
           -CC <congestion control mechanism> -SP <scheduling policy> 
           -DP <dropping policy> -DM <deletion mechanism> 
           -OUTPUT <output type> -TRAFFIC_TYPE <traffic type> 
           -TRAFFIC_LOAD <number of packets> -TTL <time to live> 
           -BUFFER <buffer size> -REP <replication number> 
           -SPLIT <number of pieces> -SEED <seed number> 
           -PROFILE <text file> -RES_DIR <results directory> 
           -TRC_DIR <trace directory> -BATCH <batch mode>
```
The default values for all parameters are listed [here](#default)

**List of available options**
* [-TRACE](#contact_trace)
* [-RT](#routing)
* [-CC](#cc)
* [-SP](#sp)
* [-DP](#dp)
* [-DM](#dm)
* [-OUTPUT](#output)
* [-TRAFFIC_TYPE](#tr_type)
* [-TRAFFIC_LOAD](#tr_load)
* [-TTL](#ttl)
* [-BUFFER](#buffer)
* [-REP](#rep)
* [-SPLIT](#split)
* [-SEED](#seed)
* [-PROFILE](#profile)
* [-RES_DIR](#res_dir)
* [-TRC_DIR](#trc_dir)
* [-BATCH](#batch)

```<contact trace>``` options <a name="contact_trace"></a>:

| Contact Trace              | Arithmetic Value | String Value       |
| -------------              | ---------------- | ------------       |
| Milan PMTR                 | 1                | MILAN              |
| MIT Reality Mining         | 2                | REALITY            |
| Intel                      | 3                | INTEL              |
| Haggle-Cam                 | 4                | HAGGLE-CAM         |
| INFOCOM 2005               | 5                | INFOCOM-2005       |
| INFOCOM 2006               | 6                | INFOCOM-2006       |
| INFOCOM 2006 (Short Range) | 7                | INFOCOM-2006-SR    |
| SASSY                      | 8                | SASSY              |
| SIGCOMM 2009               | 9                | SIGCOMM-2009       |
| Cambridge                  | 10               | CAMBRIDGE          |
| Cambridge Students         | 11               | CAMBRIDGE-STUDENTS |
| RollerNet                  | 12               | ROLLERNET          |
| Nodobo                     | 13               | NODOBO             |
| UCSD                       | 14               | UCSD               |
| UCSD (3 Weeks)             | 15               | UCSD-3-WEEKS       |
| Cabspotting                | 16               | CABS               |
| Cabspotting (2 Days)       | 17               | CABS-2-DAYS        |
| Lyon Primary School        | 18               | LYON               |
| Stanford High School       | 19               | STANFORD           |
| DieselNet                  | 20               | DIESELNET          |
| Dartmouth                  | 21               | DARTMOUTH          |
| Dartmouth (2 Weeks)        | 22               | DARTMOUTH-2-WEEKS  |
| Debugging                  | 23               | DEBUG              |


**From v1.0.1, Adyton supports user-defined traces. More information can be found [here](https://github.com/npapanik/Adyton/wiki/The-%22ady%22-format).**

```<routing protocol>``` options <a name="routing"></a>:

| Routing Protocol                  | Arithmetic Value | String Value |
| ----------------                  | ---------------- | ------------ |
| Direct Delivery                   | 1                | DIRECT       |
| Epidemic Routing                  | 2                | EPIDEMIC     |
| PRoPHET                           | 3                | PROPHET      |
| SimBet                            | 4                | SIMBET       |
| SimBetTS                          | 5                | SIMBETTS     |
| Bubble Rap                        | 6                | BUBBLE       |
| Spray and Wait                    | 7                | SNW          |
| LSF Spray and Wait                | 8                | LSF-SNW      |
| MSF Spray and Wait                | 9                | MSF-SNW      |
| PRoPHET Spray and Wait            | 10               | PROPHET-SNW  |
| LSF Spray and Focus               | 11               | LSF-SNF      |
| Compare and Forward               | 12               | CNF          |
| Compare and Replicate             | 13               | CNR          |
| Encounter-Based Routing           | 14               | EBR          |
| Delegation Forwarding             | 15               | DF           |
| Coordinated Delegation Forwarding | 16               | COORD        |
| Optimal Routing                   | 17               | OPTIMAL      |

```<congestion control mechanism>``` options <a name="cc"></a>: 

| Congestion Control Mechanism | Arithmetic Value | String Value   |
| ---------------------------- | ---------------- | ------------   |
| None                         | 1                | NONE           |
| Avoid Overflow               | 2                | AVOID-OVERFLOW |
| ACC                          | 3                | ACC            |
| FairRoute                    | 4                | FR             |
| BSA                          | 5                | BSA            |
| CACC                         | 6                | CACC           |
| CCAF                         | 7                | CCAF           |

```<scheduling policy>``` options <a name="sp"></a>:

| Scheduling Policy | Arithmetic Value | String Value |
| ----------------- | ---------------- | ------------ |
| FIFO              | 1                | FIFO         |
| LIFO              | 2                | LIFO         |
| GRTRMax           | 3                | GRTRMAX      |
| GRTRSort          | 4                | GRTRSORT     |
| HNUV              | 5                | HNUV         |

```<dropping policy>``` options <a name="dp"></a>:

| Dropping Policy                      | Arithmetic Value | String Value |
| ---------------                      | ---------------- | ------------ |
| Drop Front                           | 1                | DF           |
| Drop Tail                            | 2                | DT           |
| Drop Oldest                          | 3                | DO           |
| Drop Youngest                        | 4                | DY           |
| Drop Front - Avoid Source Packets    | 5                | DF-ASP       |
| Drop Tail - Avoid Source Packets     | 6                | DT-ASP       |
| Drop Oldest - Avoid Source Packets   | 7                | SO-ASP       |
| Drop Youngest - Avoid Source Packets | 8                | DY-ASP       |

```<deletion mechanism>``` options <a name="dm"></a>:

| Deletion Mechanism               | Arithmetic Value | String Value  |
| ------------------               | ---------------- | ------------  |
| Just TTL                         | 1                | JUST-TTL      |
| No Duplicates - Delete Replicas  | 2                | NO-DUPS       |
| No Duplicates - Keep Replicating | 3                | KEEP-REP      |
| Vaccine                          | 4                | VACCINE       |
| Cataclysm                        | 5                | CATACLYSM     |

```<output type>``` options <a name="output"></a>:

| Output Type | Arithmetic Value | String Value |
| ----------- | ---------------- | ------------ |
| Type 1      | 1                | T1           |
| Type 2      | 2                | T2           |
| Type 3      | 3                | T3           |
| Type 4      | 4                | T4           |
| Type 5      | 5                | T5           |

```<traffic type>``` options <a name="tr_type"></a>:

| Traffic Type | Arithmetic Value | String Value |
| ------------ | ---------------- | ------------ |
| Uniform      | 1                | UNIFORM      |
| Burst        | 2                | BURST        |
| Sample       | 3                | SAMPLE       |
| Predefined   | 4                | PREDEFINED   |

```<number of packets>``` <a name="tr_load"></a> is the number of packets that will be created.

```<time to live>``` <a name="ttl"></a> is defined as a timeout value, which specifies when a packet is no longer useful and should be deleted (if <time to live> is equal to 0, the TTL value will be infinite).

```<buffer size>``` <a name="buffer"></a> is defined as the maximum number of packets that each node can store (if <buffer size> is equal to 0, infinite buffers will be used).

```<replication number>``` <a name="rep"></a> is the replicas of each original packet (used only for multi-copy protocols).

```<number of pieces>``` <a name="split"></a> is the number of pieces to split the contact trace file, before uploading to memory.

```<seed number>``` <a name="seed"></a> is used by the pseudo-random number generator algorithm.

```<text file>``` <a name="profile"></a> is the name of a text file with additional parameter arguments.

```<results directory>``` <a name="res_dir"></a> is the name of the directory that will store the results of the simulation.

```<trace directory>``` <a name="trc_dir"></a> is the name of the directory that stores the contact trace files.

```<batch mode>``` <a name="batch"></a> options:
* ON = the results will not be printed
* OFF = all the results will be printed


**Default Settings**<a name="default"></a>

* ```<contact trace>``` = MILAN
* ```<routing protocol>``` = DIRECT
* ```<congestion control mechanism>``` = NONE
* ```<scheduling policy>``` = FIFO
* ```<dropping policy>``` = DF
* ```<deletion mechanism>``` = JUST-TTL
* ```<output type>``` = Τ1
* ```<traffic type>``` = UNIFORM
* ```<number of packets>``` = 10000
* ```<time to live>``` = 0
* ```<buffer size>``` = 0
* ```<replication number>``` = 1
* ```<number of pieces>``` = 100
* ```<seed number>``` = time(NULL)
* ```<text file>``` = ""
* ```<results directory>``` = "../res/"
* ```<trace directory>``` = "../trc/"
* ```<batch mode>``` = OFF