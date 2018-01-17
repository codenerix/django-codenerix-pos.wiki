Version 2.x from this package are not compatible with version 1.x, make sure you setup your requrements.txt with django-codenerix-pos<2 so it won't upgrade to version 2 without you doing the right migration.

Version 2.x is incompatible with version 1.x since:
* POS is related with Storage to check/sell from stock.
* A new model POSGroupProduct has been added between POS and POSProduct.
* POSOperator is related with StorageZone