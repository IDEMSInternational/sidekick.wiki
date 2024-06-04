This is a Google Docs extension to help authoring content in [Open App Builder](https://github.com/IDEMSInternational/open-app-builder)

# Set up
## Doc
### Link to Google Sheet

This is done by the first table within the Doc. This table must hold the Sheet id for the corresponding Sheet within cell(1,1) - 2nd Column, 2nd Row

i.e.
| METADATA     |       |
| ------- | ------------ |
| Sheet | [Sheet ID here] |
### Sheet
The sheet must contain a worksheet called docJSON and have valid JSON in A1. 

[valid JSON](https://github.com/IDEMSInternational/sidekick/blob/main/example/sheet.json)
# Editing content
All content can be added directly within the document without using the side menu. To make sure this is done safely a few rules must be followed.
- Articles must have a unique id/name that is of type **Heading1**
- Article headers must be directly followed by a table that contains the article data
- Section Types must be of type **Subtitle**
- Section data must be within a table under the Section Subtitle
- The first column of all data tables must contain the field names
- The first table must be the METADATA table as mentioned in **Set up**

# Adding Articles and Sections (Menu)
## Add Article
![image](https://github.com/IDEMSInternational/sidekick/assets/84872334/ab324549-306b-4b62-bb8b-0bf3130a5ea3)

Articles can be added from the side menu. This will add a new article to the bottom of the document.
## Add Section
![image](https://github.com/IDEMSInternational/sidekick/assets/84872334/4dc2a590-b12d-4636-9ccb-a2db76fafcb9)

The docJSON within the linked Google Sheet will determine which sections can be added to the document.

Within each Article displayed within the side menu, an 'Add Section' button will appear with all the available sections to add. Adding a section will add the selected section to the bottom of that section within that article.

Users can add sections manually, although using the menu will ensure the header and table is added correctly.

**_Note: All sections for the selected article will be validated when a new section is added_**

**_Note: Articles within the side menu can be refreshed by clicking the REFRESH button in 'ARTICLES' tab_**

# Validation
Sidekick will validate the following:
* Field names - all fields exist and naming is correct
* Article Link - an article with the same name exists in the document
* Assets - an asset exists with the given drive folder

## Individual Articles
Users can select an individual article in order to validate 'article fields' or all 'section fields' within that article
## Whole Document 
![image](https://github.com/IDEMSInternational/sidekick/assets/84872334/574d83cd-d796-4744-8fec-c8f6692bb426)

'Validate All' will validate the whole document. If there are any validation errors these will be listed in the side menu and highlighted within the document where possible.

![image](https://github.com/IDEMSInternational/sidekick/assets/84872334/7ce1f17e-5632-46c9-9e7d-1baab28c3319)

# Push content
All users will have access to 'Push to sheet' within the side menu. However, unless users have access to the corresponding Sheet the action will fail. This will allow permissions for pushing data to be held within the Sheet permissions.

**_Note: Push to Sheet will always validated entire document before trying to push_**

**_Note: Only fully validated content can be pushed to Sheet_**

# Images and Assets
