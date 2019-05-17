**1. First we create a standard example using APXS:**

apxs -g -n harbour

**2. We build it and test it:**

make all

sudo make install

sudo make test

**If Apache fails, then do:**

sudo apachectl restart

**then try again:**

sudo make test

3. Now we are going to load the Harbour.so file dynamically:
```
#include "httpd.h"
#include "http_config.h"
#include "http_protocol.h"
#include "ap_config.h"
#include <dlfcn.h>

static void * lib_harbour = NULL;

/* The sample content handler */
static int harbour_handler(request_rec *r)
{
    if (strcmp(r->handler, "harbour")) {
        return DECLINED;
    }

    if( lib_harbour == NULL )
       lib_harbour = dlopen( "/lib64/libharbour.so", RTLD_LAZY );

    if( lib_harbour == NULL )
       ap_rputs( "can't load /lib64/libharbour.so\n", r );
    else
       ap_rputs( "/lib64/libharbour.so loaded\n", r );

    r->content_type = "text/html";

    if (!r->header_only)
        ap_rputs( "4 test\n", r);
    return OK;
}

static void harbour_register_hooks(apr_pool_t *p)
{
    ap_hook_handler(harbour_handler, NULL, NULL, APR_HOOK_MIDDLE);
}

/* Dispatch list for API hooks */
module AP_MODULE_DECLARE_DATA harbour_module = {
    STANDARD20_MODULE_STUFF,
    NULL,                  /* create per-dir    config structures */
    NULL,                  /* merge  per-dir    config structures */
    NULL,                  /* create per-server config structures */
    NULL,                  /* merge  per-server config structures */
    NULL,                  /* table of config file commands       */
    harbour_register_hooks  /* register hooks                      */
};
```