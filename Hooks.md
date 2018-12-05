https://httpd.apache.org/docs/2.4/developer/hooks.html

### Startup hooks

* Pre configuration
* Check configuration
* Test configuration
* Post configuration
* Open logs
* Pre-MPM
* MPM
* Drop privileges
* Retrieve optional functions
* Child init

### Request hooks

* Pre-connection
* Create connection
* Process connection
* Create request
* Pre-read request
* Post-read request
* Header parse
* HTTP scheme
* Default port
* Quick handler
* Translate name
* Map to storage
* Check access
* Verify user ID
* Note authentication failure
* Verify user access
* Check type
* Fixups
* Insert filters
* Content handlers
* Transaction logging
* Insert errors
* Generate log ID

### Other hooks

* Monitor
* Child status
* End generation
* Error logging
* Query MPM attributes
* Query MPM name
* Register timed callback
* Extend expression parser
* Set management items
