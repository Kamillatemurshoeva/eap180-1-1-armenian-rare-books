# Armenian Rare Books: 1512–1800 — EAP180/1/1

Scraper and structured metadata dataset for the **Armenian Rare Books: 1512–1800** collection from the **British Library Endangered Archives Programme**, as part of the **Open Data Armenia** project.

## Source

- Collection: Armenian Rare Books: 1512–1800
- ID: EAP180/1/1
- Years: 1512–1800
- URL: https://eap.bl.uk/collection/EAP180-1-1/search

## Output

- eap180_1_1_clean.csv
- eap180_1_1_clean.jsonl

## Columns

- item_title
- item_url
- reference
- year
- english_description
- related_people

## Notes

Some fields were not kept as separate columns because they are constant or not analytically useful for this dataset.

language: Armenian  
script: Armenian  
material: paper  

## Run

pip install -r requirements.txt  
python main.py  

## Rights

All rights belong to their respective owners and source institutions.
This repository is part of Open Data Armenia.
