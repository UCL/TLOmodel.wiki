The steps to add a new or update the details of existing publication on the website are:

1. Add or update publications to [`tlomodel` Zotero group library](https://www.zotero.org/groups/5746396/tlomodel) using [web](https://www.zotero.org/groups/5746396/tlomodel/library) or [desktop apps](https://www.zotero.org/download). You will need to [register for a Zotero account](https://www.zotero.org/user/register) if you do not already have one and [apply to join the `tlomodel` group](https://www.zotero.org/groups/5746396/tlomodel). 
2. If you are adding a new publication you will need to assign [a tag (keyword) to the Zotero library item](https://www.zotero.org/support/collections_and_tags#tags) corresponding to one of the existing section headers on [the website publication list](https://www.tlomodel.org/publications.html). If you wish the publication to appear under a new section headwer, add a new entry to the list passed to the `section_names` argument to `write_publication_list` in the script `docs/tlo_publications.py` and assign the tag accordingly to the Zotero library item.
3. From the root of a clone of the `TLOmodel` repository and with your `tlo` Python environment activated run
   ```
    tox -e update-publications
   ```
   If you see any warnings indicating there are BibTeX entries not containing keywords corresponding to one of the section headers you may need to check you have completed step 2 correctly. Note the keywords are not case sensitive.
4. Stage and commit any changes to `docs/publications.bib` on a new branch and open a pull-request.
