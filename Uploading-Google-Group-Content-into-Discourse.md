There is some initial information here [https://meta.discourse.org/t/import-from-google-groups-to-discourse/7307/2](https://meta.discourse.org/t/import-from-google-groups-to-discourse/7307/2) but no gold standard solution as yet. I aim to make our Google Group Scraping code suitable for reuse for scraping other projects.

Because of the difficulties encountered in getting the data out, and then getting the data in a usable form, I split the process into 2 sections:

1. Get data out of Google Group into a structured data object that I could work with offline
1. Munge this data offline to sort out problems with Base64 and 7Bit encoding, email signature cruft, and other baloney
1. Upload to Discourse using the Discourse API