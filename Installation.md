## Install with pip
Simply run:
`$ pip install https://github.com/bloodywing/django-deviantart/archive/master.zip`

## Dependencies
- requests
- requests_oauthlib

`$ pip install requests requests_oauthlib`

## Important, add this to your django settings

DEVIANTART_SCOPE (Optional, default just uses 'browse')

DEVIANTART_CLIENT_ID (Required)

DEVIANTART_CLIENT_SECRET (Required)

## Modify your urls.py