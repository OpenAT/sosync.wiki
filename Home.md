# sosync
Sync records between Fundraising Studio and FS-Online

## Terms and Definitions
- ```record``` An object of a model (e.g.: Max Mustermann from res.partner)
- ```sync``` A record create/update/unlink in software A creates/updates/unlinks one or more records in one or more models in software B
- ```raw data sync``` Sync raw data of records from FS-Online to special ```Fundraising Studio FS-Online Tables```  without caring of related data or alike. It basically duplicates some tables of FS-Online 1:1 in Fundraising Studio without any further checks.
- ```sync job``` Marks one record in system A to create/update/unlink one or more records in system B
- ```sync flow``` Is the logic of the sync job.
  1. Checks if all **source prerequisites** are already in the raw data tables 
    If not: Delay the processing of the sync job if any prerequisite is missing
  2. Transform the source data into the target record(s)
  3. Create/Update/Unlink the target records