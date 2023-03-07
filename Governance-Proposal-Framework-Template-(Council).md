## **Guidelines to keep in mind when creating a Governance Proposal Framework**

1. **Explicitness:** A proposal should clearly define and address a specific behavior or single responsibility. If it proposes multiple actions, it should be split into multiple explicit proposals. 
2. **Completeness:** A proposal should be thorough. Relevant particulars should not be left undefined or unreferenced.
3. **Avoid Overlap:** Multiple independent proposals should not propose the implementation of the same type of behavior. Review active proposals to avoid overlap.
4. **Clarity:** A proposal should be as clear and as easy to understand as possible. Be succinct, use simple language, and consider having a peer in the community review prior to submission.


## Create Venues For Participating in Governance & Discussion💡

Some examples of common practices for governance venues: 

**Governance Forum**: Forums are the best way to get yourself up to date with the current state of governance and join in on community discussions. The forum should be the go-to place for submitting proposals, discussing governance proposals, DAO discussions, voting on both off-chain and on-chain proposals, and much more. Some examples of forums used to date are: 

- [Commonwealth](https://commonwealth.im/)
- [Discourse](https://www.discourse.org/)

**Snapshot (Off-Chain Polling)**: Snapshot is an off-chain polling system that provides a simple voting interface that allows users to signal sentiment on proposals (directly). This is typically used as a way to gauge if a proposal should move onto an on-chain vote. 

- [Snapshot.org](https://snapshot.org/#/)

**Governance Dashboard (Council Reference UI):** This is a part of the Council Kit tooling framework, and allows your governance system to have a dedicated UI for on-chain voting. This UI allows users to review information on proposals, delegate voting power, view other voter profiles and their voting activity, and participate in on-chain voting. 

**Discord #Governance Channel:** If your project already uses Discord as a community management system, think about creating a dedicated governance channel in your server to allow governance participants to discuss proposal ideas, provide feedback on current proposals, share opinions on current polls and votes, and more. 

- [Discord](https://discord.com/)


## Example of a Governance Process for DAOs 🔁


### Proposal Types

**1) Protocol (Executable) Proposals**

 **Protocol (Executable):** This category of proposals should be used when implementation involves the execution of one or more smart contract operations by accounts controlled by the DAO.
    1. **Examples:** Technical upgrades to the governed Protocol, additional features, incentive programs, and more. 
    
    **Details:** Executable Proposals will pass by a simple majority if the quorum has been met. Note that quorum isn’t a percentage but rather an absolute amount. There are specific types of votes that can have lower or higher quorums. For example, grants spending may entail various amounts of disbursements and having distinct quorums for each level of spending. Or, for governance actions such as freezing the protocol, one might choose a high quorum for further security.  
    
**2) DAO (Social) Proposals** 

 **DAO (Social):** This category of proposals should be used when a community member makes a request of the DAO that cannot be executed or enforced on-chain.
    1. **Examples:** Adding, improving, or removing governance processes, such as updating the Governance process itself or migrating forums or communication channels to other venues.


### An Example of the **Proposal Process:**

**Detailed Summary** 

1. Anyone can post a proposal on the forum for discussion within the community. All proposals follow the same general process from idea to acceptance, with the exception of a review period for Protocol proposals after the Off-chain (Snapshot) Polling stage, for code review. 
2. Using the governance proposal framework guidelines, a proposal is created and submitted to the DAO governance forum as an idea or skipping the idea and going to a Draft. In the forum, proposals are typically posted under the proposal type topics/categories.
    1. Example: [DAO (Social) Proposals](https://forum.element.fi/discussions/3.%20DAO%20(Social)%20Proposals)
3. Once it has been posted as a Draft, all questions and comments should be addressed and taken into consideration, to further improve the proposal before moving to the next stage. If they are ignored, it is less likely that the proposal will pass the subsequent off-chain poll on Snapshot.
4. Once the author of the proposal has incorporated any relevant feedback and made the necessary revisions, the forum admin will mark the proposal as officially “Proposed”.
5. Once the proposal has been marked with the “Proposed” status on the forum or the author has stated it is officially ready to move forward, there will be a **1 week review period** for the community to review, discuss, and prepare for the Off-Chain Poll. 
6. After the 1 week review period, the proposal will officially proceed to the off-chain poll step. 
7. After the Snapshot poll has finished (the voting period is 5 days): 
    1. For DAO Proposals, this is the final decision of the proposal being officially accepted or rejected by the community. 
    2. For Protocol Proposals, the sentiment of the community will be officially captured. If the poll passes, it will advance to the next stage of the lifecycle. If the poll is rejected, the author may go back and update it to better position it for future consideration. 
8. After the successful passing of the off-chain poll, the Protocol Proposal must go through a long enough review period that allows sufficient time for an official code audit/review and be deemed safe to advance to an on-chain poll and possible execution.
9. Once the review period is complete (along with the audit/review), the proposal will move to an on-chain vote (the voting period is 8 days max). The outcome of the on-chain vote will dictate whether or not it is executable. If it passes, it is officially accepted and can move to execution into the governed protocol. If it is rejected, no execution will occur. 
10. After a Protocol proposal has been executed, the changes are updated on-chain to the protocol, and the lifecycle of the proposal concludes. 

## Proposal Lifecycles

### An Example of a **DAO (Social) Proposal Lifecycle Breakdown & Criteria**

![SecondCycle](https://user-images.githubusercontent.com/32653033/223541477-d5b45a2f-0256-4e0c-8ca2-5acc7cd8a0b8.png)


**Official Status Lifecycle for a DAO (Social) Proposal** 

[Idea] ➡️ [Draft] ➡️ [Proposed] ➡️ [Off-chain Poll] ➡️ [Accepted/Rejected]

**Official Status Lifecycle for a DAO (Social) Proposal (including review periods)** 

[Idea] ➡️ [Draft] ➡️ [Proposed] ➡️ [Review] ➡️ [Off-chain Poll] ➡️ [Accepted/Rejected] 

**Idea** 

- The **Idea** status is an informal stage of the lifecycle of a DAO governance proposal. This stage involves an idea being seeded for a proposal and made available for discussion in Discord, the forum, or Twitter (whatever is the preferred venue).

**Draft**

- The **Draft** status is a formal status on the governance forum, where a proposal has been created using the provided template in hopes of obtaining feedback and ultimately garnering the community's support. Based on community feedback, the author of the proposal should make updates and edits to the proposal. The goal of the `Draft` proposal status is to obtain sufficient feedback and support to achieve soft consensus in order to confidently proceed with the formal process without it being immediately shot down. The draft proposal status also helps avoid having “garbage proposals” make it through to Off-chain polls and helps eliminate voting fatigue that the community would face without this stage.
- Once posted on the governance forum as a **Draft**, all questions and comments should be addressed and taken into consideration, to further improve the proposal before moving to the next stage. If they are ignored, it is less likely that the proposal will pass the Off-chain Poll.

**Proposed**

- The **Proposed** status is a formal status on the governance forum, where a proposal has officially been submitted to proceed to the Off-Chain Poll stage after the dedicated review period. If the Draft proposal did not contain any official code and just a specification, this proposal would include the exact code that will be executed. This way anyone could verify the hash that is included on-chain.
- Once a proposal has been submitted under this status, it will officially be given an ID. IDs are given based on increments of submission. For example, the first proposal will be `[EGP-1]: Title of Proposal`. The second proposal would be `[EGP-2]: Title of Proposal` and so on.

**Review Period (suggested)** 

- The **In-Review** status is a formal status on the governance forum, where a proposal sits in review for the community to discuss and prepare for the upcoming **Off-Chain Poll.** A proposal that has completed the **review period**, will proceed to a final Off-chain poll (Snapshot).
- `DAO (Social) Proposals Review Period`: 1 week

**Off-Chain Poll (Snapshot)**

- The **Off-Chain Poll** status is a formal status on the governance forum. Off-chain polls can be voted on directly on the [Snapshot.org](http://Snapshot.org) page and will ultimately decide if a DAO proposal is accepted or rejected by the community.

**Accepted/Rejected (Final Status for DAO Proposals)**

- The **Accepted/Rejected** status is the final state of a proposal after being voted on. If it passes, it is officially accepted by the community (with actions of the proposal being implemented) and is given the Accepted status. If not, the proposal is rejected and labeled as such.

### An Example of a Protocol (Executable) Proposal Lifecycle Breakdown & Criteria**

**Official Status Lifecycle for a Protocol (Executable) Proposal**

[Idea] ➡️ [Draft] ➡️ [Proposed] ➡️ [Off-chain Poll] ➡️ [On-chain Vote] ➡️ [Accepted/Rejected] ➡️ [Execution]

**Full Lifecycle For A Protocol (Executable) Proposal (including review periods)** 

[Idea] ➡️ [Draft] ➡️ [Proposed] ➡️ [Review] ➡️ [Off-chain Poll] ➡️ [Review] ➡️ [On-chain Vote] ➡️ [Accepted/Rejected] ➡️  [Execution] 

![FirstCycle](https://user-images.githubusercontent.com/32653033/223541608-b519b334-acb2-48a9-84aa-2f373d7857ec.png)

**Idea** 

- The **Idea** status is an informal stage of the lifecycle of a DAO governance proposal. This is when an idea is seeded for a proposal and has been posted on Discord, the forum, or even Twitter.

**Draft**

- The **Draft** status is a formal status on the governance forum, where a proposal has been created using the provided template in hopes of getting support and feedback from the community. Based on community feedback, the author of the proposal should make updates and edits to the proposal. The goal of the `Draft` proposal status is to get enough feedback and support to achieve soft consensus in order to confidently proceed with a formal proceed without it getting immediately shot down. The draft proposal status also helps avoid having “garbage proposals” make it through to Off-chain polls and helps eliminate voting fatigue that the community would face without this stage.
- Once posted on the governance forum as a **Draft**, all questions and comments should be addressed and taken into consideration, to further improve the proposal before moving to the next stage. If they are ignored, it is less likely for the proposal to pass the Off-chain Poll.

**Proposed**

- The **Proposed** status is a formal status on the governance forum, where a proposal has officially been submitted to proceed to the Off-Chain Poll stage after the dedicated review period. If the Draft proposal did not contain any official code and just a specification, this proposal would include the exact code that will be executed. This way anyone could verify the hash that is included on-chain.
- Once a proposal has been submitted under this status, it will officially be given an ID. IDs are given based on increments of submission. For example, the first proposal will be `[GP-1]: Title of Proposal`. The second proposal would be `[GP-2]: Title of Proposal` and so on.

**Review Period (not an official proposal status)** 

- The **In-Review** status is a formal status on the governance forum, where a proposal sits in review for the community to discuss and prepare for the upcoming **Off-Chain Poll.**
- `Protocol (Executable) Proposals Review Period`: 1 week

**Off-Chain Poll (Snapshot)**

- The **Off-Chain Poll** status is a formal status on the governance forum and can be voted on directly in the forum or directly on the Snapshot page ([link](https://snapshot.org/#/elfi.eth)). A proposal that has completed the **review period**, will proceed to an Off-chain poll (Snapshot). The main requirement of a Protocol proposal on Snapshot is to include Calldatas and Targets should be included to verify the on-chain proposalHash when it is created.
- The goal of the Off-Chain Poll is to gather community sentiment towards the proposal and gather feedback to direct the preferred path. This Poll allows the community to reach a rough consensus to maximize the chances of a positive outcome of the On-chain vote submission.

**Review Period (not an official proposal status)** 

- This review period is for Protocol proposal code review. If the code is already audited it may be a short period of time but if the audit or review has not started, the proposal should not move to an on-chain vote until it has been complete. The review period is meant to start out as flexible but may become more strict as the governance process evolves. Transparency and communication are encouraged by the proposal author during this stage.

**On-chain Vote** 

- The **On-chain Vote** status is a formal status on the governance forum where proposals can be voted on directly on the official governance dashboard/UI.

**Accepted/Rejected**

- The **Accepted/Rejected** status is the final stage of a proposal after being voted on. If it passes, it is officially accepted and is given the Accepted status. If not, the proposal is rejected and labeled as such.

**Executable/Executed (For Protocol Proposals only)** 

- Once a proposal has reached the winning quorum (specific number), the proposal may be executed. This status states that the proposal is ready to be officially executed.

### Governance **Proposal (GP) Templates:**

[DAO (Social) Proposal Template](https://github.com/element-fi/council-kit/wiki/DAO-(Social)-Proposal-Template)

[Protocol (Executable) Proposal Template](https://github.com/element-fi/council-kit/wiki/Protocol-(Executable)-Proposal-Template)


## What Governance Operates (Using Council) 🔐

### **Governance Parameters**

**General Governance:** 

- **Quorum:** The required minimum number of voting power in support of a proposal for it to succeed (this value is fixed and not a percentage of total voting power).
- **Timelock Duration:** The timelock is a speed bump for calls. It requires calls to wait for a defined period before they can be executed. After a call is registered, the call can be removed during the waiting period, and an authorized address can extend the waiting period only once.
- **Voting Period:** The total voting period in which votes can be cast. [Minimum voting period][extra voting period] is the layout of the total time for voting.
- **Minimum Voting Period:** The minimum voting time before a vote can be executed.
- **Extra Voting Period:**  The remaining time beyond the minimum voting period in which votes can be cast.
- **Proposal Threshold:** The amount of voting power needed to submit a governance proposal on-chain.
- **Vesting Vault Token Multiplier (Optional - depending on whether or not you use this voting vault):** The vesting vault contract is used to set up long-term grants for core contributors to the governed protocol’s ecosystem. It is also a voting vault so that community members can vote with vested but unclaimed tokens and unvested tokens. The **multiplier** for voting power on the vesting vault allows locked / vesting positions to still have voting power in the governance system and does so by using a defined multiplier for the vested tokens over unvested.

**GSC Parameters (Optional - depending on whether or not you use a GSC in your model):** 

- **GSC Delegation Threshold:** A threshold of delegated voting power, giving delegates a seat on the GSC. This comes with additional governance powers within the system, and as a result, additional responsibilities.
- **GSC Quorum:** The required minimum number of GSC members needed to support a proposal for it to succeed.
- **GSC Proposal Threshold:** The amount of GSC members needed to propose a GSC vote on-chain.

### **Protocol Parameters**

- **Protocol Upgrades:** Should the governed DAO community decide to upgrade the governed Protocol, it will go through governance. These types of changes will go through the process defined for Protocol Proposals.