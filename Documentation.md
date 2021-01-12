## Functionality:
This API returns list of companies available on https://panoramafirm.pl/szukaj with vCard generation feature. 
## Endpoints:
"/" - home page containing API description,<br/>
"/find_company/[keyword]" - returns list of companies available on https://panoramafirm.pl/szukaj with vCard generation feature.<br/>
"/download/[id]" - returns vcard file for company with requested id.
## Example of use:
Typing: /find_company/hydraulik will return list of companies from https://panoramafirm.pl/szukaj?k=hydraulik&l= with additional link for vcard generation.<br/>
Example generated vCard:

```
BEGIN:VCARD
VERSION:3.0
ADDRESS;TYPE=WORK:ul. Borsucza 3a\, 05-410 Józefów
EMAIL;TYPE=INTERNET:hydraulikawarszawa24@gmail.com
FN:HDK Hydraulika Krzysztof Danielewicz
TEL;TYPE=WORK:791 851 671
END:VCARD
```

## Use case:
This api lets you easily save contact to any company available at https://panoramafirm.pl into your mobile device, outlook, google, etc.