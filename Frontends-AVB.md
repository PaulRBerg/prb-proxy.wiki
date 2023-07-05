Integrating your frontend application with the prb-proxy can be effectively accomplished by querying the subgraph. The corresponding subgraph can be found [here](https://thegraph.com/hosted-service/subgraph/sablier-labs/prb-proxy-goerli).

The subgraph monitors the registry, deployment of the  proxies, and their events such as `execute`, as well as the installation and uninstallation of plugins.

Here are some examples:

```typescript
const getProxy = gql(/* GraphQL */ `
{
  proxies {
    id
    address
    plugins {
      id
    }
  }
}
`);

const getAction = gql(/* GraphQL */ `
{
  actions(orderBy: timestamp, orderDirection: desc) {
    id
    category
    proxy {
      id
    }
  }
}
`);

const getProxy_ByOwner = gql(/* GraphQL */ `
{
  proxies(where:{owner:"0x0000000000000000000000000000000000000000"}){
    id
    address
  }
}
`);
```