* https://www.phusionpassenger.com/
* https://github.com/phusion/passenger
* https://en.wikipedia.org/wiki/Phusion_Passenger

### mod_passenger

https://github.com/phusion/passenger/tree/release-6.0.0/src/apache2_module

```
PUBLIC_SYMBOL module AP_MODULE_DECLARE_DATA passenger_module = {
	STANDARD20_MODULE_STUFF,
	passenger_create_dir_config,  // create per-dir config structs
	passenger_merge_dir_config,   // merge per-dir config structs
	NULL,                         // create per-server config structs
	NULL,                         // merge per-server config structs
	passenger_commands,           // table of config file commands
	passenger_register_hooks      // register hooks
};
```
