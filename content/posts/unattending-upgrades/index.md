+++
date = '2026-11-23T14:22:53Z'
draft = false
title = 'Unattending Upgrades'
+++

My server sits alone in my desk, security issues are coming in but updates are hanging. It is really a sad sight, it's time to not to deal with it. It can deal with itself.

<!--more-->

# Setup

Like every lazy person I run **Debian** on my server, and I'm indeed very satisfied with it and myself as well. As for most of things (that matters (at leas in the eyes of the _Debian Technical Committee_)) there is a package to update a server automatically. It takes an installation and a service start.

```shell
sudo apt install unattended-upgrades
systemctl status unattended-upgrades
```

Of course it is not all that takes, we need to configure it. We need to allow the automatic **updates**, which will fetch the updated package information and set up the automatic **upgrade**, which will upgrade said packages.

The following configuration yields one update and one upgrade per day, very nice.

```shell
cat /etc/apt/apt.conf.d/20auto-upgrades
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

For configuring the upgrade itself it is advisable to copy the config file with the name the follows the original in alphabetical order. The order is important because the last set values will be applied, so this way we have the original configuration for reference and our own for override.

```shell
cp /etc/apt/apt.conf.d/50unattended-upgrades /etc/apt/apt.conf.d/51unattended-upgrades-local
```

There are two important parts that I want to highlight. Setting up the source that we want to automatically upgrade from, I prioritize **security upgrades** and upgrading **docker** from a **third-party repository**. In the example `distro_codename` stands for the release name of the Debian distro, for example `trixie`.

```shell
Unattended-Upgrade::Origins-Pattern {
    "origin=Debian,codename=${distro_codename},label=Debian-Security";
    "origin=Debian,codename=${distro_codename}-security,label=Debian-Security";
    "origin=Docker,codename=${distro_codename}";
};

Unattended-Upgrade::Automatic-Reboot "false";
```

Another thing I set up is the disabling of **automatic reboot**. It is a physical machine with an **encrypted disk** so it need manual intervention, we will address this problem later. Other than that, letting a VPN reboot would be acceptable for my use-case.

For applying the changes, have you tried to turn it off and on again?

```shell
sudo systemctl daemon-reload
```

## Big Brother Mode

Testing and monitoring must not be neglected!

We can initiate a **dry run** to check out the output, without changing the state of the machine. Also without `--dry-run` flag, we can run it manually. Both very, very useful.

```shell
sudo apt update
sudo unattended-upgrade --dry-run --debug
```

We can check the service schedules, when the next runs are and when the last ones happened.

```shell
systemctl list-timers 'apt-daily*'
```

`apt-daily.timer` runs `apt update`, `apt-daily-upgrade.timer` runs `unattended-upgrades`

And we can check the output of the scheduled runs as well.

```shell
journalctl -u apt-daily.service -u apt-daily-upgrade.service
```

Or `unattended-upgrades` own logs

```shell
/var/log/unattended-upgrades/unattended-upgrades.log
/var/log/unattended-upgrades/unattended-upgrades-dpkg.log
```

Ooor every installed package in `apt` history:

```shell
grep -A4 'unattended-upgrade' /var/log/apt/history.log
```

## Reboot Scandal

So it is time to address the reboot situation, after some experimentation, for the time I landed on using **soft-reboot**. That will avoid the encryption block but restart process. The only real downside is that it does not loads the new **kernel**. I've tried to set up **kexec** for loading new kernel in memory, but I will more time with that tool, so far the processes did not started after a new kernel got loaded.

```shell
sudo ln -sf /usr/lib/systemd/system/soft-reboot.target /etc/systemd/system/reboot.target
```

For the most convenient solution, I made **soft-reboot**, the default `reboot.target`, and switched on `Unattended-Upgrade::Automatic-Reboot` for `unattended-upgrades`.

```shell
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-WithUsers "true";
Unattended-Upgrade::Automatic-Reboot-Time "03:00";
```

The effect of this setup may need some explanation. The `unattended-upgrades` package will only reboot if it is needed because of a package, the **apt** package manager will put a file for signaling this `/var/run/reboot-required`. Also the reboot will happen even if someone is logged in and it is timed to 3 am.
