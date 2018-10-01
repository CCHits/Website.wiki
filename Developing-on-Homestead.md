## Homestead development environment
If you want to develop CCHits using a homestead instance to provide web and data hosting, this document will detail some of the things that need to be considered.

### Database configuration
Firstly assuming that the database exists and is created - a configuration file will be needed - for databases hosted on homestead, the username should be `homestead` and the default password is `secret`.

CCHits database - at the moment - contains configuration information in addition to the configuration file. The fileBase record in the config file should be the homestead based path to the ccHits folder.


