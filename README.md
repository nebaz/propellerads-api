# propellerads.com API Integration

## Installation

To use the library, install it through [npm](https://npmjs.com)

```shell
npm install --save propellerads-api
```

## Get API token here
* https://partners.propellerads.com/profile/api

## Usage
    const PropellerAdsApi = require('propellerads-api');
    const api = new PropellerAdsApi(token);
    let balance = await api.getBalance();

## API
* getCampaigns(): Object
* getCampaign(Int campaignId): Object
* getBalance(): Object
* campaignsPlay(Array campaignId): Object
* campaignsStop(Array campaignId): Object
* updateCampaign(Int campaignId, Object body): Object
* updateCampaignUrl(Int campaignId, String url): Object
* getCampaignRate(Int campaignId): Object
* setCampaignRate(Int campaignId, Int amount, Array countries): Object
* getStatistics(Object params): Object
* apiRequest(action, method, body) - native api request
