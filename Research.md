I searched "Apple.Inc" at Wikidata. Its id is 312. I did wbsearchentities search. Also I use query for finding Apple.Inc

```sparql
SELECT ?headquartersLabel ?inceptionDate WHERE {
  # wd:Q312 (Apple Inc.) id is 312
  wd:Q312 wdt:P159 ?headquarters.  # P159: head office
  wd:Q312 wdt:P571 ?inceptionDate. # P571: founding date
  
  # This will show English language, below line must be written! (cuz Labelsss!)
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}

If I select Apple among from technology companies, I should write below query:

```sparql
SELECT ?company ?companyLabel WHERE {
  # ?company, Q688147 (international companies)  (P31)
  ?company wdt:P31 wd:Q688147. 
  
  # Retrieve the human-readable labels for the companies.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
LIMIT 5 #will show top 5 companies.