# Data Transfers
## Data transfer process and procedures
Ensuring that a data transfer process, and supporting data transfer procedures, is adhered to will facilitate the
consistent application of data transfer-related security controls and the generation of necessary audit records.

Security Controls:
* A data transfer process, and supporting data transfer procedures, are developed and implemented.

## User responsibilities
When users transfer data to or from a system, they should understand the potential consequences of their actions. This
could include spills of data onto a system not authorized to handle the data or the unintended introduction of
malicious code to a system. Accordingly, users should be held accountable for all data transfers that they make.

Security Controls:
* Users transferring data to and from a system are held accountable for the data they transfer.

## Trusted sources
Trusted sources are people or systems responsible for authorizing data exports based on a formal assessment. Trusted
sources may include an organization’s Chief Information Security Officer (CISO) and their delegates.

Security Controls:
* Trusted sources are limited to people and systems that have been authorized as such by organizations/clients.

## Data transfer approval
Users can prevent cyber security incidents by checking protective markings to ensure that the destination system is
appropriate for the data being transferred, performing antivirus scanning on data to be transferred, and following all
other procedures as part of the data transfer process.

Security Controls:
* All data transferred to a system of a lesser sensitivity or classification is reviewed and approved by a trusted source.
* A trusted source signs all data authorized for export from a system.

## Import of data
Scanning data being imported to a system for malicious and active content reduces the likelihood of the system being
infected with malicious code.

Security Controls:
* Data imported to a system is scanned for malicious and active content.
* Data imported to a system is scanned for malicious and active content, undergoes data format checks and logging, and
is monitored to detect overuse/unusual usage patterns.

## Export of data
When data is exported from a system, protective markings should be assessed to determine if the export is permitted.
Thorough inspection, the likelihood of data being transferred to a system that is not authorized to handle it, or into the
public domain, can be reduced.

Security Controls:
* When exporting data, protective marking checks are undertaken.
* When exporting data, the following activities are undertaken:
  * protective marking checks
  * data format checks and logging
  * monitoring to detect overuse/unusual usage patterns
  * limitations on data types and sizes
  * keyword searches on all textual data.

## Preventing export of particularly important data to foreign systems
In order to reduce the likelihood of spilling data onto foreign systems, it is important that a process, and supporting procedures, are developed to prevent it from crossing into foreign systems.

Security Controls:
* A process, and supporting procedures, are developed and implemented to prevent data in both textual
and non-textual formats from being exported to foreign systems.
* When exporting data from a system, keyword searches are undertaken on all textual data and any
identified data is quarantined until reviewed and approved for release by a trusted source other than the originator.

## Monitoring data import and export
It is important to monitor data import and export processes to ensure the confidentiality and integrity of systems and
data. This applies to all import and export mechanisms including those which are performed using a gateway, Cross
Domain Solution or removable media.

Security Controls:
* When importing data to a system, data transfer logs are partially audited at least monthly.
* When importing data to a system, data transfer logs are fully audited at least monthly.
* When exporting data out of a system, data transfer logs are partially audited at least monthly.
* When exporting data out of a system, data transfer logs are fully audited at least monthly.