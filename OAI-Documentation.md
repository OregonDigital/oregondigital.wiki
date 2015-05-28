## Accessing OAI
OregonDigital has a standard OAI interface which currently only supports oai-dc. It can be accessed at /oai with standard verbs. Example URLs:
* ``` http://oregondigital.org/oai?verb=ListRecords&metadataPrefix=oai_dc ```
* http://oregondigital.org/oai?verb=Identify
* http://oregondigital.org/oai?verb=ListSets
* http://oregondigital.org/oai?verb=ListRecords&metadataPrefix=oai_dc&set=oregondigital:osu-yearbooks

## Configuration

Configuration for OD's OAI interface can be found in app.yml, which is used by https://github.com/OregonDigital/oregondigital/blob/master/lib/oregon_digital/oai/provider.rb.

##Mapping OAI terms in OregonDigital
https://github.com/OregonDigital/oregondigital/blob/master/lib/oregon_digital/oai/concern.rb

## OAI Request Examples
http://memory.loc.gov/ammem/oamh/oai_request.html