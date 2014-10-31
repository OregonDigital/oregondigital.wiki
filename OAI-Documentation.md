## Accessing OAI
OregonDigital has a standard OAI interface which currently only supports oai-dc. It can be accessed at /oai with standard verbs. Example URLs:
* ``` http://oregondigital.library.oregonstate.edu/oai?verb=ListRecords&metadataPrefix=oai_dc ```
* ``` http://oregondigital.library.oregonstate.edu/oai?verb=Identify ```

## Configuration

Configuration for OD's OAI interface can be found in app.yml, which is used by https://github.com/OregonDigital/oregondigital/blob/master/lib/oregon_digital/oai/provider.rb.

##Mapping OAI terms in OregonDigital
https://github.com/OregonDigital/oregondigital/blob/master/lib/oregon_digital/oai/concern.rb