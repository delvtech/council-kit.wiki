The Council Kit includes an SDK to help you build on top of it. You can read on to learn more, or follow the [video version of this guide](https://www.youtube.com/watch?v=-M5MfgO5tkA&t=2s).

## First step: get the code

Use git to clone the council-kit repository:

```
git clone git@github.com:element-fi/council-kit.git
```

> **NOTE**
This is a monorepo ([turborepo](https://turbo.build/repo)). This means that there's a `package.json` configuration file at the top level (or root) directory, and another one on each app or package which lists their own configuration options and subdependencies. This allows apps and packages in your project to share dependencies without having to publish them in a registry (such as npm).

To begin, run yarn on the root directory to install all dependencies:
```
yarn
```

Once installation finishes, use yarn to build the packages too:
```
yarn build:packages
```

This command runs the `build` script on all the packages that have one under the `packages/` directory

## SDK app config

### package.json npm scripts

The SDK starter app includes three example scripts you can use as reference to help you get started. You'll find them in the `apps/council-sdk-starter/src/scripts` directory. You'll also find an entry for each of these scripts in the `package.json` file:

```
"scripts": {
  ...
  "createProposal": "ts-node -r dotenv/config -r tsconfig-paths/register src/scripts/createProposal.ts",
  "getGSCMembers": "ts-node -r dotenv/config -r tsconfig-paths/register src/scripts/getGSCMembers.ts",
  "getProposalResults": "ts-node -r dotenv/config -r tsconfig-paths/register src/scripts/getProposalResults.ts"
},
```

The commands called for each entry are pretty similar:
* `ts-node` is the command used to run the typescript file
* `-r dotenv/config` tells it to use the config variables from your `.env` file
* `-r tsconfig-paths/register` tells it to also load the paths from the `tsconfig.json` file when running the script

It's an easy template to follow if you want to add any new scripts:
1. Create the typescript file under the `apps/council-sdk-starter/src/scripts` directory
2. Add the script entry in `package.json`
3. Run the script using `yarn workspace council-sdk-starter your-script-name-here`

### Environment variables

The SDK will read environment variables from your `apps/council-sdk-starter/src/.env` file. If you don't have a `.env` file, use the `.env.example` file as a template to create your own.

#### Blockchain node provider

The SDK includes the file `apps/council-sdk-starter/src/provider.ts` to handle which node provider to use for making on-chain calls. It reads the `PROVIDER_URI` variable from your `.env` file.

If you don't set the `PROVIDER_URI` variable, the SDK defaults to using a Goerli provider. Any adjustments you'd like to make to the logic around node providers can be made in the `apps/council-sdk-starter/src/provider.ts` file.

#### Wallet address

If your scripts need to make on-chain transactions, you'll have to add a wallet private key to the `WALLET_PRIVATE_KEY` variable in the `.env` file to be able to execute them. Make sure the wallet is funded properly so that it is able to make transactions.

## Write an example script: Get Voter Activity

Let's create an example script in Typescript to get the voting activity of one voter in the DAO, using the SDK. here's the full code that we'll get through, for reference:

```
import { CouncilContext, VoteResults, VotingContract, Ballot } from "@council/sdk";
import { getElementAddress } from "src/addresses/elementAddresses";
import { provider } from "src/provider";

// wrap the script in an async function so we can await promises
export async function getVoterActivity(): Promise<void> {
  const addresses = await getElementAddress();

  // create a CouncilContext instance
  const context = new CouncilContext(provider);

  // Create a VotingContract instance.
  // The vaults array can be left empty since we won't be fetching any voting
  // power data.
  const coreVoting = new VotingContract(addresses.coreVoting, [], context);

  // get all votes made by an address
  const votes = await coreVoting.getVotes("0x7AE8b0D6353F0931EB9FaC0A3562fA9e4C6Ff933");

  // Create a data structure to print out to the console
  const votesByProposalId: Record<number, { ballot: Ballot, votingPower: string }> = {}
  for (const vote of votes) {
    votesByProposalId[vote.proposal.id] = {
      ballot: vote.ballot,
      votingPower: vote.power
    };
  }

  console.table(votesByProposalId);

  process.exit();
}

getVoterActivity();
```

### Import Council types and functions

You can easily copy one of the existing example scripts to get a baseline for Council types and functions that you'll want to use for your development:

```
import { CouncilContext, VotingContract, Ballot } from "@council/sdk";
import { getElementAddress } from "src/addresses/elementAddresses";
import { provider } from "src/provider";
```

The first line imports several object types that map to the Council architecture:
* `CouncilContext`: Helper class that keeps track of data sources and cache values.
* `VotingContract`: Typescript class that maps to a specified CoreVoting contract.
* `Ballot`: Interface which stores the voter's choice on a specific vote (yes | no | maybe)

The second and third lines import helper functions or objects for Council data and for blockchain interaction:
* `getElementAddress`: Helper function that fetches all contract addresses from a specified Council deployment. You can see the logic in the `apps/council-sdk-starter/src/addresses/elementAddresses.ts` file.
* `provider`: Node provider object which facilitates blockchain interaction from the Typescript script.

You can see all the [SDK's exports](https://github.com/element-fi/council-kit/blob/main/packages/council-sdk/docs/modules.md) in its docs.

If you copied one of the existing scripts, you'll see the template we've followed wraps the script's logic in an `async` function:
```
export async function getVoterActivity(): Promise<void> {

...

}

getVoterActivity();
```

This is done so we can `await` certain values within the script.

### Get Council objects to interact with

Within the actual logic of the script, the first few lines fetch some useful data:
```
  const addresses = await getElementAddress();

  // create a CouncilContext instance
  const context = new CouncilContext(provider);

  // Create a VotingContract instance.
  // The vaults array can be left empty since we won't be fetching 
  // any voting power data.
  const coreVoting = new VotingContract(addresses.coreVoting, [], context);
```

We've explained how to obtain the addresses and what the context is for. The CouncilContext takes a `provider` object, which you would have previously set up in your `.env` file and `provider.ts` file.

We're also instantiating a `VotingContract` and passing it the coreVoting contract's address. You can optionally tell it the addresses of which Voting Vault contracts you want to consider for this instance. The `addresses` object would have all of those addresses handy for easy access.

### Get vote data from the VotingContract

At this point you have a `coreVoting` object which is a `VotingContract`. We can call its `getVotes()` method to fetch all votes that have occured in it, and we can filter it out by a specific voter address:

```
  // get all votes made by a specified address
  const votes = await coreVoting.getVotes("0x7AE8b0D6353F0931EB9FaC0A3562fA9e4C6Ff933");
```

This line actually fetches data from the blockchain by using the `provider` that you've set up earlier through your `PROVIDER_URI` environment variable.

We'll now make a data structure for this data that is easier to output to the console in a readable format:

```
  // Create a data structure to print out to the console
  const votesByProposalId: Record<number, { ballot: Ballot, votingPower: string }> = {}
  for (const vote of votes) {
    votesByProposalId[vote.proposal.id] = {
      ballot: vote.ballot,
      votingPower: vote.power
    };
  }

  console.table(votesByProposalId);
  process.exit();
}

getVoterActivity();
```

This part of the code just iterates through the `VoteData` that was returned by the `coreVoting.getVotes()` method, and creates a `Record` which we can then print out as a table on the console.

Each entry in the `Record` holds an index, which stores the proposal ID, a `Ballot` object which stores the voter's choice, and the `votingPower` used on this vote.

Finally, we exit the process to close the program, and call the `getVoterActivity` async function that we've just created.

### Register the script and execute

To execute this from the command line, we can add a script to the `apps/council-sdk-starter/src/package.json` file, just like the other example scripts:

```
...
  "scripts": {
    ...
    "getVoterActivity": "ts-node -r dotenv/config -r tsconfig-paths/register src/scripts/getVoterActivity.ts"
  },
...
```
Once you've registered the `getVoterActivity` script, we can call it from the command line and see the results. Just run the following command:

```
yarn workspace council-sdk-starter getVoterActivity
```

![](https://i.imgur.com/bfl2nGO.png)

With this, you've successfully instantiated a Council VotingContract and queried the votes that a specific voter has made on it, and interacted with a few parts of the SDK along the way. We're excited to see what you'll build from here on out, and don't hesitate to contact us through our [Discord](https://discord.gg/jdBrgDZk)!