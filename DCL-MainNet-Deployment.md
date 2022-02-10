## Summary

**This is WIP**

DCL is in a better position regarding DDoS protection comparing to public Cosmos networks.

DCL is a permissioned network consisting of quite a limited set of trusted or semi-trusted nodes (validators and observers), and we don't require to make all the nodes public to anyone in the world (a company may make its nodes accessible to that company applications only).
But Cosmos public networks are permisionless meaning that it may have any number of nodes, and that nodes need to be public for anyone in the world.

Moreover, DCL nodes do not compete for proposing the blocks, they don't play to "game of stake". There is no tokenomics in the permissioned DCL network (at least so far). So, if one node dies or unavailable for some time, this is not a catastrophe. A Node Admin can fix and repair it. But a crashed/non-available node can be a problem in a staking-based network (Cosmos), as the node can not propose new blocks, and may lost the "clients" (delegators) and their tokens.

In other words, DCL is more collaborative, while staking-based networks (like Cosmos) usually consist of competitive entities. 

### Options for Validators

All options assume that the validator node is not public and accepts incoming connections from trusted validators and observers only (see Options for network protection)

* Option 1: Cloud, no HSM
  * Option 1A: no Sentry, private keys and secrets at the Validator machine
  * Option 1B: with Sentry, private keys and secrets at the Validator machine
  * Option 1C: no Sentry, private keys and secrets are not at Validator machine (tmkms, HashiCorp Vault)
  * Option 1D: with Sentry, private keys and secrets are not at Validator machine (tmkms, HashiCorp Vault)
* Option 2: Physical machine, HSM, with Sentries

### Recommended Options for DCL 1.0

Option 2 (Physical machine, HSM, with Sentries) or Option 1B (Cloud, no HSM, with Sentry, private keys and secrets at the Validator machine).
![DCL Deployment](https://github.com/zigbee-alliance/distributed-compliance-ledger/blob/master/docs/deployment-detailed.png)

**Why use Sentries:**

* Harder to DDoS the real Validator node (in case malicious Validators present)
* Hides real Validator node's IP, so harder to attack a real validator
* Can support HSM and Validators at physical machines w/o access to Internet (if not from beginning, then HSM support can be added in future)
* Public Sentries are essentially Observers, so no need for more Observers
* Can potentially auto-scale Sentry nodes (create new Sentries when attack is detected)
    * though it's not that simple, see https://kb.certus.one/peers.html#sentry-auto-scaling

**Why use separate KMS for Validator Keys:**

* Security best practice: do not keep secrets at Validator machine, so that if Validator is compromised, secrets are not accessed
* In particular, helps to prevent double-signing by Validators (see https://kb.certus.one/hsm.html#double-signing)
* Please note though, that double signing is not that critical for DCL comparing to permissionless proof-of-stake networks (Cosmos). In DCL nodes don't have any tokens and don't manage public reputation and clients. So, if a node tries to double sign, it will be just slashed (removed from the network). Later on Node Admins and Trustees can investigate what was the reason.

**Why use HSM for Validator Keys:**
* The most secure key management
* Not that critical for DCL comparing to permissionless proof-of-stake networks (Cosmos), see the previous Item.

### Options for the network protection (Trust Link between Private Sentries)

https://kb.certus.one/peers.html#private-nodes

**Note1:**  Option 1 (firewall) is expected to be applied in some way in any case as part of DDoS mitigation strategy.
So, the main benefit of the P2P VPN is an additional level of encryption (in addition to Tendermint P2P auth encryption). 

**Note2:** Although some unification is desired, every pair of nodes (peers) may independently decide how they create a trusted link: if this is a wireguard, site-to-sire vpn, or just firewall whitelisting (no additional encryption).

* Option 1: **no VPN, just whitelist/blacklist via firewall rules**
  * pros:
    * Seems enough and quite easy to do since
      * We can expect/assume that all IPs are static
      * We don't need encryption at IP level, as auth encryption will be done on [Tendermint P2P](https://docs.tendermint.com/master/spec/p2p/peer.html) level in any case
        * Done in for example [link](https://docs.google.com/document/d/e/2PACX-1vQXb1kd0zqYT8K4B4XYb-lrlfRIuPDXsgiTjj94gDOjw3ezEUAtjvxR8yfbKJypmioKeGRrhkLCtZog/pub), Sections 6.6 and 6.7
    * no additional cost (cloud providers)
    * no additional resources (gateways)
  * cons:
    * there might be some concerns in Tendermint P2P auth encryption (one may don't trust Tendermint's implementation)
* Option 2: **IPSec site-to-site VPN (Cloud providers)**
  * pros:
    * managed VPN gateway resources (highly available)
    * IPSec - old, trusted technology
    * IPSec encryption best practices (certificates, their rotation, key exchange IKEv2)
    * mature service (access control, configuration automation)
  * cons:
    * p2p cross-cloud connections will require VPN-to-VPN configuration which is not a straightforward thing even if a documentation is good [e.g. Google to AWS](https://cloud.google.com/architecture/build-ha-vpn-connections-google-cloud-aws)
      * A single connection routine with additional resources (gateways), even if they are managed for HA
      * Plus multiple VPN connections per a cloud (gateway)
      * Plus additional firewall rules
      * Certificates management
      * Additional costs:
        * E.g. [AWS pricing](https://aws.amazon.com/vpn/pricing/):
          * Site-to-Site VPN connection fee (per hour)
          * Data transfer fee (per Gb)
          * (optionally) accelerated connection and data transfer fees
* Option 3: **[WireGuard](https://www.wireguard.com/) P2P VPN**
  * pros:
    * Encryption
    * easy to [install](https://www.wireguard.com/install/) (part of Linux, FreeBSD, Android kernels, Windows ...) and [configure](https://www.wireguard.com/quickstart/), in short:
      * each peer
        * installs the package
        * creates net interface (`ip link add...`) assign an address and with a mask (`ip address add...`)
        * creates pub/priv pair of keys (`wg genkey` and `wg pubkey`)
      * peers share the pubkeys along with endpoint and private (local) IPs assigned to the created interfaces
      * each peer:
        * for each (other) peer create a record (pubkey, private IP, endpoint IP) in the [configuration file](https://git.zx2c4.com/wireguard-tools/about/src/man/wg.8) and applies using command `wg setconf`
        * makes the net interface up (`ip link set up`)
        * configures nodes to send to the private IPs (wireguard will route encrypted packets that to corresponded public endpoints)
    * fast (e.g. [vs OpenVPN](https://vladtalks.tech/vpn/is-wireguard-faster-than-openvpn), [some IPSec comparison](https://www.netgate.com/blog/wireguard-in-pfsense-2-5-performance))
    * Real p2p (full mesh)
    * additional protection:
      * keys are coupled with IPs and this is acting as a firewall
      * some other [DDoS mitigation logic](https://www.wireguard.com/protocol/)
    * No additional cost
    * not a big codebase (~4000 lines) so security audit more real than for other protocols
      * e.g. [A Cryptographic Analysis of the WireGuard protocol](https://books.google.com/books?id=UKJfDwAAQBAJ&pg=PA3&redir_esc=y#v=onepage&q&f=false) by researchers Benjamin Downling and Kenneth G. Paterson
  * cons:
    * Young technology
      * but [Linus Torvalds](https://lists.openwall.net/netdev/2018/08/02/124) accepted it (with a preference to OpenVPN and IPSec) and other known good developers work around the technology (e.g. [tailscale](https://github.com/orgs/tailscale/people) project)
    * known (self-realized) [trade-offs](https://www.wireguard.com/known-limitations/) (but likely no stoppers)
  * [comparison to IPSec and OpenVPN](https://www.ivpn.net/pptp-vs-ipsec-ikev2-vs-openvpn-vs-wireguard/)
* Option 4: **[tinc](https://www.tinc-vpn.org/) P2P VPN**
  * Mentioned as an option in https://docs.tendermint.com/master/spec/p2p/node.html#validator-node for validators that trust each other (actually our DCL case)
  * pros:
    * May handle IP changes better (?)
    * no additional cost and resources
  * cons:
    * one more VPN protocol: had some vulnerabilities in the past, not often releases, likely no deep security audit in the past
    * requires additional SW that we need to trust
    * May be more tricky for configuration, especially in heterogeneous environment (different cloud providers etc.)


### Options for Nodes Discovery

* Persistent peers between all Validators (or private Sentries if Validator is behind a Sentry Node)
  * This is how our current TestNet is deployed
  * May need to maintain and update the list of peers
* One or multiple Seed  nodes that all nodes use for discovery. The node can be managed by CSA for example.
  * All nodes have to trust and rely on that seed node
* Every Validator starts up its own Seed Node

### Options for Account Keys
- See https://docs.cosmos.network/master/run-node/keyring.html#available-backends-for-the-keyring
- Ledger Nano is supported (though not tested):
  - https://hub.cosmos.network/main/resources/ledger.html#gaia-cli-ledger-nano: replace `gaia` by `dcl` there.

## Details

### Goals

1. DDoS Protection
2. Private Key and secrets security
3. Trusted relationship (can trust query results, no MITM)
4. Health and monitoring
5. Stability and performance
6. High Availability and scalability

### 1. DDoS Protection

#### 1.1 General notes

* there are numerous types of attacks: e.g. on different OSI levels, long-lived, highly distributed (some references: [wiki](https://en.wikipedia.org/wiki/Denial-of-service_attack#Advanced_persistent_DoS), [cloudflare.com](https://www.cloudflare.com/learning/ddos/what-is-a-ddos-attack/) ) ...
* cloud providers accomplish well with layer 3 and 4 attacks mitigation and provides a service for other more sophisticated attacks
  * e.g. AWS:
    * [AWS Shield](https://aws.amazon.com/shield/): is active by default (at no additional charge) for all users and mitigates layer 3 and 4 attacks
    * for some fee additional protection (AWS Shield Advanced) is provided to help with more sophisticated attacks including [layer 7 attacks](https://aws.amazon.com/about-aws/whats-new/2021/12/aws-shield-advanced-application-layer-ddos-mitigation/)
    * a [list of additional techniques](https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/mitigation-techniques.html) will help to make that even better 
  * Google Cloud:
    * [Google Cloud Armor](https://cloud.google.com/armor) a dedicated service
* firewall rules is a good way but only a part and not sufficient to mitigate all possible (known) types of attacks
* the same for embedded CosmosSDK/Tendermint protection logic: it allows to prevent mostly application level attacks only
  * Only valid txns are broadcasted to other nodes
  * Read requests are not broadcasted to other nodes
  * Tendermint/Cosmos TPS is quite high
  * Need to attack a lot of ONs
  * Possible to not allow random ONs to be connected to your ON
* Cosmos SDK targets of attacks:
  * p2p connections
  * client connections (client service)
* Conclusions (mitigation directions):
  * (in case of cloud) don't ignore cloud provider anti-DDoS services and consider non-free ones as well
  * separate client and p2p channels (so p2p would continue to work even if all client services are down) and protect with different set of techniques
  * hide validators from the public as the most important part of the system, so even if all public relays are down (are being restarted to back online) validators are still healthy and doesn't require recovery

#### 1.2 Recommendations

* [MUST] Cloud-specific DDoS protection for Sentry and Validation nodes
* [MUST] Sentry Nodes
  * Optional if Validators deployed at the Cloud
  * Must-have for Validators deployed in a Data Center
  * Not must-have for permissioned network (as DCL) unlike permissionless networks (as Cosmos)
  * Can give additional protection for Validator nodes.
  * Can hide Validator node's IP address.
  * Two types of Sentries
    * Private (not publicly available as Validators without Sentries) connected to other Sentries/Validators only
    * Public - Observers
* [MUST] Network protection (Trust Link between Validators and/or Private Sentries)
  * No Public Validator nodes and Sentries (Validators/Sentry nodes allow incoming connections from other Validators/Sentries nodes only)
  * https://kb.certus.one/peers.html#private-nodes
  * VPN/IPSec/WireGuard between Sentries/Validators. See https://docs.tendermint.com/master/spec/p2p/node.html#sentry-node
  * Firewall rules to blacklist/whitelist validators and observers
* [SHOULD] Stateful firewall and Network (TCP) Load Balancers - move DDoS closer to the providers edge 
    * https://kb.certus.one/peers.html#running-outbound-only-nodes
    * https://www.cloudflare.com/products/cloudflare-spectrum/
    * https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-rules-engines.html


### 2. Private Keys and secrets security
* [MUST] Proper keyring backend for user account keys
  * https://docs.cosmos.network/master/run-node/keyring.html#available-backends-for-the-keyring
* [SHOULD] Do not hold Validator private keys at the Validator Machine
  * https://github.com/iqlusioninc/tmkms
  * https://docs.tendermint.com/master/nodes/remote-signer.html
* [SHOULD] HSM for Validator Keys
  * YubiHSM2 for example
  * It's possible to use software one, but not recommended for production
  * AWS CloudHSM is not an option as it doesn't support ed25519 (which is default for Cosmos apps)
* [SHOULD] HashiCorp Vault for secrets


### 3. Trusted relationship

* [MUST] gRPC/REST over HTTPS (not HTTP)
* [MUST] Tendermint RPC over HTTPS (not HTTP)
* [MUST] Clients connect to trusted Observer nodes only. If there is no trusted Observer to connect to, clients should use Tendermint RPC queries and verify proofs via light client
     * There is support for Light Client Proxy Node, so that clients can run a Proxy node, send all RPC queries to that Proxy, and the Proxy will verify the proofs automatically.

#### 3.1 TLS support

* TLS 1.3 is supported by Tendermint RPC and CLI client (it uses the endpoint)
  * Note. there is no way to config CLI to work with self-signed certificate (e.g. for testing purposes)
* TLS is not supported by gRPC/REST endpoints (see [details](https://github.com/zigbee-alliance/distributed-compliance-ledger/issues/100#issuecomment-1029856540))

Thus, **DCL (CosmosSDK/Tendermint) node doesn't have full TLS support and we need here a reverse proxy** with [SSL termination](https://en.wikipedia.org/wiki/TLS_termination_proxy).
Options:

* Option 1:
  * **reverse proxy on each edge DCL node** (e.g. [nginx](https://docs.nginx.com/nginx/admin-guide/security-controls/terminating-ssl-http/))
  * pros:
    * most secure: proxy communicates with the node process directly (localhost), unencrypted traffic between proxy and the backend is not visible
  * cons:
    * more securing efforts: more secrets to manage on each machine
    * additional configuration routine (proxy installation and configuration)
    * additional point of failure, node would become unresponsive even if the validator process is healthy
* Option 2:
  * **dedicated node with a reverse proxy** for each edge DCL node
  * pros:
    * no noticeable ones
  * cons:
    * the same as for Option 1
    * plus proxy - DCL node unencrypted connection requires additional securing efforts
      * but likely not so much in cloud VPC environment
* Option 3:
  * **cloud resource**: cloud providers usually provide few options to implement a reverse proxy pattern
  * pros:
    * certificate management is easy and secure (e.g. [AWS ACM](https://aws.amazon.com/certificate-manager/))
    * quite straightforward configuration in one place
      * no need to add a certificate on each server
      * no need to install and configure proxy server on each node as well
    * unencrypted communication with DCL node might be considered as secure enough (as a cloud provider declares)
    * cloud resources can be made highly available so no additional point of failure is introduced
  * cons:
    * additional cost (**TODO** real numbers)
  * sub-options:
    *  AWS: [docs](https://aws.amazon.com/blogs/architecture/serving-content-using-fully-managed-reverse-proxy-architecture/)
        * The [AWS Amplify Console](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html) offers a [rewrites and redirects](https://docs.aws.amazon.com/amplify/latest/userguide/redirects.html) feature:
            *  the simplest to setup and manage
            * but with higher volumes of outgoing traffic this can get expensive
        * [Amazon API Gateway](https://aws.amazon.com/api-gateway/) ’s [REST API type](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-rest-api.html) allows users to setup [HTTP proxy integrations](https://docs.aws.amazon.com/apigateway/latest/developerguide/setup-http-integrations.html)
            * higher customization degree (comparing to Amplify Console)
            * pricing is based on the number of API calls as well as any external data transfers. External data transfers are charged at the EC2 data transfer rate
        * [Amazon CloudFront](https://aws.amazon.com/cloudfront/)  is able to route incoming requests by configuring its [cache behavior](https://docs.aws.amazon.com/cloudfront/latest/APIReference/API_CacheBehavior.html) rules
            * integration with [AWS Lambda@Edge](https://aws.amazon.com/lambda/edge/) functions helps to make it highly customizable
            * offers most control over caching behavior and customization
            * Amazon CloudFront is charged by request and by Lambda@Edge invocation. The data traffic out is charged with the CloudFront regional data transfer out pricing
        * (additionally) [Application Load Balancer](https://aws.amazon.com/elasticloadbalancing/application-load-balancer/)
            * it only supports static targets (fixed IP address), no dynamic targets (domain name) but it might be ok for our case

### 4. Health and monitoring

* [SHOULD] Monitor performance: prometheus
* [SHOULD] Monitor logs: ELK stack


#### 4.1 Performance (metrics) monitoring

*   what
    *   **server metrics**:
        *   CPU usage
        *   memory usage
        *   disk utilization
        *   network performance
        *   IO performance
    *   **application metrics**:
        *   metrics endpoints exposed by cosmos-sdk
            *   blocks:
                *   good ones / missed / missed rate (%)
                *   time perspective: all time / 1w / 1d / 1h
                *   current block height:
                    *   sentries
                    *   validators
            *   validator / KMS performance
                *   sync latency
                *   sign latency
                *   signatures per minute
            *   number of peers
    *   ??? RPC endpoints (to provide supplemental data regarding the networks)
*   how
    *   tools:
        *   external monitor (e.g. cloud provided) (mostly for server metrics)
        *   Option 1:
            *   [Prometheus](https://github.com/prometheus/prometheus), [Grafana](https://github.com/grafana/grafana) and [Influxdb](https://github.com/influxdata/influxdb)
    *   notes:
        *   HA setup should be considered
        *   monitor (Prometheus) should be monitored itself (e.g. by cloud service)
        *   alerts for:
            *   downtime (e.g. more than 1 min)
            *   ...
*   **TODO**
    *   explore more metrics to consider
    *   explore and define metrics thresholds
    *   work on tools options

#### 4.2 Logs monitoring

*   what
    *   **application logs**
    *   **system logs**
    *   **authentication logs**
*   how:
    *   tools:
        *   Option 1:
            *   [ELK](https://github.com/elastic)
        *   Option 2:
            *   [fluentd](https://github.com/fluent/fluentd) (instead of Logstash) with ELK
                *   some comparison links: [by logz.io](https://logz.io/blog/fluentd-logstash/), [by openlogic.com](https://www.openlogic.com/blog/fluentd-vs-logstash)
    *   notes:
        *   logs are pushed to a high-availability queuing service
        *   log processor (Fluentd or Logstash) pops, parses, tokenizes, indexes and stores in a search engine (e.g. Elasticsearch)
        *   alerts may be triggered on specific phrases (e.g. `CONSENSUS FAILURE` or `Disk Full`)
        *   debugging facilities
*   **TODO**
    *   explore and prepare a map: `phrase-event`
    *   list of events for alerts
    *   list of events for debugging
    *   work on tools options

### 5. Stability and performance

* [MUST] Recommended config
    * disable PEX for private nodes
    * adjust timeouts
* [SHOULD] State-Sync for new Nodes
* [SHOULD] Seed Nodes for peer discovery??

### 6. High Availability and scalability

* [SHOULD] Multiple Observers (Sentries)
* [SHOULD] Load Balancers for Observers (Public Sentries)


## References

* https://docs.tendermint.com/master/nodes/
* https://docs.google.com/document/d/e/2PACX-1vQXb1kd0zqYT8K4B4XYb-lrlfRIuPDXsgiTjj94gDOjw3ezEUAtjvxR8yfbKJypmioKeGRrhkLCtZog/pub
* https://kb.certus.one/
* https://medium.com/@kidinamoto/tech-choices-for-cosmos-validators-27c7242061ea
* https://medium.com/@kidinamoto/key-management-choices-for-cosmos-validators-29b910af23c0
* https://medium.com/@kidinamoto/setup-cosmos-validator-relay-network-6b6e63661100