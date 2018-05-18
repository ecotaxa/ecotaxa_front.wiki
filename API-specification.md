# Generalities

## Base URL

`https://api.ecotaxa.obs-vlfr.fr/v1`

Queryable through `curl`

## Authentication

Each user can generate an authentication token (some sort of SHA checksum).

Then the authenticated URL will be `https://username:token@api.ecotaxa.obs-vlfr.fr/v1`. Or the user + pass can be passed through the GET, POST, etc. requests.

## Return format

The results are sent as UTF-8 formatted text, in TSV format in most cases.

# Functionality

`GET /projects/` list all projects accessible to the user  
Returns
