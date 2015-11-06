1. [Supported Software](#supported-software)
2. [Network](#network)
3. [Users](#users)
4. [Git](#git)

### Supported Software
**OS**: CentOS 6.5 and 6.6 have been tested thoroughly, specifically with [my CentOS kickstart](http://rnelson0.com/2014/04/18/kickstart-your-centos-template/). Other Linux distributions may work. Please report any successes or failures via issues. Unless otherwise stated, all nodes are assumed to be CentOS 6.5.

**Puppet**: Tested with Puppet 3.7.3. Your OS templates should all include puppet.

**mod_passenger**: You or your distribution must provide `mod_passenger` for the Puppet master. Many distributions provide a package through their own or ancillary repositories. For Red Hat EL/CentOS 6, **mod_passenger has been removed from the EPEL!** You may use [Phusion's repository and package](https://www.phusionpassenger.com/library/install/apache/install/oss/el6/), though it would require disabling SELinux or upgrading to a non-standard kernel of 2.6.39 or higher (see [Issue #53](https://github.com/puppetinabox/controlrepo/issues/53) for more details).

### Network
The lab includes sample data and dns zone files describing 10.0.0.0/24. The DNS suffix is *example.com*. The following IP assignments are suggested and should be configured in your OS templates:

  * 10.0.0.1 - default gw (user provided)
  * 10.0.0.5 - puppet
  * 10.0.0.10 - build
  * 10.0.0.11 - phpmyadmin
  * 10.0.0.40 - mysql
  * 10.0.0.251 - tftp
  * 10.0.0.252 - yumrepo (CNAME yum)
  * 10.0.0.253 - dns
  * 10.0.0.254 - dhcp

You are encouraged to change the DNS suffix and IP assignments. The documentation will make use of the sample suffix and IPs, however.

### Users

In your OS template, set a known root password of sufficient complexity for your environment. During the initial puppet run, an additional non-privileged user will be created:

  * padmin: Pupp3tl4b

After the user is created on the first puppet run, you should use *padmin* rather than root.

An existing SSH key pair will be configured for *padmin*. The private key is available in [PuTTy (.ppk)](rsa key 20150105.ppk),
[OpenSSH (.openssh)](rsa key 20150105.openssh) or [Secure Shell/RFC4716 (.secsh)](rsa key 20150105.secsh) formats and the [rsa key 20150105.pub](public key) is stored [in hiera](https://github.com/puppetinabox/controlrepo/blob/d47d847ddf01c1df2532bb13462ce827b468808c/hiera/global.yaml#L6). You may also add your own or replace this existing key pair. Add the correct private key to your client to connect using pre-shared keys.

### Git

It is assumed the reader has familiarity with git and GitHub, such as how to
fork a repo; how to add ssh-keys for authentication; how to clone, commit, and
push changes. [GitHub.com](http://github.com) has many documents to help learn
git.
