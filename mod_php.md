[[PHP]]

* https://github.com/php/php-src/tree/php-7.2.13/sapi/apache2handler
* https://wiki.apache.org/httpd/php

---

### mod_php7.c:

```c
AP_MODULE_DECLARE_DATA module php7_module = {
    STANDARD20_MODULE_STUFF,
    create_php_config,      /* create per-directory config structure */
    merge_php_config,       /* merge per-directory config structures */
    NULL,                   /* create per-server config structure */
    NULL,                   /* merge per-server config structures */
    php_dir_cmds,           /* command apr_table_t */
    php_ap2_register_hook   /* register hooks */
};
```
