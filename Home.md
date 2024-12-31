# Welcome to the RocketPool on ARM wiki!
## This is all heavily based on existing extensive guides:
* https://ethereum-on-arm-documentation.readthedocs.io/en/latest/index.html
* https://docs.rocketpool.net/guides/node/native.html
* https://github.com/flashbots/mev-boost
* https://gist.github.com/0xobjectObject/f201f61eaf990f7d7da939d33a6c14a2

### We are making a few major assumptions here:
1. We are using [raspberry pi 4 8gb](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) hardware.
1. We are choosing [Geth (Go-Ethereum)](https://geth.ethereum.org/) as our execution client.
1. We are choosing [Lighthouse](https://lighthouse.sigmaprime.io/) as our consensus client.
1. We are running [Rocket Pool "Native" mode](https://docs.rocketpool.net/guides/node/native.html) (without docker).
1. We are choosing [Flashbots](https://www.flashbots.net/) for our MEV-boost relay.

## Guide Order
1. [Install Linux](https://github.com/Ajay1559/rocketpool-on-arm/wiki/Install-Linux-(ubuntu:-ethonaram)) on ARM
1. Install Services: [Full Node](https://github.com/Ajay1559/rocketpool-on-arm/wiki/Install-Geth-&-Lighthouse-services) or [Archive](https://github.com/Ajay1559/rocketpool-on-arm/wiki/Install-Erigon-&-Nimbus-services-(archive-mode))
1. [Configure Rocket Pool](https://github.com/Ajay1559/rocketpool-on-arm/wiki/Configure-Rocket-Pool)