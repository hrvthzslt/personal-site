+++
date = '2026-11-23T14:22:53Z'
draft = false
title = 'Unattending Upgrades'
+++

My server sits alone on my desk, security issues are coming in but updates are hanging. It is really a sad sight, it's time to not deal with it. It can deal with itself.

<!--more-->

# Setup

Like every lazy person I run **Debian** on my server, and I'm indeed very satisfied with it and myself as well. As for most things (that matter (at least in the eyes of the _Debian Technical Committee_)), there is a package to update a server automatically. It takes an installation, the periodic APT timers invoke it.

```shell
sudo apt install unattended-upgrades
systemctl enable unattended-upgrades
```

Of course that is not all it takes, we need to configure it. We need to allow the automatic **updates**, which will fetch the updated package information and set up the automatic **upgrade**, which will upgrade said packages.

The following configuration yields one update and one upgrade per day, very nice. The exact run times are determined by the systemd timers and may be randomized.

```shell
cat /etc/apt/apt.conf.d/20auto-upgrades
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

For configuring the upgrade itself, it is advisable to copy the config file to a name that follows the original in alphabetical order. The order is important because the values set last will be applied, so this way we have the original configuration for reference and our own for override.

```shell
cp /etc/apt/apt.conf.d/50unattended-upgrades /etc/apt/apt.conf.d/51unattended-upgrades-local
```

There are two important parts that I want to highlight. The first is the sources we want to automatically upgrade from: I prioritize **security upgrades** and upgrading **docker** from a **third-party repository**. In the example, `distro_codename` stands for the release name of the Debian distro, for example `trixie`. The Docker rule matches packages whose repository has the `Docker` origin, it is not restricted to a package named `docker`.

```shell
Unattended-Upgrade::Origins-Pattern {
    "origin=Debian,codename=${distro_codename},label=Debian-Security";
    "origin=Debian,codename=${distro_codename}-security,label=Debian-Security";
    "origin=Docker,codename=${distro_codename}";
};

Unattended-Upgrade::Automatic-Reboot "false";
```

The other thing I disabled **automatic reboot**. It is a physical machine with an **encrypted disk** so it needs manual intervention, we will address this problem later. Other than that, letting a VPS reboot would be acceptable for my use case.

To apply the changes, have you tried to turn it off and on again?

## Big Brother Mode

Testing and monitoring must not be neglected!

We can initiate a **dry run** to check out the output, without installing packages. `apt update` does change the local package-list state. Also, without the `--dry-run` flag, we can run it manually. Both very, very useful.

```shell
sudo apt update
sudo unattended-upgrade --dry-run --debug
```

We can check the service schedules: when the next runs are and when the last ones happened.

```shell
systemctl list-timers 'apt-daily*'
```

`apt-daily.timer` runs `apt update`, and `apt-daily-upgrade.timer` runs the APT periodic upgrade script, which invokes `unattended-upgrade` when configured and due.

And we can check the output of the scheduled runs as well.

```shell
journalctl -u apt-daily.service -u apt-daily-upgrade.service
```

Or `unattended-upgrades`' own logs:

```shell
/var/log/unattended-upgrades/unattended-upgrades.log
/var/log/unattended-upgrades/unattended-upgrades-dpkg.log
```

Ooor the package transactions recorded in APT's history (subject to log rotation):

```shell
grep -A4 'unattended-upgrade' /var/log/apt/history.log
```

## Reboot Scandal

So it is time to address the reboot situation. After some experimentation, for the time being I landed on using **soft-reboot**. It avoids the encryption block but still restarts the processes. That is not a problem for me, and the server is my possession which is only an inanimate object without feelings or reason.

![You are an inanimate object](inanimate-object.png)

The important downside is that it does not load the new **kernel** or reset kernel state. I've tried to set up **kexec** for loading the new kernel into memory, but I will need more time with that tool, so far the processes did not start after the new kernel got loaded.


```shell
sudo ln -sf /usr/lib/systemd/system/soft-reboot.target /etc/systemd/system/reboot.target
sudo systemctl daemon-reload
```

For the most convenient solution, I made **soft-reboot** the default `reboot.target` and switched on `Unattended-Upgrade::Automatic-Reboot` for `unattended-upgrades`. This changes every normal `systemctl reboot` on the machine, not just reboots requested by `unattended-upgrades`.

```shell
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-WithUsers "true";
Unattended-Upgrade::Automatic-Reboot-Time "03:00";
```

The effect of this setup may need some explanation. The `unattended-upgrades` package will only reboot if it is needed because of a package: a package will put a file, `/run/reboot-required`, to signal this. Also, the reboot will happen even if someone is logged in, and it is timed to 3 am.

And also I'll reboot meself now.
