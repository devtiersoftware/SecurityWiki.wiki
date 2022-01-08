# Event logging and auditing
## Event logging policy
By developing an event logging policy, an organization can improve its chances of detecting malicious behavior on
systems and networks. Such an event logging policy would cover events to be logged, logging facilities to be used, event
log retention periods, and how event logs will be protected.

Security Controls:
* An event logging policy is developed and implemented.

## Centralised logging facility
A centralized logging facility can be used to correlate event logs from multiple sources. This functionality maybe
provided by a Security Information and Event Management solution.

Security Controls:
* A centralized logging facility is implemented and systems are configured to save event logs to the centralized logging
facility as soon as possible after each event occurs.
* An accurate time source is established and used consistently across systems and network devices to assist with the
correlation of events.

## Events to be logged
The following list of events can assist in monitoring the security posture of systems, detecting malicious behavior and
contributing to investigations following cyber security incidents.

Security Controls:
* For any system requiring authentication, logon, failed login, and logoff events are logged.
* The following events are logged for operating systems:
  * access to important data and processes
  * application crashes and any error messages
  * attempts to use special privileges
  * changes to accounts
  * changes to security policy
  * changes to system configurations
  * Domain Name System (DNS) and Hypertext Transfer Protocol requests
  * failed attempts to access data and system resources
  * service failures and restarts
  * system startup and shutdown
  * Transfer of data to external media
  * user or group management
  * use of special privileges.
* The following events are logged for web applications:
  * attempted access that is denied
  * crashes and any error messages
  * search queries initiated by users.
* The following events are logged for databases:
  * access to particularly important information
  * addition of new users, especially privileged users
  * any query containing comments
  * any query containing multiple embedded queries
  * any query or database alerts or failures
  * attempts to elevate privileges
  * attempted access that is successful or unsuccessful
  * changes to the database structure
  * changes to user roles or database permissions
  * database administrator actions
  * database logins and logoffs
  * modifications to data
  * use of executable commands.

## Events log details
For each event logged, sufficient detail needs to be recorded in order for the event log to be useful.

Security Controls:
* For each event logged, the date and time of the event, the relevant user or process, the event description, and the ICT
equipment involved is recorded.

## Event log protection
Effective event log protection and storage ensure the integrity and availability of captured event logs.

Security Controls:
* Event logs are protected from unauthorized access, modification, and deletion.

## Event log retention
Since event logs can contribute to investigations following cyber security incidents, they should ideally be retained for
the life of a system, and potentially longer. However the minimum... **TBD**

Security Controls:
* Event logs are retained for a minimum of... **TBD**

## Event log auditing process and procedures
Auditing of event logs is an integral part of maintaining the security posture of systems. Such activities can help detect
and attribute any violations of security policy, including cyber security incidents.

Security Controls:
* An event log auditing process, and supporting event log auditing procedures, is developed and implemented covering
the scope and schedule of audits, what constitutes a violation of security policy, and actions to be taken when violations
are detected, including reporting requirements.
* Events are correlated across event logs to prioritize audits and focus investigations.