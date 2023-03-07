## Deploying contracts (CLI)

- [@council/deploy](https://github.com/element-fi/council-kit/tree/main/packages/council-deploy) - A helpful tool for deployment and as a reference for developers.
- Council Smart Contracts repo [mock deploy script](https://github.com/element-fi/council/blob/main/test/integration/helpers/deploy.ts) - this is another deploy script for reference.

## Setting up UI config object

- [This section can be skipped] to deploy a UI for Council's smart contracts.
- [Council Config section of the README](https://github.com/element-fi/council-kit/tree/main/apps/council-ui#council-config) - helpful reference.
- If a Goerli deployment has been made, start by editing the [Goerli config](https://github.com/element-fi/council-kit/blob/main/apps/council-ui/src/config/goerli.ts). If you used [@council/deploy](https://github.com/element-fi/council-kit/tree/main/packages/council-deploy), you can make use of the existing helper code to grab addresses from the latest deploy.
- For mainnet, simply edit the [Mainnet config](https://github.com/element-fi/council-kit/blob/main/apps/council-ui/src/config/mainnet.ts).
- If deployed to a chain other than Goerli or Mainnet, create a new config in the [config directory](https://github.com/element-fi/council-kit/tree/main/apps/council-ui/src/config) based off on one of the existing configs. Then, add the new config to [council.config.ts](https://github.com/element-fi/council-kit/blob/main/apps/council-ui/src/config/council.config.ts).

## Deploying the static site frontend

- The Council Kit reference UI uses Alchemy to fetch data, so you'll first need to acquire Alchemy API keys for each configured chain. You can get them by signing up for an account at [Alchemy](https://dashboard.alchemy.com/), creating apps for each configured chain, and clicking "VIEW KEY".
- If you added new chains, they'll need to added to the [provider object.](https://github.com/element-fi/council-kit/blob/main/apps/council-ui/src/provider.ts)
- GitHub Pages
    - Fork the repo
    - Under [Settings > Pages](https://github.com/element-fi/council-kit/settings/pages), choose "GitHub Actions" as the build and deployment source.
    
![photo_2023-03-07 09 49 41](https://user-images.githubusercontent.com/32653033/223463142-eca0b124-aaa0-4702-a72d-dd3e22cdd594.jpeg)

   - Under [Settings > Secrets and variables > Actions](https://github.com/element-fi/council-kit/settings/secrets/actions) add the following repository secrets:
        - COUNCIL_UI_BASE_PATH - This ensures paths are correct since the app will be deployed to a subdirectory of your pages URL. This should be a forward slash followed by the repo name (e.g, "/my-council-kit").
        - GOERLI_ALCHEMY_KEY
        - MAINNET_ALCHEMY_KEY
    - The council-kit repo comes with a [deployment workflow](https://github.com/element-fi/council-kit/blob/main/.github/workflows/gh-pages-council.yml) that is triggered whenever a commit is made to the main branch. To enable it, go to [Actions](https://github.com/hrblock-dsa/council-kit/actions) and click "I understand my workflows, go ahead and enable them".
    
![photo_2023-03-07 09 49 38](https://user-images.githubusercontent.com/32653033/223463188-c97bdfe9-ad0f-48f7-81d1-598eb02b1b71.jpeg)
    
   - You can run the workflow manually by opening it in [Actions](https://github.com/ryangoree/ryans-council/actions/workflows/gh-pages-council.yml) and selecting "Run workflow"
    
![photo_2023-03-07 09 49 35](https://user-images.githubusercontent.com/32653033/223463234-13f130e6-6444-41ff-a85d-005603df224a.jpeg)
    
- Vercel - [https://vercel.com/docs/concepts/deployments/git](https://vercel.com/docs/concepts/deployments/git)

## Updating a new proposal when it gets created

- When a proposal is submitted on-chain, it should show up in the list right away, however, the config can be updated with meta data that isn’t available on-chain + targets and calldatas.
    - [https://github.com/element-fi/council-kit/tree/main/apps/council-ui#adding-new-proposal-data](https://github.com/element-fi/council-kit/tree/main/apps/council-ui#adding-new-proposal-data)