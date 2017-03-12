Once everything is ready for release version ``X`` these should be the steps:

1. ``make changelog TAG=X``
2. Adjust the automatically-generated changelog, by edditing the file ``prechangelog.rst``
3. Once this is complete, run ``make release TAG=X``
