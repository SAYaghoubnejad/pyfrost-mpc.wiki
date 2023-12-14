# PyMuon 

PyMuon is the Python version of the Muon Network, which employs the [Flexible Round-Optimized Schnorr Threshold (FROST) Signatures algorithm](https://eprint.iacr.org/2020/852.pdf) to achieve higher levels of **efficiency** and **scalability**. 

In summary, FROST is a cryptographic algorithm designed for threshold signature schemes (TSS). It enhances the security and efficiency of decentralized systems by enabling a subset of nodes (i.e., a party) to sign messages on behalf of the entire party. FROST's round-optimized design reduces the number of communication rounds required for generating a signature, making it more efficient than traditional threshold signature schemes.

To learn more about TSS, please read our documentation through this [link](https://github.com/SAYaghoubnejad/pyfrost-mpc/wiki/Muon-Python-Client-TSS-Protocol). We use the [PyFrost-MPC library](https://github.com/SAYaghoubnejad/pyfrost-mpc), which in turn utilizes the [PyFrost library](https://github.com/SAYaghoubnejad/pyfrost/tree/main) as its cryptography backbone. Additionally, we employ [py-libp2p](https://github.com/libp2p/py-libp2p) to handle the peer-to-peer communication required to implement our system. 

## Components

Our system comprises three main components, as shown in [Figure 1](#Components):

1. **Nodes**: Each node consists of two separate parts:
   1. **Node Handler**: This is essentially a libp2p server with two primary functions. Firstly, it manages Node-Registry and Node-SA connections through a P2P network using the py-libp2p library. Secondly, it generates a distributed key and signs messages using that key, employing the FROST algorithm.
   2. **App Runner**: Responsible for running Muon apps, the App Runner also provides and validates data for the Node Handler to sign. 
2. **Registry**: The Registry is responsible for initiating distributed key generation for Muon apps on a predefined or random subset of nodes (i.e., a party) based on the demands of the Muon apps' owners.
3. **Signature Aggregator**: This component is the system's endpoint, through which clients can request signatures from an app.

   <div align="center" id="Components">
         <img src="Images/Frost-System-dark.svg" alt="Muon System Components">
         <p><i><strong>Figure 1</strong> depicts the different components of the Muon network and the connections between them.</i></p>
   </div>

Each of these components will be discussed in detail in the following document

### Nodes

#### Node Handler

#### App Runner

##### Apps

### Registy

### Signature Aggregator

## Main Functionalities

The main functionalites of our system will be descussed throughout the following diagrams:

1. App Deployment on Predefined Party:
   
   <div align="center" id="Predefined Party">
      <img src="Images/Frost-Predefine party-dark.svg" alt="App Deployment on Predefined Party">
      <p><i><strong>Figure 2</strong> depicts distributed key generation and app deployment on a predefined party of <em>Nodes</em>.</i></p>
   </div>

2. Get Nonces:

   <div align="center" id="Nonces">
      <img src="Images/Frost-Nonce-dark.svg" alt="Get Nonces">
      <p><i><strong>Figure 3</strong> indicates the data flow between <em>SA</em> and <em>Nodes</em> to generate nonce(s).</i></p>
   </div>

3. Get Signature:

   <div align="center" id="Signature">
      <img src="Images/Frost-Signature-dark.svg" alt="Get Signature">
      <p><i><strong>Figure 4</strong> demonstrates how <em>SA</em>, <em>Nodes</em> and <em>Apps Runner</em> cooperate to generate a signature.</i></p>
   </div>

4. App Deployment on Random Party:

   <div align="center" id="Random Party">
      <img src="Images/Frost-Random Party-dark.svg" alt="App Deployment on Random Party">
      <p><i><strong>Figure 5</strong> shows distributed key generation (DKG) and app deployment on a random party of </em>Nodes</em>.</i></p>
   </div>

5. Party Rotaion:

   <div align="center" id="Party Rotaion">
      <img src="Images/Frost-Party Rotation-dark.svg" alt="Party Rotaion">
      <p><i><strong>Figure 6</strong> depicts party rotation for apps (i.e. redeploy app including DKG on a new random party after the privious party has expired).</i></p>
   </div>


## How to Write Your Own Apps