Elements
sender 
reciever
medium
protocal
data


Block diagram
source of information->input transducer->transmitter->medium->reciever->output transducer->destination

source of information sends infos
i.i changes the data into electrical signal transmitter transmits the data medium is the path through  with it is transmitted reciever recieves the data form medium and filters it out output transducer converts to actual data destination is where data is recieved


modes of communication
simplex mode of communication
Data can only be sent or recieved only one 
eg - tv remote

half duplex 
data can either be sent or recieved one at a time
eg - walkie talkie

full duplex
data can be sent and recieved simulteneously at same time
eg:modern communication

Types of network
lan
smallest network
covers a room or building
local area network
high data transfer rate
Owned and managed by a single organization or individual.

MAN
bigger than lan smaller than wan
covers a town or city 
has lower bandwith than lan
is owned by a small company

WAN
covers continents
biggest network
has lowest bandwith among all
is owned by large organizations
eg:internet


guided media
data travels through physical medium
offers higher security and lower interfarance

Coaxial 
has a central copper conductor surrounded by insulated wire metal shield and a outer jack
used in tv broadcasting

twisted pair
contains of pair of insulated wire twisted together to form kind of braid to reduce electromagnetic interfarance. The more it is twisted the less the interferance
eg ethernet cables

fiber optic cable
in which data travels in form of light this uses the internal total internal reflection to transmit datas from one place to another
its fast and ahss less interferance


Unguided
Which doesnt require physical path 
is prone to interferances

radio wave 
which can penetrate through walls doesnt require line of sights used for broadcasting mobile communication
microwave 
which requires line of sights
used i nnetwork signal towers

infrared
cannot penetrate opaque object and which requires line of sight
used in sensors and tv remotes



network architecture 
client server
centralized system
central management
clients request for datas and services
high security
easier to manager

high initial cost
harder to setup

peer to peer
decentralized
easy to setup
low cost
all client are server and all client can manage services

disadv
lower secuirty
harder to manage in case of larger network


hub sends data to all node 
switch only sends to the intended node

Types of netwwork topologies

Bus topology
Backbone cable with terminator in each end to prevent data reflection

easy to add new devices
easy  to find failure 
high secuirty
failure in nodes doesnt make the network collapse
cost effective

disadv
single point of failure
difficult to trouble shoot
performance can degrade as more devices are added
practical limit to wire central cable

star topology
all nodes connected to a central hub or a switch

centralized system
easy to add new networks
easy to manage 
more security
high performance
one node failure doesnt mean network failure

single point of failure
high cost 
limited by central device capacity

ring topology
every node connected to one other node in circular manner uses token mechanism to transfer datas to reduced redundancy  

peer to peer architecture
every client get same privilages 
rconsistent performance
no central server needed


low security
single point of failure
difficult to add remove
complxe trouble shoot

mesh topology
every nodes connected to one another

adv
high security
if one path fail another path can be used
lower traffic
no single point of failure

can be complex
hig hcost
high cables

tree topology
combination of bus and star

centralized system
high security
combines feature of bus and ring topology
easy to add devices
fault isolation

backbone cable fial network fail
high cost
large cables
limited scalability
complex

hybrid topology
multiple topology combined to get desired performance 

performance optimization
reliability
scalability
flexible and customizable

copmplex
high cost
difficult management

OSI model
Open system interconnection model is developed by ISO in 1984 
ISO-international organization for standardization

There are 7 OSI models
application layer
which works with protocols which provides the protocol for web applications to operate in the internet to transfer data. This layer directly interacts with the user 
eg when you are msging someone in instagram

Presentation layer
this layer is responsible for encryption decryption compression and making sure that data is in readable format. This layer further sends data to the session layer.eg- text to ascii 
if you enter a jpeg format in a website this layer ensures that the image is in correct format

session layer
this layer is responsible for establishing a network session between the sender and reciever until the data transmission is not completed
this manages the connection of different application in different systems 

transport layer
this data provides end to end communication services ensuring safe and proper transmission of data from the sender to the reciever
this layer converts the data into segments and further sends it tot the network layer
there is TCP/IP and UDp protocol in this layer UDP ensures fast transmission but in lack of feedback but tcp/id ensures safe and feedback transmission but slower

network layer
this layer plays the main role in data routing
this layer stores ip addresses and all and converts the data into packets and finds the best path for data to travel and sends the data into the data layer

data layer
this layer uses mac addresses for communication with the local network and converts the packets into frames and further sends it into the physical layer

Physical layer
this layer converts the data into bits 0 and 1's and sends it to the reciever through a communication medium 


OSi model provides framework for how our datas travel from sender to reciever in the network 


OSI model

Application layer
Directly recieves the data from the user and it works in accordance of many web protocols and send the data to presentation layer which ensures that data is in correct format and compresses the data and converts it if needed it also encrypts and decrypts data and provide security and send the data to session layer which establishes a connected between the sender and reciever until the data is not transfered and the data is sent int otransmission layer which converts the data into tiny segments and it also ensures that data is correctly sent to the reciever and recives feedback if TCP/IP protocol is used to send the data
network layer this layer main function is data routing this layer recives the segment of data from transmission layer and converts it into packets and this also stores the ip addresses of sender and reciever and finds the best path for the data to transfer and sends the data to data layer this layer ensures that the data is sent into correct destination and this layers deals with the mac addresses this layer converts the recieved packets into frames and sends it into physical layer which is responsible for converting data into 0 and 1s format and sending the data to the reciver through a medium










A unique numerical label assinged to all the deviced that communicates using the internet protocal
host or network itnerface identification 
and location addressing

gateway is network device which connects two different network allowing devices connected to differnt network communicate with each other

mac address is a physical address uniquely asqsigned ot each network interface cardds by the hardware manufacturer
it is used to identify devices in a network and used tfor communication in the network

intranet connection of network which is accessible to only authorized users within a organization

extranet is a internet that is accesible to an organization and authorized external users to for internal and external communcation in authrized way
this allows organization to connect external users in their network for sharing of resources
