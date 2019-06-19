# Rucio

Data Management for science in the Big Data era.

Rucio is a project that provides services and associated libraries for allowing scientific
collaborations to manage large volumes of data spread across facilities at
multiple institutions and organisations. Rucio has been developed by the
[ATLAS](https://atlas.cern/). experiment. It offers advanced features, is
highly scalable and modular. Rucio is a data management
solution that could cover the needs of different communities in the scientific
domain (e.g., HEP, astronomy, biology).

# Developer information

For information on how to contribute to Rucio, please refer and follow our
[CONTRIBUTING](https://github.com/rucio/rucio/blob/master/CONTRIBUTING.rst) guidelines.

## Component responsibles

The component lead is responsible for the planning and development of patches and features for the respective component. This does not mean that the component lead is the only person developing the component, but he/she should direct the efforts and be the point of contact in case of problems.

**Rucio Project Leader**: [Martin Barisits](https://github.com/bari12)

Component | Lead (+Deputies) | Description 
--------- | ---------------- | -----------
[Accounting & Dumps](https://github.com/rucio/rucio/issues?q=label%3A%22Accounting+%26+Dumps%22+is%3Aissue+is%3Aopen) | [Thomas Beermann](https://github.com/tbeerman) | Database dumps (to hadoop) and *ATLAS* accounting scripts
[Authentication & Authorisation](https://github.com/rucio/rucio/issues?q=label%3A%22Authentication+%26+Authorisation%22+is%3Aissue+is%3Aopen) | [Mario Lassnig](https://github.com/mlassnig) | Client-server authentication, tokens, auth methods (kerberos, ssh, userpass, ...)
[Clients](https://github.com/rucio/rucio/issues?q=label%3A%22Clients%22+is%3Aissue+is%3Aopen) | [Mario Lassnig](https://github.com/mlassnig), [Tomas Javurek](https://github.com/TomasJavurek), [Nicolo Magini](https://github.com/nikmagini) | General Python Clients and Command Line interface related development, rucio download, rucio upload; Specific component related client functionality is part of the other components
[Consistency checks](https://github.com/rucio/rucio/issues?q=label%3A%22Consistency+checks%22+is%3Aissue+is%3Aopen) | [Tomas Javurek](https://github.com/TomasJavurek), [Dimitrios Christidis](https://github.com/dchristidis) | Dark data detection daemon: Auditor
[Core & Internals](https://github.com/rucio/rucio/issues?q=label%3A%22Core+%26+Internals%22+is%3Aissue+is%3Aopen) | [Martin Barisits](https://github.com/bari12), [Vincent Garonne](https://github.com/vingar), [Mario Lassnig](https://github.com/mlassnig) | Database and all other core functionality not specifically part of other components
[Data Pre-Placement](https://github.com/rucio/rucio/issues?q=label%3A%22Data+Pre-Placement%22+is%3Aissue+is%3Aopen) | [Thomas Beermann](https://github.com/tbeerman) | Data pre placement daemon: C3PO
[Dataset deletion](https://github.com/rucio/rucio/issues?q=label%3A%22Dataset+deletion%22+is%3Aissue+is%3Aopen) | [Vincent Garonne](https://github.com/vingar), [Martin Barisits](https://github.com/bari12) | Dataset deletion daemon: Undertaker
[Deletion](https://github.com/rucio/rucio/issues?q=label%3A%22Deletion%22+is%3Aissue+is%3Aopen) | [Vincent Garonne](https://github.com/vingar) | File deletion daemon: Reaper
[Documentation](https://github.com/rucio/rucio/issues?q=label%3A%22Documentation%22+is%3Aissue+is%3Aopen) | [Vincent Garonne](https://github.com/vingar) | General documentation, [readthedocs](http://rucio.readthedocs.io/)
[Extensions](https://github.com/rucio/rucio/issues?q=label%3A%22Extensions%22+is%3Aissue+is%3Aopen) | [Joaquin Bogado](https://github.com/jwackito) | Rucio extensions; At the moment Transfer time prediction
[Functional tests](https://github.com/rucio/rucio/issues?q=label%3A%22Functional+tests%22+is%3Aissue+is%3Aopen) | [Cedric Serfon](https://github.com/cserf) | Functional transfer tests
[Infrastructure](https://github.com/rucio/rucio/issues?q=label%3A%22Infrastructure%22+is%3Aissue+is%3Aopen) | [Thomas Beermann](https://github.com/tbeerman), [Cedric Serfon](https://github.com/cserf), [Mario Lassnig](https://github.com/mlassnig) | Docker ([Cedric Serfon](https://github.com/cserf)), Kubernetes ([Thomas Beermann](https://github.com/tbeerman)) and other deployment methods; *ATLAS*: puppet deployment ([Mario Lassnig](https://github.com/mlassnig))
[Life time model](https://github.com/rucio/rucio/issues?q=label%3A%22Life+time+model%22+is%3Aissue+is%3Aopen) | [Cedric Serfon](https://github.com/cserf) | *ATLAS* life time model processing and exceptions
[Messaging](https://github.com/rucio/rucio/issues?q=label%3A%22Messaging%22+is%3Aissue+is%3Aopen) | [Mario Lassnig](https://github.com/mlassnig) | Messaging daemon: Hermes, Creation of eMails and ActiveMQ messages
[Monitoring & Logging](https://github.com/rucio/rucio/issues?q=label%3A%22Monitoring+%26+Logging%22+is%3Aissue+is%3Aopen) | [Thomas Beermann](https://github.com/tbeerman) | All things logging and internal monitoring as well as *ATLAS* specific monitoring components
[Probes & Alarms](https://github.com/rucio/rucio/issues?q=label%3A%22Probes+%26+Alarms%22+is%3Aissue+is%3Aopen) | [Cedric Serfon](https://github.com/cserf) | *ATLAS* Probes and alarms for Nagios
[Rebalancing](https://github.com/rucio/rucio/issues?q=label%3A%22Rebalancing%22+is%3Aissue+is%3Aopen) | [Tomas Javurek](https://github.com/TomasJavurek) | Data rebalancing daemon: BB8
[Recovery](https://github.com/rucio/rucio/issues?q=label%3A%22Recovery%22+is%3Aissue+is%3Aopen) | [Cedric Serfon](https://github.com/cserf), [Tomas Javurek](https://github.com/TomasJavurek) | Data recovery daemon: Necromancer
[Release management](https://github.com/rucio/rucio/issues?q=label%3A%22Release+management%22+is%3Aissue+is%3Aopen) | [Martin Barisits](https://github.com/bari12), [Vincent Garonne](https://github.com/vingar) | Packaging of new versions, package configuration
[RSE Manager](https://github.com/rucio/rucio/issues?q=label%3A%22RSE+Manager%22+is%3Aissue+is%3Aopen) | [Martin Barisits](https://github.com/bari12), [Tobias Wegner](https://github.com/TWAtGH) | All things RSE Manager and protocols
[Rules](https://github.com/rucio/rucio/issues?q=label%3A%22Rules%22+is%3Aissue+is%3Aopen) | [Martin Barisits](https://github.com/bari12) | Replication rules and rule daemons: Judge
[Subscriptions](https://github.com/rucio/rucio/issues?q=label%3A%22Subscriptions%22+is%3Aissue+is%3Aopen) | [Cedric Serfon](https://github.com/cserf) | Subscription daemon: Transmogrifier
[Testing](https://github.com/rucio/rucio/issues?q=label%3A%22Testing%22+is%3Aissue+is%3Aopen) | [Martin Barisits](https://github.com/bari12) | Regression and Unit tests, automatic tests of submissions
[Traces](https://github.com/rucio/rucio/issues?q=label%3A%22Traces%22+is%3Aissue+is%3Aopen) | [Thomas Beermann](https://github.com/tbeerman) | All things traces and Trace processing daemon: Kronos
[Transfers](https://github.com/rucio/rucio/issues?q=label%3A%22Transfers%22+is%3Aissue+is%3Aopen) | [Martin Barisits](https://github.com/bari12), [Cedric Serfon](https://github.com/cserf) | Transfer daemons: conveyor
[WebUI](https://github.com/rucio/rucio/issues?q=label%3A%22WebUI%22+is%3Aissue+is%3Aopen) | [Thomas Beermann](https://github.com/tbeerman) | Web user interface: Rucio Web UI

# Documentation

General information and latest documentation about Rucio can be found
at [readthedocs](http://rucio.readthedocs.io).

# Operators

To learn how to deploy and configure Rucio, consult the [documentation](http://rucio.readthedocs.io/#operator-documentation) available online.

# Getting Support

If you are looking for support, please contact our mailing list rucio-users@googlegroups.com
or join us on our slack [support](https://rucio.slack.com/messages/#support) channel.