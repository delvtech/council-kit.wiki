Security has always been a top priority at DELV. We work diligently to earn and maintain the trust people have in our products including Council which enables decentralized governance as a foundational system for DAOs.

The purpose of this section is to lay out a high-level process outlining how any potential security vulnerabilities discovered in the Council Protocol will be handled. It will cover where critical updates will be communicated with the intent to drive a timely and coordinated resolution among DAOs using Council. Timely communication can ensure that DAOs will be able to take swift action to minimize the impact of any threats while DELV and security collaborators work to patch the vulnerability and push an upgrade to the Protocol. 

This process may evolve over time as we all make concerted efforts towards shaping the structure of governance coordination processes and incident response standards to effectively address security issues stemming from any future incidents.

<br/>

## Example Sequence of Events

1.	A high-severity bug in the Council Protocol is reported through DELV’s Immunefi bug bounty program
2.	The bug’s severity is confirmed by the DELV team
3.	DAOs using Council are notified through official channels (and directly in the event of a high severity bug)
4.	A technical fix is deployed to the Council Protocol
5.	DAOs using Council can quickly adopt the fix via their respective emergency or formal governance processes
6.	Rapid communication along with a timely technical resolution ideally results in no exploitation of the bug, no security breaches, and no loss of users’ funds
7.	A postmortem will be shared by DELV with the broader community covering a timeline of events and actions taken, bug report, fix, and lessons learned

<br/>

## Communicating Vulnerabilities

DELV maintains a public [council-protocol](https://discord.gg/gTY6TMTm5C) channel in discord. This is where the core team will broadcast any official communications pertaining to Council updates. In addition to general Council related discourse, anyone can raise questions or concerns in this channel anytime. 

It is advisable that DAOs using Council also make an effort to state which platforms/channels they’ll use to disseminate critical updates to their respective communities. Establishing legitimate sources and channels for communication will ultimately help stakeholders quickly identify real news vs. FUD. Unified messaging from Council ecosystem DAOs will help to further bolster communications efforts adding credibility to the shared information and speed at which it can reach stakeholders.
<br/>

## Vulnerability Classification

Conducting an objective risk evaluation will help in facilitating decision-making and gauging severity/urgency. It is important to first confirm that the potential vulnerability is both real and exploitable. The risk evaluation should then shift to understanding the various characteristics of the vulnerability including attack vectors, attack complexity, impact to core governance functionality, and impact to users’ funds. 

The framework below may help to categorize the vulnerability and evaluate the risk level based on severity and difficulty level (adapted from various sources including Immunefi, Trail of Bits, and OWASP). Generally, higher severity and lower difficulty vulnerabilities should be treated with higher urgency.

<br/>

<table>
  <thead>
    <tr>
        <th width=150px>Severity Level</th>
        <th>Impact</th>
    </tr>
  </thead>
  <tbody>
    <tr>
        <td>High</td>
        <td>The flaw could result in governance voting result manipulation, temporary freezing of user funds, or direct theft of user funds.</td>
    </tr>
    <tr>
        <td>Medium</td>
        <td>The flaw could result in a smart contract unable to operate due to lack of token funds, unbounded gas consumption, theft of gas, or griefing (e.g., no profit motive for an attacker, but damage to the users or the protocol).</td>
    </tr>
    <tr>
        <td>Low</td>
        <td>Contract fails to deliver promised returns, but doesn't lose value.</td>
    </tr>
    <tr>
        <td>Undetermined</td>
        <td>The extent of the risk is not immediately determinable.</td>
    </tr>
  </tbody>
</table>

<br/> 

<table>
  <thead>
    <tr>
        <th width=150px>Difficulty Level</th>
        <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
        <td>High</td>
        <td>An attacker must have privileged access to the system, may need to know complex technical details, or must discover other weaknesses to exploit this issue.</td>
    </tr>
    <tr>
        <td>Medium</td>
        <td>An attacker must write an exploit or will need in-depth knowledge of the system.</td>
    </tr>
    <tr>
        <td>Low</td>
        <td>The flaw is well known; public tools for its exploitation exist or can be scripted.</td>
    </tr>
    <tr>
        <td>Undetermined</td>
        <td>The difficulty of exploitation is not immediately determinable.</td>
    </tr>
  </tbody>
</table>

<br/>

<table>
  <thead>
    <tr>
        <th width=150px>Likelihood</th>
        <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
        <td>High</td>
        <td>High Probability of an incident occuring.</td>
    </tr>
    <tr>
        <td>Medium</td>
        <td>Potential of a security incident in the long term.</td>
    </tr>
    <tr>
        <td>Low</td>
        <td>Low probability of an incident ocurring.</td>
    </tr>
  </tbody>
</table>

<br/>

## Play Your Part in Council Protocol Security

Importantly, it is in the best interest of any DAO currently running (or planning to run) the Council governance system to perform a review of the live contracts and system configuration. For example, a team could submit a proposal to the DAO to perform an informal or formal audit of their respective Council deployments. A collaborative cross-DAO “red team” exercise following a Council Protocol upgrade would further bolster security resilience and help to mature incident management processes. Security is a shared responsibility; all DAOs using Council can help to strengthen the Protocol and continue to give their respective communities confidence in their governance systems. 