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
  * Number of records published from dataset list item:
* Strange contact "BioCase" visible https://demo.gbif-dev.org/node/d8bbf693-a180-4995-94fe-6130795dcf2f#contacts but not shown in current portal http://www.gbif.org/node/d8bbf693-a180-4995-94fe-6130795dcf2f 
* Node not appearing in omni search results, e.g.https://demo.gbif-dev.org/search?q=BioCASE Please refer to the [Node API](http://www.gbif.org/developer/registry#nodes).

### Suggestions
* For Nodes/Countries, I'd like to suggest that the Admin team be primary point of contact to answer missing contact inquiries instead of GBIF Helpdesk. The Admin team administer the GBIF Directory. The GBIF Helpdesk administers the GBIF Registry, which synchronises with the GBIF Directory. 
* (Continue) to ensure dataset list is sorted, starting with most recently updated dataset
* State number of latest published datasets above dataset list to make clear how many items are in list 
* State number of endorsed publishers above endorsed publishers list to make clear how many items are in list 
* For each endorsed publisher, show how many occurrence records they publish (available as occurrence search facet)
