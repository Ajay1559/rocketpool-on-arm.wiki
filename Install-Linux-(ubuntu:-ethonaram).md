## Quick Start: Follow the steps [here](https://ethereum-on-arm-documentation.readthedocs.io/en/latest/quick-guide/about-quick-start.html)
   1. Get your hardware (pi 4 8GB/16GB MicroSD/2TB USB 3.0 SSD/etc.)
   1. Download and flash the Image into a MicroSD card
   1. Connect the SSD and the Ethernet Cable & Power on the device
   1. let it run for at least 15min to an hour
      * run updates `sudo apt update && sudo apt list --upgradable`
         * `sudo apt upgrade -y`
      * update hostname `hostnamectl set-hostname [new_hostname]` or `sudo vi /etc/hostname`
      * update timezone `timedatectl set-timezone [America/New_York]` or `sudo rm -rf /etc/localtime && sudo ln -s /usr/share/zoneinfo/[target_timezone] /etc/localtime`

## SSH setup
### Generate keys
1. generate Ed25519 ssh key
   * `ssh-keygen -t ed25519 -C "[your_email_here]"`
   * `ssh-copy-id -i $HOME/.ssh/id_ed25519.pub username@node.ip.address`
      * OR add/create file _/home/ethereum/.ssh/authorized_keys_
1. sudo vi _/etc/ssh/sshd_config_
   * `Port [random_port_#]`
   * `PasswordAuthentication no`
   * `PermitRootLogin no`
   * `KbdInteractiveAuthentication no` (Replaced **ChallengeResponseAuthentication**)
   * `ChallengeResponseAuthentication no` (Depricated)

### SSH Config file
* HowTo use [ssh config file](https://linuxize.com/post/using-the-ssh-config-file/)
* `touch ~/.ssh/config`
* `chmod 600 ~/.ssh/config`
### _~[user]/.ssh/config_:
    Host [target_name]
        HostName 192.168.x.x

    Host *
        User [username]
        Port [random_port_#]
        IdentityFile ~/.ssh/id_ed25519

## SSH Tunnels with systemd
* HowTo use [ssh tunnels](https://linuxize.com/post/how-to-setup-ssh-tunneling/)
* HowTo [ssh tunnel as systemd service](https://gist.github.com/drmalex07/c0f9304deea566842490)

* `ss -ltnp`

### _/etc/systemd/system/secure-tunnel@.service_:
    [Unit]
    Description=Setup a local tunnel to %I
    After=network-online.target

    [Service]
    EnvironmentFile=/etc/default/secure-tunnel@%i
    ExecStart=/usr/bin/ssh -o ServerAliveInterval=60 -o ExitOnForwardFailure=yes -nNT -L ${LOCAL_PORT}:localhost:${REMOTE_PORT} ${TARGET}
    Restart=always
    RestartSec=10
    User=ethereum

    [Install]
    WantedBy=multi-user.target

### _/etc/default/secure-tunnel@{target_name}_:
    TARGET=[target_name]
    LOCAL_PORT=[port]
    REMOTE_PORT=[port]
***

* lighthouse -> geth: The default port is 8551
* validator -> geth: The default port is 8545
* validator -> lighthouse: The default port is 5052
* beacon -> mev: The default port is 18550

### Overclocking Pi
* https://docs.rocketpool.net/guides/node/local/prepare-pi.html#overclocking-the-pi
### Securing the node
* https://docs.rocketpool.net/guides/node/securing-your-node.html
* https://github.com/imthenachoman/How-To-Secure-A-Linux-Server
