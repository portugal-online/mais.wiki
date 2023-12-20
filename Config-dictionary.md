The purpose of this layer is to provide other modules with a way to store/read "config" values to/from the flash storage available.

This API will be built upon the API defined in `UAIR_BSP_flash.h`, which provides low level methods to access the flash storage. The API is divided into two files:
- `UAIR_io_base.h`: basic definition of types and structs
- `UAIR_io_config.h`: the API to store/read the values themselves - the config

With these 2 APIs, we then define another, final layer, called Config API.

# IO base

This file defines the following values and structs:

```c
enum io_context_flags {
    /* No action is required */
    IO_CONTEXT_FLAG_NONE = 0,
    /* Flush and try again */
    IO_CONTEXT_FLAG_FLUSH = (1 << 0)
};

enum io_context_errors {
    /* No error present (last action was successfull) */
    IO_CONTEXT_ERROR_NONE = 0,
    /* Error: no action was performed because context was in an invalid state */
    IO_CONTEXT_ERROR_CTX_INVALID = 1,
    /* Error: action was canceled but can be retried (check flags on how to proceed) */
    IO_CONTEXT_ERROR_CTX_CHECK = 2,

    IO_CONTEXT_ERROR_EXT_BASE = 10
};

struct io_context {
    io_context_flags flags;
    io_context_errors error;
};
```

The `flags` represent actions that the user might want to perform in response to an API request, like for example, when trying to store a value, the flash might need to be flushed before it can successfully store the value.

The errors, like the name implies, are general errors that the API can return. Other, more precise errors can be added to this _enum_.

Finally, there's the `io_context` struct, used in all the APIs to keep track of the current state of the API(s) calls and to return information back to the caller. Currently, only two documented fields are stored in this struct (`flags` and `error`), but the implementation reserves the option of adding other fields it might deem necessary (for example, for caching purposes). With this in mind, the developer should **not** assume the size of this struct, the offset of the two public fields and, of course, cannot change any data on it: it is just for read-only purposes.

This file also defines a single method that simply initializes a `io_context` struct:

```c
void UAIR_io_init_ctx(io_context& ctx);
```

# IO config

This file is where the _actual_ config support is defined (building upon the basis defined in `UAIR_io_base`). The config is simply a dictionary, where each key has a specific and unique ID and the values have pre-defined types, like int, float, string, etc.

This file defines the following values:

```c
enum io_context_config_errors {
    /* Error: the key doesn't exist */
    IO_CONFIG_ERROR_INVALID_KEY = IO_CONTEXT_ERROR_EXT_BASE + 0,
    /* Error: the key already exists but the type doesn't match */
    IO_CONFIG_ERROR_KEY_TYPE_MISMATCH = IO_CONTEXT_ERROR_EXT_BASE + 1,
};

enum io_config_key_type {
    /* Key doesn't exist */
    IO_CONFIG_KEY_TYPE_NOT_AVAILABLE = 0,
    /* Key exists but has an unkown type */
    IO_CONFIG_KEY_TYPE_UNKNOWN = 1,
    /* Key exists and has type uint8_t */
    IO_CONFIG_KEY_TYPE_UINT8 = 10,
    /* Key exists and has type uint16_t */
    IO_CONFIG_KEY_TYPE_UINT16 = 11,
    /* Key exists and has type uint32_t */
    IO_CONFIG_KEY_TYPE_UINT32 = 12,
    /* Key exists and has type uint64_t */
    IO_CONFIG_KEY_TYPE_UINT64 = 13,
    /* Key exists and has type blob (generic buffer) */
    IO_CONFIG_KEY_TYPE_BLOB = 14
};

enum io_context_keys {
    IO_CONTEXT_KEY_A = 0,
    IO_CONTEXT_KEY_B = 1
    // ...
};
```

The `io_context_config_errors` extend the `io_context_errors` with errors related to the config.

The `io_config_key_type` defines all the different key types currently supported.

And `io_context_keys` defines all the names (ids) of the different keys. This _enum_ must be updated by each specific module with all the different keys it needs. Having a centralized _enum_ avoids ID collisions. Each module will have a pre-defined range.

Also available are the methods to extract/read data/information:

```c
io_context_key_type UAIR_io_config_check_key(io_context& ctx, io_context_keys key);

void UAIR_io_config_read_uint8(io_context& ctx, io_context_keys key, uint8_t* out);
void UAIR_io_config_read_uint16(io_context& ctx, io_context_keys key, uint16_t* out);~
void UAIR_io_config_read_uint32(io_context& ctx, io_context_keys key, uint32_t* out);
void UAIR_io_config_read_uint64(io_context& ctx, io_context_keys key, uint64_t* out);
size_t UAIR_io_config_read_blob(io_context& ctx, io_context_keys key, void* out, size_t out_max_size);
size_t UAIR_io_config_read_blob_size(io_context& ctx, io_context_keys key);
```

And, of course, to write data:

```c
void UAIR_io_config_write_uint8(io_context& ctx, io_context_keys key, const uint8_t in);
void UAIR_io_config_write_uint16(io_context& ctx, io_context_keys key, const uint16_t in);
void UAIR_io_config_write_uint32(io_context& ctx, io_context_keys key, const uint32_t in);
void UAIR_io_config_write_uint64(io_context& ctx, io_context_keys key, const uint64_t in);
void UAIR_io_config_write_blob(io_context& ctx, io_context_keys key, const void* in, size_t in_size);
```

Other functions for maintenance:

```c
void UAIR_io_config_flush(io_context& ctx);
```

## Examples

To read a config value:

```c
io_context ctx;
UAIR_io_init_ctx(&ctx);

uint8_t key_value;
UAIR_io_config_read_uint8(&ctx, IO_CONTEXT_KEY_X, key_value);
if (ctx.error == IO_CONTEXT_ERROR_NONE)
   ; // use value
else
   ; // deal with error

```

We can "safely" read multiple values:

```c
io_context ctx;
UAIR_io_init_ctx(&ctx);

uint8_t key_value_a;
uint16_t key_value_b;
UAIR_io_config_read_uint8(&ctx, IO_CONTEXT_KEY_X, key_value_a);
UAIR_io_config_read_uint16(&ctx, IO_CONTEXT_KEY_Y, key_value_b); // no-op if ctx.error has an error
if (!ctx.error) //since IO_CONTEXT_ERROR_NONE is 0
   ; // use value
else
   ; // deal with error

```

To write a config value:

```c
io_context ctx;
UAIR_io_init_ctx(&ctx);

UAIR_io_config_write_uint8(&ctx, IO_CONTEXT_KEY_X, 10);
if (!ctx.error)
   ; // value was written
else if ((ctx.error == IO_CONTEXT_ERROR_CTX_CHECK) && (ctx.flags & IO_CONTEXT_ERROR_CTX_CHECK))
   // we can try again after a flush (this is a time consuming request)
   UAIR_io_config_flush(&ctx)
   UAIR_io_config_write_uint8(&ctx, IO_CONTEXT_KEY_X, 10);
   if (ctx.error)
      ; // fatal error, there's nothing we can do
else
   ; // fatal / unknown error, there's nothing we can do
```

# Config API

This is the API that the Controller will be using directly. It's a very thin layer which simply calls the IO Config one and keeps some data in memory for performance reasons. It's implementation resides in `UAIR_config_api.h`.

This file defines the following enums and structs:

```c
typedef enum
{
    CONFIG_ID_NONE = 0,
    CONFIG_ID_NET_TX = 1,
    CONFIG_ID_FAIR_RATIO = 2,
    CONFIG_ID_NONE_FLAG = 3,
} config_id;

typedef struct config_pair_uint8 {
   config_id id;
   uint8_t value;
} config_pair_uint8;
```

The first `enum` is simply a declaration of all the configs names (or IDs).
The `struct` `config_pair_uint8` is an helper to store / retrieve multiple values at the same time.

The file also declares the following methods:

```c
int8_t config_cache_size(int8_t);

int config_write_uint8(config_id id, uint8_t value);
int config_read_uint8(config_id id, uint8_t *value);

const config_pair_uint8* config_defaults_uint8(int* size);

int config_write_uint8s(const config_pair_uint8* pairs, int size);
int config_read_uint8s(config_pair_uint8* pairs, int size);
```

The first method updates and returns the config cache size.

The `config_write_uint8` and `config_read_uint8` methods, as the name implies, write and read a single value.

The `config_defaults_uint8` method returns de "factory default" values, regardless of what is stored.

And finally, the last two methods write and read multiple values at the same time.

## Examples

How to read, change and reset the cache:
```c
int8_t size;
size = config_cache_size(-1); // read the current value

config_cache_size(0); // disables the cache
config_cache_size(3); // sets the cache to 3 elements (and clears it)
config_cache_size(config_cache_size(-1)); // clears the cache
```

How to write and then read a single value:
```c
if (config_write_uint8(CONFIG_ID_NET_TX, 10))
	; //success

uint8_t value;
if (config_read_uint8(CONFIG_ID_NET_TX, &value))
	; //success

assert(value == 10);
```

How to obtain the default values:
```c
const config_pair_uint8* values;
int size;
values = config_defaults_uint8(&size);
```

How to write multiples values:
```c

config_pair_uint8 values[2] = {
	{CONFIG_ID_NET_TX, 10},	
	{CONFIG_ID_FAIR_RATIO, 11},
};
if (config_write_uint8s(values, 2))
	; //success
```

How to read multiples values (assuming the latest example):
```c

config_pair_uint8 values[2] = {
	{CONFIG_ID_NET_TX, 0},	
	{CONFIG_ID_FAIR_RATIO, 0},
};
if (config_read_uint8s(values, 2))
{
	assert(values[0].value == 10);
	assert(values[1].value == 11);
}
```

How to write the defaults values:
```c
const config_pair_uint8* values;
int size;
values = config_defaults_uint8(&size);

if (config_write_uint8s(values, size))
	; //success
```