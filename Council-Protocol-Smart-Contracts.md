## Introduction

The Council Protocol contains several architectural choices which make it a distinct new primitive in the decentralized governance space:

* Council does not have a single security threshold to make a call, instead, various actions can be given different security threshold requirements.
* Council abstracts the vote allocation process for assigning voting power away from the actual voting process meaning that multiple complex vote allocation systems can run in parallel in the contracts.
* By default, Council ships with a Governance Steering Council (GSC) enabled which can be assigned different powers than the core voting system. Together, these features allow a wide range of voting processes and security procedures can be seamlessly integrated into one governance system.

## Architecture Overview
<img width="1920" alt="Slide 10 (1)" src="https://user-images.githubusercontent.com/32653033/211631063-e8ac5ffa-0970-4b9a-ac91-7608895eb514.png">

### Resources
* Introduction to Element's Governance System [blog post](https://medium.com/element-finance/an-introduction-to-elements-governance-model-efea13d1c7ee).
* [Github Repository](https://github.com/element-fi/council)
* To learn more about the technical architecture of Council, read [this](https://medium.com/element-finance/element-governance-a-technical-architecture-overview-2d0f72bd278a) blog post.