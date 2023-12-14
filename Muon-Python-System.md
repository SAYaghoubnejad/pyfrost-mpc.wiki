# PyMuon 

PyMuon is the python version of the Muon Network which employs [Flexible Round-Optimized Schnorr Threshold (FROST) Signatures algorithm](https://eprint.iacr.org/2020/852.pdf) in order to achinve higher level **efficiency** and **scalability**. 

In summary, FROST is a cryptographic algorithm designed for threshold signature schemes (TSS). It provides enhanced security and efficiency for decentralized systems by allowing a subset of a party to sign messages on behalf of the entire party. FROST's round-optimized design reduces the number of communication rounds required for generating a signature, making it more efficient than traditional threshold signature schemes.

To find out more about TSS please read our documentation throghout this [link](). We use [PyFrost-MPC library]() which is in turn use [PyFrost library]() as its cryptography backbown and employ [py-libp2p]() to handle a peer to peer comunication we need to implement our system. 

## Components

Our system has 3 main components:

1. Nodes
   1. Node Handler
   2. App Runner
2. Registy
3. Signature Aggregator

<img src="Images/Frost-System-light.svg" alt="Muon System Components" media="(prefers-color-scheme: light)">
<img src="Images/Frost-System-dark.svg" alt="Muon System Components" media="(prefers-color-scheme: dark)">



### Nodes

#### Node Handler

#### App Runner

##### Apps

### Registy

### Signature Aggregator

## Main Functionalities

The main functionalites of our system will be descussed throughout the following diagrams:

1. 

## How to Write Your Own Apps