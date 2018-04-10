**Rishi, Peter, Tom, Drew**

 
Blockchain Type:  Private / Consortium   

Hosting:  IIU to start, and then move to AWS or Azure

 
Using containers?  YES


Blockchain software:  Parity (https://wiki.parity.io/)

 
•Parity is an Ethereum client, written from the ground-up for correctness-verifiability, modularization, low-footprint and high-performance.
•To this end it utilizes the Rust language, a hybrid imperative/OO/functional language with an emphasis on efficiency.
•It is professionally developed by Parity Technologies, a VC-funded UK-based company.
•They aim to have all important logic 100% unit-tested, all public APIs 100% documented, all code reviewed by multiple peers and follow a pipelined 7-ish-week release cycle similar to the Rust compiler.

Parity comes with an extensive, in-built Ethereum Wallet and Dapp environment.

It includes:
•Account, address-book and multi-sig management.
•Key creation, importing and exporting.
•Web3 Ðapp browser.
•Hardware and electronic cold-wallet support.
•Name registry support.
•Contract development, deployment and interaction environment.
•Blockchain Node types (3)
•Authority Nodes
•Oracle Nodes ◦Connecting off-chain data to parity blockchain

•Standard User / Participant Nodes


Databases / File / distributed object storage
•Pouch / Couch DB ◦Off chain, world state, indexer

•Minio ◦High performance distributed object storage server, designed for  large-scale private cloud infrastructure
◦For potential Off-Chain Data
◦Apparent advantages over IPFS with regard to access control


Abstraction Layer:  re-evaluate after 1.0 test functional   (gem OS)


Authentication / Identity layer:  Combination of Minio, TBD, and SAMS API Gateway (potential)

---end
