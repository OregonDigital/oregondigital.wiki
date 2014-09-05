There are currently three roles the code is aware of, with the following rights:

- Administrator (`admin`):
  - Manage roles
  - Review ingested objects
  - Ingest new objects
  - Update existing objects
  - Manage templates
- Archivist/Cataloger (`archivist`):
  - Review ingested objects
  - Ingest new objects
  - Update existing objects
  - Manage templates
- Submitter (`submitter`):
  - Ingest new objects

FYI, This information was pulled from our [ability model](https://github.com/OregonDigital/oregondigital/blob/master/app/models/ability.rb)