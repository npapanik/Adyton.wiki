##Introduction

Every routing protocol in Adyton consists of two files ('.h', '.cc') which reside inside directory "src/routing". In order to implement a new routing protocol, the first thing is to create these two files. Each protocol in Adyton consists of a class that inherits the Routing class ("/src/routing/Routing.h", "/src/routing/Routing.cc). The header file '.h' contains the class declaration, while the '.cc' file contains the source code that implements all protocol's functions.   

The methods implemented inside the '.cc' file should handle both incoming and outgoing packets. The following list contains the fundamental methods that each protocol should implement. Most of them are inherited from the Routing class and can be either virtual or not.

* [void NewContact(double CTime, int NID)](#newContact)
* [void Contact(double CTime, int NID)](#contact)
* [void ContactRemoved(double CTime, int NID)](#contactRemoved)
* [void AfterDirectTransfers(double CTime, int NID)](#afterDirect)
* [void recv(double rTime, int pktID)](#recv)
* [void ReceptionData(Header* hd, Packet* pkt, int PID, double CurrentTime, int RealID)](#receptionData)
* [void SendPacket(double STime, int pktID, int nHop, int RepValue)](#sendPacket)


### void NewContact(double CTime, int NID)<a name="newContact"></a>

This method is called when the node comes in contact with another network node. The arguments include the current simulation time (CTime) and the ID of the node in contact (NID). In fact, this is the initialization point of each contact.

### void Contact(double CTime, int NID)<a name="contact"></a>

This method is also called when the node comes in contact with another node. However, it differs from "NewContact()" on the contact type. More specifically, in this case, the contact is not a new one in the sense that there was a previous contact between the same nodes which has not been terminated yet. This method is required as many trace files contain multiple contacts between the same pair of nodes that have time overlaps. We have tried to eliminate these overlaps during trace processing. However, some exceptions do exist. Again, the same arguments as in "NewContact()" are provided. 

**Note 3:** In most protocols, "NewContact()" and "Contact()" have the same functionality. Usually, "NewContact()" just calls "Contact()" or vice versa.

**Note 2:** Adyton assumes that all contacts loaded from the real world trace are bidirectional. As a result, for each contact between nodes A and B in the trace file the following methods are triggered.

 1. First, "NewContact()" at node A
 2. Then, after "ContactRemoved()" is executed at node A, "NewContact()" is triggered at node B


**Note 3:** Usually, when a contact with another node is detected, the node triggers the deletion mechanism. Then, the node attempts to send all packets that are destined to the node in contact. For the latter case, already implemented methods exist inside the Routing class, e.g., "SendDirectSummary()" and "SendDirectPackets()". 

### void ContactRemoved(double CTime, int NID)<a name="contactRemoved"></a>

This method is called when the contact between two nodes is terminated. The simulation time (CTime) and the ID of the node in contact are provided as arguments (NID).

### void AfterDirectTransfers(double CTime, int NID)<a name="afterDirect"></a>

This method is called after the transfer of direct packets (triggered by "Contact()" method) is completed. In cases that "Contact()" method never triggers the transfer of direct packets this method will never be executed. Such a case is the "Direct Routing" protocol. However, most protocols included in Adyton implement this method.

### void recv(double rTime, int pktID)<a name="recv"></a>

This method handles the incoming packets received by the node. Packets have multiple types, so usually this method detects the packet type and calls the corresponding method to handle them. In the current implementation, the "recv()" method must handle some specific packet types required by the deletion mechanism and the methods that transfer direct packets. In future releases, this requirement can be lifted. However, in the current release, this method should contain the above code snippet.

```cpp
void NewRoutingProtocol::recv(double rTime, int pktID)
{
	int PacketID;
	Packet *p;
	Header *h;
	// sanity check
	if((p = pktPool->GetPacket(pktID)) == NULL)
	{
		printf("Error: Packet %d doesn't exist in Packet Pool!\nAborting...\n",pktID);
		exit(1);
	}
	// get header and packet ID 
	h = p->getHeader();
	if(h->IsDuplicate() == true)
	{
		PacketID = h->GetOriginal();
	}
	else
	{
		PacketID = pktID;
	}
	// sanity check
	if(rTime < 0 || p->GetStartTime() < 0)
	{
		printf("%f: Node %d received new packet with ID %d and type %d from %d\n", rTime, this->NodeID, p->getID(), p->getType(), h->GetprevHop());
		exit(1);
	}
	
	// Identify the type of the packet
	switch(p->getType())
	{
		case DATA_PACKET:
		{
			ReceptionData(h, p, pktID, rTime, PacketID);
			break;
		}
		case DIRECT_SUMMARY_PACKET:
		{
			ReceptionDirectSummary(h,p,pktID,rTime);
			break;
		}
		case DIRECT_REQUEST_PACKET:
		{
			ReceptionDirectRequest(h,p,pktID,rTime);
			break;
		}
		case ANTIPACKET:
		{
			ReceptionAntipacket(h,p,pktID,rTime);
			break;
		}
		case ANTIPACKET_RESPONSE:
		{
			ReceptionAntipacketResponse(h,p,pktID,rTime);
			break;
		}
		default:
		{
			printf("Error: Unknown packet type! New Routing Protocol is not using this type of packet!\nAborting...\n");
			exit(1);
		}
	}
	return;
}
```

For each packet type included in the above code snippet the proper methods are called. Most methods have been already implemented inside the Routing class ("src/routing/Routing.cc") except the "ReceptionData()" method which handles the data packets and will be implemented by the new protocol.

> Adyton supports a plethora of packet types defined in "src/core/Packet.cc". A new protocol can directly use any subset of the already implemented types as well as define new ones.

### void ReceptionData(Header* hd, Packet* pkt, int PID, double CurrentTime, int RealID)<a name="receptionData"></a>

This method handles the reception of data packets. In most cases, "ReceptionData()" stores the incoming data packet into the node's buffer and update statistics. A received data packet can also come from the application layer of the node meaning that the current node has just created the packet. This type of data packets are distinguished using flags in their header. More specifically, the flag corresponding to packet's source node contains current node's ID and the flag corresponding to the previous hop node equals to "-1".  

### void SendPacket(double STime, int pktID, int nHop, int RepValue)<a name="sendPacket"></a>

This method sends packets to other network nodes. To accomplish this task it interacts with other components of Adyton, such as Packet Poool, MAC layer etc.


##Implementing the RND Routing protocol (step-by-step example)

We also present a step-by-step example of implementing a new simple routing protocol, called RND Routing. During each contact, nodes exchange their packets according to a predefined probability. The following diagram depicts the RND's steps when Alice meets Bob ([pdf version](https://raw.githubusercontent.com/wiki/npapanik/Adyton/pdf/RND.pdf)).

[[images/RND.png]]
> Diagram was generated using [js-sequence-diagrams](https://bramp.github.io/js-sequence-diagrams/).

### Creating "RND_Routing.h"

First, the header file for the new protocol should be created containing the class declaration and its methods. Note that, the new class ("RND_Routing") inherits the Routing class.

```cpp
#include <stdio.h>
#include <stdlib.h>

#ifndef ROUTING_H
	#define ROUTING_H
	#include "Routing.h"
#endif


class RND_Routing:public Routing
{
public:
	RND_Routing(PacketPool* PP, MAC* mc, PacketBuffer* Bf, int NID, Statistics *St, Settings *S, God *G);
	~RND_Routing();
	virtual void ContactRemoved(double CTime, int NID);
	virtual void Contact(double CTime, int NID);
	virtual void NewContact(double CTime, int NID);
	virtual void recv(double rTime, int pktID);
protected:
	virtual void AfterDirectTransfers(double CTime,int NID);
	virtual void SendPacket(double STime,int pktID,int nHop, int RepValue);
private:
	void ReceptionData(Header *hd, Packet *pkt, int PID, double CurrentTime, int RealID);
};
```
> You can directly download the source file [here](https://raw.githubusercontent.com/wiki/npapanik/Adyton/files/RND_Routing.h).


### Creating "RND_Routing.cc"

The first step is to add the constructor/destructor of our new class. Since the RND's functionality is relatively simple, we only initialize the "rand()" function.

```cpp
#ifndef RND_ROUTING_H
	#define RND_ROUTING_H
	#include "RND_Routing.h"
#endif


RND_Routing::RND_Routing(PacketPool* PP, MAC* mc, PacketBuffer* Bf, int NID, Statistics* St, Settings* S, God* G) : Routing(PP, mc, Bf, NID, St, S, G)
{
	// initialize random seed
	srand (time(NULL));
	return;
}

RND_Routing::~RND_Routing()
{
	return;
}

```

When detecting a new contact (either new or one with an existing node in contact) the proper methods for deletion mechanisms are called. Furthermore, the transfer of packets for direct delivery (node in contact is the destination for some packets) is scheduled. Note that after the execution of these methods the "AfterDirectTransfers()" method will be the one called next.

```cpp
void RND_Routing::Contact(double CTime, int NID)
{
	// Apply Deletion Method operations first if needed
	int *Information=DM->GetInfo();
	if(Information != NULL)
	{
		//Create a vaccine information packet
		SendVaccine(CTime,NID,Information);
	}
	else
	{
		// If there are packets destined to node in contact try to send them 
		// Note: How this operation will be executed depends on the deletion method 
		
		//Clean buffer using Deletion method (Delivered pkts)
		DM->CleanBuffer(this->Buf);
		if(DM->ExchangeDirectSummary())
		{
			SendDirectSummary(CTime,NID);
		}
		else
		{
			SendDirectPackets(CTime,NID);
		}
	}
	return;
}
```
Since, the RND routing protocol is single-copy no deletion mechanism is needed. As a result the "Contact()" can be further simplified into the following.

```cpp
void RND_Routing::Contact(double CTime, int NID)
{
	SendDirectPackets(CTime,NID);
	return;
}
``` 

We do not want to add any functionality when a contact terminates.  

```cpp
void RND_Routing::ContactRemoved(double CTime, int NID)
{
	return;
}

```

The protocol's core functionality resides inside the "AfterDirectTransfers()" method. At this point, the deletion mechanism information has been updated successfully and the transfer of direct packets has been completed. Initially, the node gets all packets that reside in its buffer and are not destined to the node in contact. Then, each packet is probabilistically added in the scheduler component of Adyton for transmission. In particular, a packet is added on the scheduler with probability equal to 40%. Finally, after scheduling is applied the chosen packets are transmitted to the node in contact using the "SendPacket()" method and deleted from current node's buffer.

```cpp
void RND_Routing::AfterDirectTransfers(double CTime, int NID)
{
	int i=0;
	int *pkts=NULL;
	double r=0.0;
	// get all packets inside my buffer that are not destined to node in contact
	pkts = Buf->getPacketsNotDestinedTo(NID);
	for(i = 1; i <= pkts[0]; i++)
	{
		//Add packets to scheduler
		r = (double) rand() / RAND_MAX;
		if (r > 0.6 && Buf->GetPrev(pkts[i]) != NID)
		{
			sch->addPacket(pkts[i],NULL);
		}
	}
	free(pkts);
	//Apply scheduling
 	int *outgoing=sch->getOutgoingPackets();
	//Send Packets
	if(outgoing)
	{
		for(int i=1;i<=outgoing[0];i++)
		{
 			//printf("node %d: Sending packet %d to node %d\n",NodeID ,outgoing[i],NID);
			SendPacket(CTime,outgoing[i],NID,1);
			// Remove the packet from the buffer
			Buf->removePkt(outgoing[i]);
		}
		free(outgoing);
	}
	return;
}

```

Our routing protocol does not use additional packet types other than data packets and basic packets required by the deletion mechanism and direct transfer. As a result, the "recv()" method is rather basic.

```cpp
void RND_Routing::recv(double rTime, int pktID)
{
	int PacketID;
	Packet *p;
	Header *h;
	// sanity check
	if((p = pktPool->GetPacket(pktID)) == NULL)
	{
		printf("Error: Packet %d doesn't exist in Packet Pool!\nAborting...\n",pktID);
		exit(1);
	}
	// get header and packet ID 
	h = p->getHeader();
	if(h->IsDuplicate() == true)
	{
		PacketID = h->GetOriginal();
	}
	else
	{
		PacketID = pktID;
	}
	// sanity check
	if(rTime < 0 || p->GetStartTime() < 0)
	{
		printf("%f: Node %d received new packet with ID %d and type %d from %d\n", rTime, this->NodeID, p->getID(), p->getType(), h->GetprevHop());
		exit(1);
	}
	
	// Identify the type of the packet
	switch(p->getType())
	{
		case DATA_PACKET:
		{
			ReceptionData(h, p, pktID, rTime, PacketID);
			break;
		}
		case DIRECT_SUMMARY_PACKET:
		{
			ReceptionDirectSummary(h,p,pktID,rTime);
			break;
		}
		case DIRECT_REQUEST_PACKET:
		{
			ReceptionDirectRequest(h,p,pktID,rTime);
			break;
		}
		case ANTIPACKET:
		{
			ReceptionAntipacket(h,p,pktID,rTime);
			break;
		}
		case ANTIPACKET_RESPONSE:
		{
			ReceptionAntipacketResponse(h,p,pktID,rTime);
			break;
		}
		default:
		{
			printf("Error: Unknown packet type! RND Routing is not using this type of packet!\nAborting...\n");
			exit(1);
		}
	}
	return;
}
```

To handle the data packets our protocol implements the "ReceptionData()" method. For each incoming packet this method updates statistics, does garbage collection and stores the packet inside the receiver's buffer. Note that, if the received packet was originated at the current node and the "next hop" flag inside its header is equal to "-1" then the packet comes from the application layer of the current node. That means this packet was generated by Adyton's traffic generator and it is the first time it is inserted in the simulation. In this situation, the packet is stored inside the node's buffer waiting for a forwarding opportunity to arise through node's contact with other nodes.

```cpp
void RND_Routing::ReceptionData(Header* hd, Packet* pkt, int PID, double CurrentTime, int RealID)
{
	#ifdef DIRECT_DEBUG
		printf("%f: Node %d received new data packet with ID %d from %d\n", CurrentTime, this->NodeID, RealID, hd->GetprevHop());
	#endif
	// Check if I am the packet creator (packet comes from the application layer)
	if((hd->GetSource() == this->NodeID) && (hd->GetNextHop() == -1))
	{
		// Update buffer
		Buf->addPkt(RealID, hd->GetDestination(),hd->GetSource(),CurrentTime, hd->GetHops(), hd->GetprevHop(), pkt->GetStartTime());
		Stat->pktGen(RealID, hd->GetSource(), hd->GetDestination(), CurrentTime);
		return;
	}
	// Check if I am the next hop
	if(hd->GetNextHop() != this->NodeID)
	{
		// Garbage collection
		if(pkt->AccessPkt() == false)
		{
			pktPool->ErasePacket(PID);
		}

		return;
	}
	// Check if I am the destination of the packet
	if(hd->GetDestination() == this->NodeID)
	{
		// Update statistics
		Stat->pktRec(hd->GetHops(), CurrentTime - pkt->GetStartTime(), pkt, pkt->GetStartTime(), false);
		// Garbage collection
		if(pkt->AccessPkt() == false)
		{
			pktPool->ErasePacket(PID);
		}

		return;
	}
	// I am the next hop but not the destination
	if(Buf->PacketExists(RealID))
	{
		printf("[Error]: Node %d received a packet with ID %d from node %d that already exists in its buffer\n", this->NodeID, RealID, hd->GetprevHop());
		exit(EXIT_FAILURE);
	}
	else
	{
		// Update buffer
		Buf->addPkt(RealID, hd->GetDestination(), CurrentTime,hd->GetSource(),hd->GetHops(), hd->GetprevHop(), pkt->GetStartTime());
		// Update statistics
		Stat->incTimesAsRelayNode(pkt->GetStartTime());
	}
	// Garbage collection
	if(pkt->AccessPkt() == false)
	{
		pktPool->ErasePacket(PID);
	}
	return;
}
```

Finally, the "SendPacket()" interacts with other components of Adyton, such as Packet Poool and MAC layer, in order to send the packet to the node in contact. Its implementation is similar to all other protocols included in Adyton. Usually, this method differentiates between single-copy and multi-copy routing protocols.

```cpp
void RND_Routing::SendPacket(double STime, int pktID, int nHop, int RepValue)
{
	int CurrentN=0;
	Packet *p=NULL;
	Packet *newPkt=NULL;
	if((p = pktPool->GetPacket(pktID)) == NULL)
	{
		printf("Error: Packet %d doesn't exist in Packet Pool!\nAborting...\n", pktID);
		exit(1);
	}
	// Duplicate the packet
	newPkt = p->Duplicate(Buf->GetHops(pktID));
	newPkt->getHeader()->SetNextHop(nHop);
	newPkt->getHeader()->SetprevHop(this->NodeID);
	newPkt->getHeader()->SetRep(RepValue);
	pktPool->AddPacket(newPkt);
	// Inform the current neighbors about the new packet
	CurrentN = Mlayer->BroadcastPkt(STime, this->NodeID, newPkt->getSize(), newPkt->getID());
	// Garbage collection
	if(CurrentN > 0)
	{
		// Set access attribute to safely delete the packet later
		newPkt->SetRecipients(CurrentN);
		// Update statistics
		if(newPkt->getHeader()->GetDestination() == nHop)
		{
			Stat->incHandovers(Buf->GetPktCreationTime(pktID));
		}
		Stat->incForwards(pktID, Buf->GetPktCreationTime(pktID));
	}
	else
	{
		// Cancel broadcast and delete packet (there are no neighbors)
		pktPool->ErasePacket(newPkt->getID());
	}
	return;
}
```

> You can directly download the source file [here](https://raw.githubusercontent.com/wiki/npapanik/Adyton/files/RND_Routing.cc).

### Incorporating the "RND Routing protocol" into Adyton

Full instructions on how to add the "RND_Routing.h" and "RND_Routing.cc" in Adyton can be found in section ["Adding a new protocol"](https://github.com/npapanik/Adyton/wiki/Adding-a-new-protocol).

Then, a simulation using the new protocol can be executed by typing the following command.
```
$ ./Adyton -rt RND
```
