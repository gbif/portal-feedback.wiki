# Feedback

## Network page

Based on [example page for OBIS Network](https://demo.gbif-dev.org/network/2b7c7b4f-4d4f-40d3-94de-c28b6fa054a6) and [example page for Dryad](https://demo.gbif-dev.org/network/16ab5405-6c94-4189-ac71-16ca3b753df7).

### Bugs
* Confusing date at top of page (likely date of registration, but not obvious)
* Compared to [current portal Network page for OBIS](http://www.gbif.org/network/2b7c7b4f-4d4f-40d3-94de-c28b6fa054a6) the following information is missing:
  * Logo
  * Address
  * Last published date (on dataset in dataset list)
  * Publishing organisation (on dataset in dataset list)
* Access point OTHER on Dryad page not helpful - should only be shown if access point type can be determined. Currently not shown on [current Dryad Network page](http://www.gbif.org/network/16ab5405-6c94-4189-ac71-16ca3b753df7) anyways. 
* Network not appearing in omni search results, e.g. https://demo.gbif-dev.org/search?q=dryad Please refer to the [Network API](http://www.gbif.org/developer/registry#networks).

### Suggestions
* (Continue) to ensure dataset list is sorted, starting with most recently updated dataset
* State number of published datasets (213) above dataset list to make clear how many items are in list

## Node page

Based on [example page for Participant Node Managers Committee Node](https://demo.gbif-dev.org/node/7f48e0c8-5c96-49ec-b972-30748e339115) and [example page for BioCASE Node](https://demo.gbif-dev.org/node/d8bbf693-a180-4995-94fe-6130795dcf2f).

### Bugs

* Don't show 0 published datasets, to prevent shaming publishing organisation
* Member status name different (compare "Other Associate Participant" to "Associate"). Changing the name may have political consequences therefore please consult with the Admin team. 
* Node manager title different (compare "Node Manager" to "Participant node manager"). Changing the name may have political consequences therefore please consult with the Admin team. 
* The description underneath the title is missing, e.g. "A GBIF Associate Participant Organization from Europe".
* Compared to current Node page, the following information is missing:
  * Address
  * Number of records published from dataset list item
* Strange contact "BioCase" visible https://demo.gbif-dev.org/node/d8bbf693-a180-4995-94fe-6130795dcf2f#contacts but not shown in current portal http://www.gbif.org/node/d8bbf693-a180-4995-94fe-6130795dcf2f 
* Node not appearing in omni search results, e.g.https://demo.gbif-dev.org/search?q=BioCASE Please refer to the [Node API](http://www.gbif.org/developer/registry#nodes).

### Suggestions
* For Nodes/Countries, I'd like to suggest that the Admin team be primary point of contact to answer missing contact inquiries instead of GBIF Helpdesk. The Admin team administer the GBIF Directory. The GBIF Helpdesk administers the GBIF Registry, which synchronises with the GBIF Directory. 
* (Continue) to ensure dataset list is sorted, starting with most recently updated dataset
* State number of latest published datasets above dataset list to make clear how many items are in list 
* State number of endorsed publishers above endorsed publishers list to make clear how many items are in list 
* For each endorsed publisher, show how many occurrence records they publish (available as occurrence search facet)

## Country Participant 

Based on [example page for Spain](https://demo.gbif-dev.org/country/es/participant) and [example page for Saudi Arabia](https://demo.gbif-dev.org/country/SA).

### Bugs
* Quick links in sidebar http://www.gbif.org/country/ES/participation missing from https://demo.gbif-dev.org/country/es/participant 
* Link to/list of news events tagged with Spain http://www.gbif.org/country/ES/news missing from https://demo.gbif-dev.org/country/es
* Link to/list of publications tagged with at least one author from Spain http://www.gbif.org/country/ES/publications missing from missing from https://demo.gbif-dev.org/country/es
* Compared to current Country page, the following information is missing:
  * Address
  * Node Established
* Number of datasets published by Spain on https://demo.gbif-dev.org/country/es The current page http://www.gbif.org/country/ES/publishing breaks the dataset counts down by type with number of records http://www.gbif.org/country/ES/publishing (not that you should do this, just saying).
* Number of occurrence records published by Spain on https://demo.gbif-dev.org/country/es 
* "Countries of origin" section http://www.gbif.org/country/ES/publishing missing from https://demo.gbif-dev.org/country/es
* "Data published by Spain" section http://www.gbif.org/country/ES/publishing missing from https://demo.gbif-dev.org/country/es (although maybe this section can disappear now that 'metrics' are being deprecated?)
* "Countries, territories or islands publishing data about Spain" section http://www.gbif.org/country/ES/about missing from https://demo.gbif-dev.org/country/es 
* Description under title http://www.gbif.org/country/ES/summary missing from new page, e.g. "A GBIF Voting participant from Europe / Names of countries, territories and islands are based on the ISO 3166-1 standard." 
* "Occurrence located in Spain" section http://www.gbif.org/country/ES/about missing from https://demo.gbif-dev.org/country/es (although maybe this section can disappear now that 'metrics' are being deprecated?)

### Suggestions
* Make country report much more prominent
* About vs Published views of map on https://demo.gbif-dev.org/country/es have exact same URL and can lead to confusion during navigation. Would it be possible to make the browser remember what view (About vs Published) the user was last on?  
* Make it obvious when there is no "Published" trends, e.g. for Saudi Arabia https://demo.gbif-dev.org/country/SA/trends 
* Wording change? "Change over time in data about species from Spain available from GBIF.org." to "Change over time in data about species located in Spain available from GBIF.org."

## Publisher page

Based on [example page 1](http://www.gbif.org/publisher/4b4b2111-ee51-45f5-bf5e-f535f4a1c9dc) and [example page 2](https://demo.gbif-dev.org/publisher/2cd829bb-b713-433d-99cf-64bef11e5b3e).

### Bugs
* Compared to current Publisher page, the following information is missing:
  * Address (although I spotted it in the contacts section). The result is a strange list of contacts at the top of https://demo.gbif-dev.org/publisher/4b4b2111-ee51-45f5-bf5e-f535f4a1c9dc
* Zoom level on current publisher page http://www.gbif.org/publisher/4b4b2111-ee51-45f5-bf5e-f535f4a1c9dc is better than new publisher page https://demo.gbif-dev.org/publisher/4b4b2111-ee51-45f5-bf5e-f535f4a1c9dc 
* Description of georeferenced data missing, e.g. "The map shows georeferenced data for all datasets published. 80% of all data is georeferenced." - shown on current publisher map: http://www.gbif.org/publisher/4b4b2111-ee51-45f5-bf5e-f535f4a1c9dc
* Missing pageable list of published datasets as shown on Network page, Node page, etc.

### Suggestions 
* Don't show 0 installations hosted https://demo.gbif-dev.org/publisher/4b4b2111-ee51-45f5-bf5e-f535f4a1c9dc Publishers are being recommended to reuse existing hosting centres where possible. 