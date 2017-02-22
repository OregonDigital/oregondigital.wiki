## Accessing OAI
OregonDigital has a standard OAI interface which supports Dublin Core (oai_dc) and Qualified Dublin Core (oai_qdc). It can be accessed at /oai with standard verbs. Example URLs:
* Identify: http://oregondigital.org/oai?verb=Identify
* ListRecords: http://oregondigital.org/oai?verb=ListRecords&metadataPrefix=oai_dc or http://oregondigital.org/oai?verb=ListRecords&metadataPrefix=oai_qdc
* ListSets: http://oregondigital.org/oai?verb=ListSets
* ListIdentifiers: http://oregondigital.org/oai?verb=ListIdentifiers&metadataPrefix=oai_dc or http://oregondigital.org/oai?verb=ListIdentifiers&metadataPrefix=oai_qdc
* ListRecords + Set: http://oregondigital.org/oai?verb=ListRecords&metadataPrefix=oai_qdc&set=oregondigital:osu-yearbooks
* ListRecords with resumptionToken: http://oregondigital.org/oai?verb=ListRecords&resumptionToken=oai_qdc.s(oregondigital:osu-yearbooks):100

## Configuration

Configuration for OD's OAI interface can be found in app.yml, which is used by https://github.com/OregonDigital/oregondigital/blob/master/lib/oregon_digital/oai/provider.rb.

The Ruby-OAI gem is used: https://github.com/code4lib/ruby-oai

## Mapping OAI terms in OregonDigital
https://github.com/OregonDigital/oregondigital/blob/master/lib/oregon_digital/oai/concern.rb

## Considerations
* OAI requests need to retrieve information from Solr, not Fedora, to provide timely responses.
* Labels should be displayed instead of URIs. 
* Restricted Items should not be included.
* For compound items, only the parent object is returned, child items are not included.

## Thumbnails

A thumbnails controller was written to provide the thumbnail image URL given the item's pid. This was used with a template in Primo by MWDL.

This image 'request': `http://oregondigital.org/thumbnails/oregondigital-h989r3203.jpg`

Resolves to the actual file: `http://oregondigital.org/media/thumbnails/3/0/oregondigital-h989r3203.jpg`

## Known Harvesters
* Mountain West Digital Library (Primo)
 * [Example Results](http://utah-primosb.hosted.exlibrisgroup.com/primo_library/libweb/action/search.do;jsessionid=7CCE50D657FB431BE90E5902A97426CE?fn=search&ct=search&initialSearch=true&mode=Advanced&tab=default_tab&indx=1&dum=true&srt=rank&vid=MWDL&frbg=&vl%2812791079UI0%29=lsr10&vl%2812791079UI0%29=title&vl%2812791079UI0%29=any&vl%281UI0%29=contains&vl%28freeText0%29=oregon+digital&vl%28boolOperator0%29=AND&vl%2835820410UI1%29=any&vl%2835820410UI1%29=title&vl%2835820410UI1%29=any&vl%281UI1%29=contains&vl%28freeText1%29=&vl%28boolOperator1%29=AND&vl%2835821425UI2%29=all_items&vl%2842535446UI3%29=all_items&Submit=Search#)

### Needs Updating
* [Oregon Explorer](http://blf-oe.library.oregonstate.edu/) (Blacklight LibraryFind)
* [Western Waters Digital Library](http://westernwaters.org/) ([PKP Open Archives Harvester](https://en.wikipedia.org/wiki/PKP_Open_Archives_Harvester))

## Other Information

* Mountain West Digital Library: Instructions for Setting up new OAI Hubs: http://mwdl.org/getinvolved/repository_setup.php
* OAI Request Examples: http://memory.loc.gov/ammem/oamh/oai_request.html