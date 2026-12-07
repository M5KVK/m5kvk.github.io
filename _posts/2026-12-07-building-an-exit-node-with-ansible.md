---
title: Building an exit node using ansible and debops
date: 2026-12-07 18:39
categories: [Remote Shack]
tags: [ remote, ansible, debops, wireguard ]
---
![Debops logo](/assets/img/debops_logo.png)
This is a follow on from [this post]({% post_url 2026-12-06-rebuilding-the-exit-node-to-reduce-latency %}).

As mentioned elsewhere, I am a great fan of using [ansible](https://ansible.com)
to manage the configuration of the many servers that collectively
comprise my Home Lab.
On top of Ansible, I use the excellent [Debops](https://debops.org) as this
adds a wrapper around Ansible to deliver a comprehensive set of tools for [Debian](https://debian.org) based servers.

The main advantage of using Ansible and Debops is that I can rebuild,
or reconfigure, 
a server with only two commands. 
Assuming I have `ssh` access to an account with `sudo` privileges on the server
I can run:

    debops run bootstrap -l <servername>
    debops run site -l <servername>

and end up with a fully configured server.

`bootstrap` and ``site` are ansible *playbooks* that call other playbooks to:
- secure the server;
- ensure all the software is up to date;
- enable automatic installation of security updates;
- set up some accounts;
- install various software packages;
- configure a full Public Key Infrastructure to create certificates; and,
- etc, etc.

If I need to change something, e.g. the firewall rules, I can run a single playbook;
such as:

    debops run service/ferm -l <server-name>

In my case, I have added some additional *services* and *roles* to manage features not included in the standard Debops distribution:

- [wireguard](https://wireguard.com)
- [AllStarLink3](https://allstarlink.org)
- [Xrouter](https://wiki.oarc.uk/packet:xrouter)

They're pretty basic, but they do the job.

I won't go into the details of Debops as they are described in detail on the [Debops site](https://debops.org).

In the case of my exit node, I configure:
- [Apache](https://www.apache.org)
- Wireguard
- [Ferm](http://ferm.foo-projects.org)

I won't post the configs on here because they'll quickly become out-dated, but the only one with any complexity is the one for ferm.
If anybody wants the current versions, let me know.
