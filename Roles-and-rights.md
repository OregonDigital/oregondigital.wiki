There are currently three roles the code is aware of, with the following rights:

- Administrator (`admin`):
  - Manage roles
  - Review ingested objects
  - Ingest new objects
  - Update existing objects
  - Manage templates
- Archivist (`archivist`):
  - Ingest new objects
  - Update existing objects
  - Manage templates
- Submitter (`submitter`):
  - Ingest new objects

This may or may not reflect our preferred rights, it just reflects what's in the code as of April 8th, 2014.

FYI, This information was pulled from our [ability model](https://github.com/OregonDigital/oregondigital/blob/master/app/models/ability.rb)