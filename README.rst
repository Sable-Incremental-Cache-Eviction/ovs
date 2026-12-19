.. NOTE(stephenfin): If making changes to this file, ensure that the
   start-after/end-before lines found in 'Documentation/intro/what-is-ovs'
   are kept up-to-date.

==========================================
Open vSwitch with revalidation measurement
==========================================

This repository is Open vSwitch at commit `4f933301f0ed
<https://github.com/openvswitch/ovs/tree/4f933301f0ede28d33bd6943473a56d82d8b5096>`__
of the upstream master branch (February 2022, version 2.17.90), with changes
that log how long OVS takes to revalidate its megaflow cache.
`ovs-orchestrator <https://github.com/Sable-Incremental-Cache-Eviction/ovs-orchestrator>`__
builds this version and uses its logs as the iterative-revalidation baseline in
the evaluation of `Sable <https://github.com/Sable-Incremental-Cache-Eviction/sable>`__.

The changes are listed below. The rest of this file is the upstream README.

Changes from upstream
---------------------

Revalidation log line (``ofproto/ofproto-dpif-upcall.c``)
  After each revalidation round that revalidated at least one cache entry, the
  leader revalidator thread logs one line at ``INFO`` level::

      OVS Revalidation: flows=96262, megaflows_revalidated=96262, duration=303ms, flow_limit=200000

  ============================  ===============================================
  Field                         Meaning
  ============================  ===============================================
  ``flows``                     datapath flows (cache entries) at the start of
                                the round
  ``megaflows_revalidated``     cache entries whose actions were re-translated
                                against the current Openflow rules in this round
  ``duration``                  time from the start of the datapath flow dump
                                to the end of the sweep: dumping the flows,
                                revalidating them and deleting the stale ones
  ``flow_limit``                the datapath flow limit
  ============================  ===============================================

  Entries are re-translated only when the Openflow rules have changed since
  they were last checked, so rounds without rule changes log nothing. A rule
  update usually produces two lines a few hundred milliseconds apart. To count
  the re-translated entries, ``revalidate_ukey()`` returns whether it
  re-translated the entry (``struct reval_result_with_status``), and
  ``revalidate()`` returns the number of such entries. The number of entries
  deleted is not logged.

Fixed flow limit (``ofproto/ofproto-dpif-upcall.c``)
  Upstream OVS lowers the datapath flow limit when a revalidation round takes
  longer than 1.3 seconds and raises it when a round takes less than one
  second. This adjustment is
  disabled: the limit stays at ``other_config:flow-limit`` (200,000 by
  default), so the cache size does not change during a measurement.

Exact-match cache disabled (``lib/dpif-netdev.c``)
  The userspace datapath skips the exact-match cache (EMC) lookup, so every
  packet is looked up in the megaflow cache.

USDT scripts (``utilities/usdt-scripts/``)
  ``upcall_cost.py`` and ``upcall_monitor.py`` decode their events through an
  explicit ``ctypes`` structure.

Building
  The build is the same as upstream: see ``Documentation/intro/install/``.
  ovs-orchestrator builds it with DPDK v21.11::

      ./boot.sh
      mkdir build && cd build
      ../configure --without-debug --with-dpdk=static CC=gcc CFLAGS=-O2
      make -j$(nproc)
      sudo make install

  The log goes to ``/usr/local/var/log/openvswitch/ovs-vswitchd.log``; print
  the revalidation lines with ``grep 'OVS Revalidation:'``.

Tested environment
  ovs-orchestrator ran this version on a switch and a traffic generator with
  the same hardware:

  - CPU: Intel Xeon Gold 6530, 32 CPU cores (2 sockets × 16 cores)
  - Memory: 128 GB
  - NIC: Intel Ethernet Controller XL710 for 40GbE QSFP+, two ports
    (``i40e``), bound to DPDK with ``uio_pci_generic``
  - OS: Ubuntu 22.04.5 LTS, Linux 5.15
  - Software: DPDK 21.11, GCC 11.4.0

What is Open vSwitch?
---------------------

Open vSwitch is a multilayer software switch licensed under the open source
Apache 2 license.  Our goal is to implement a production quality switch
platform that supports standard management interfaces and opens the forwarding
functions to programmatic extension and control.

Open vSwitch is well suited to function as a virtual switch in VM environments.
In addition to exposing standard control and visibility interfaces to the
virtual networking layer, it was designed to support distribution across
multiple physical servers.  Open vSwitch supports multiple Linux-based
virtualization technologies including Xen/XenServer, KVM, and VirtualBox.

The bulk of the code is written in platform-independent C and is easily ported
to other environments.  The current release of Open vSwitch supports the
following features:

- Standard 802.1Q VLAN model with trunk and access ports
- NIC bonding with or without LACP on upstream switch
- NetFlow, sFlow(R), and mirroring for increased visibility
- QoS (Quality of Service) configuration, plus policing
- Geneve, GRE, VXLAN, STT, and LISP tunneling
- 802.1ag connectivity fault management
- OpenFlow 1.0 plus numerous extensions
- Transactional configuration database with C and Python bindings
- High-performance forwarding using a Linux kernel module

The included Linux kernel module supports Linux 3.10 and up.

Open vSwitch can also operate entirely in userspace without assistance from
a kernel module.  This userspace implementation should be easier to port than
the kernel-based switch. OVS in userspace can access Linux or DPDK devices.
Note Open vSwitch with userspace datapath and non DPDK devices is considered
experimental and comes with a cost in performance.

What's here?
------------

The main components of this distribution are:

- ovs-vswitchd, a daemon that implements the switch, along with a companion
  Linux kernel module for flow-based switching.
- ovsdb-server, a lightweight database server that ovs-vswitchd queries to
  obtain its configuration.
- ovs-dpctl, a tool for configuring the switch kernel module.
- Scripts and specs for building RPMs for Citrix XenServer and Red Hat
  Enterprise Linux.  The XenServer RPMs allow Open vSwitch to be installed on a
  Citrix XenServer host as a drop-in replacement for its switch, with
  additional functionality.
- ovs-vsctl, a utility for querying and updating the configuration of
  ovs-vswitchd.
- ovs-appctl, a utility that sends commands to running Open vSwitch daemons.

Open vSwitch also provides some tools:

- ovs-ofctl, a utility for querying and controlling OpenFlow switches and
  controllers.
- ovs-pki, a utility for creating and managing the public-key infrastructure
  for OpenFlow switches.
- ovs-testcontroller, a simple OpenFlow controller that may be useful for
  testing (though not for production).
- A patch to tcpdump that enables it to parse OpenFlow messages.

What other documentation is available?
--------------------------------------

.. TODO(stephenfin): Update with a link to the hosting site of the docs, once
   we know where that is

To install Open vSwitch on a regular Linux or FreeBSD host, please read the
`installation guide <Documentation/intro/install/general.rst>`__. For specifics
around installation on a specific platform, refer to one of the `other
installation guides <Documentation/intro/install/index.rst>`__

For answers to common questions, refer to the `FAQ <Documentation/faq>`__.

To learn about some advanced features of the Open vSwitch software switch, read
the `tutorial <Documentation/tutorials/ovs-advanced.rst>`__.

Each Open vSwitch userspace program is accompanied by a manpage.  Many of the
manpages are customized to your configuration as part of the build process, so
we recommend building Open vSwitch before reading the manpages.

License
-------

The following is a summary of the licensing of files in this distribution.
As mentioned, Open vSwitch is licensed under the open source Apache 2 license.
Some files may be marked specifically with a different license, in which case
that license applies to the file in question.


Files under the datapath directory are licensed under the GNU General Public
License, version 2.

File build-aux/cccl is licensed under the GNU General Public License, version 2.

The following files are licensed under the 2-clause BSD license.
    include/windows/getopt.h
    lib/getopt_long.c
    lib/conntrack-tcp.c

The following files are licensed under the 3-clause BSD-license
    include/windows/netinet/icmp6.h
    include/windows/netinet/ip6.h
    lib/strsep.c

Files under the xenserver directory are licensed on a file-by-file basis.
Refer to each file for details.

Files lib/sflow*.[ch] are licensed under the terms of either the
Sun Industry Standards Source License 1.1, that is available at:
        http://host-sflow.sourceforge.net/sissl.html
or the InMon sFlow License, that is available at:
        http://www.inmon.com/technology/sflowlicense.txt

Contact
-------

bugs@openvswitch.org
