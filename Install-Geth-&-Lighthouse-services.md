To run Rocket Pool "Native Mode" we need to run all the services ourselves just like as if we were a solo staker ;) 

## Execution Client => Geth
1. `sudo useradd -r -s /sbin/nologin execution-chain`
1. `sudo mkdir -p /home/execution-chain/.ethereum`
1. `sudo chown -R execution-chain:execution-chain /home/execution-chain/`
1. `sudo vi /etc/ethereum/execution-chain.conf`

        ARGS="--datadir /home/execution-chain/.ethereum \
        --mainnet \
        --metrics \
        --metrics.expensive \
        --pprof \
        --http \
        --authrpc.jwtsecret=/etc/ethereum/jwtsecret"
1. `sudo vi /usr/lib/systemd/system/execution-chain.service`

        [Unit]
        Description=Ethereum geth client daemon by The Ethereum Foundation
        After=network.target

        [Service]
        EnvironmentFile=/etc/ethereum/execution-chain.conf
        ExecStart=/usr/bin/geth $ARGS
        Restart=always
        User=execution-chain
        KillSignal=SIGTERM
        TimeoutStopSec=600

        [Install]
        WantedBy=multi-user.target
1. `sudo systemctl daemon-reload`
1. if the service is not already running and enabled on startup: `sudo systemctl enable --now execution-chain`
1. if you ever with to watch the logs `sudo journalctl -u execution-chain -b -f`

## Consensus Client => Lighthouse
1. `sudo useradd -r -s /sbin/nologin consensus-chain`
1. `sudo mkdir -p /home/consensus-chain/.ethereum`
1. `sudo chown -R consensus-chain:consensus-chain /home/consensus-chain/`
1. `sudo vi /etc/ethereum/consensus-chain.conf`

        ARGS="beacon \
        --network mainnet \
        --datadir /home/consensus-chain/.ethereum \
        --eth1 \
        --http \
        --metrics \
        --execution-endpoint http://127.0.0.1:8551 \
        --builder http://127.0.0.1:18550 \
        --execution-jwt /etc/ethereum/jwtsecret \
        --checkpoint-sync-url https://beaconstate.ethstaker.cc \
        --prune-payloads false"
1. `sudo vi /usr/lib/systemd/system/consensus-chain.service`

        [Unit]
        Description=Lighthouse Consensus chain daemon
        After=network.target

        [Service]
        EnvironmentFile=/etc/ethereum/consensus-chain.conf
        ExecStart=/usr/bin/lighthouse $ARGS
        Restart=always
        User=consensus-chain

        [Install]
        WantedBy=multi-user.target
1. `sudo systemctl daemon-reload`
1. if the service is not already running and enabled on startup: `sudo systemctl enable --now consensus-chain`
1. if you ever with to watch the logs `sudo journalctl -u consensus-chain -b -f`

## Validator Client => Lighthouse
Some of these things will not work until rocket pool home folders & wallet are set up
1. `sudo useradd -r -s /sbin/nologin validator`
1. `sudo mkdir -p /home/validator/.ethereum`
1. `sudo chown -R validator:validator /home/validator`
1. `sudo vi /etc/ethereum/validator@rocketpool` 

        ARGS="validator \
        --network mainnet \
        --datadir /home/rocketpool/data/validators/lighthouse \
        --graffiti \"Hello World!\" \
        --init-slashing-protection \
        --enable-doppelganger-protection"
   * **note _fee-recipient_ is in a seperate conf file**
   * we are setting up to run multiple validators if we want
1. `sudo vi /lib/systemd/system/validator@.service`

        [Unit]
        Description=Lighthouse Validator %I
        After=network.target

        [Service]
        EnvironmentFile=/etc/ethereum/validator@%i
        EnvironmentFile=/home/%i/data/validators/rp-fee-recipient-env.txt
        ExecStart=/usr/bin/lighthouse $ARGS --suggested-fee-recipient ${FEE_RECIPIENT}
        Restart=always
        User=validator

        [Install]
        WantedBy=multi-user.target
1. `sudo systemctl daemon-reload`
1. if the service is not already running and enabled on startup: `sudo systemctl enable --now validator@rocketpool`
1. if you ever with to watch the logs `sudo journalctl -u validator@rocketpool -b -f`