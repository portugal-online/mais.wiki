The purpose of this layer is to provide other modules with a way to manage audit data, which in essence is just generic data, associated with an ID.

This API will be built upon the API defined in `UAIR_io_base.h`, which provides methods to access the flash storage. The API is declared on a single file: `UAIR_io_audit.h`.

# Audit

The API just declares new `io_context` error types:
```c
enum io_context_audit_errors {
    /* Error: the ID provided is invalid */
    IO_AUDIT_ERROR_INVALID_ID = IO_CONTEXT_ERROR_EXT_BASE + 0,
    /* Error: there's no audit data associated with the ID */
    IO_AUDIT_ERROR_UNKNOWN_ID = IO_CONTEXT_ERROR_EXT_BASE + 1,
};
```

With the methods being:
```c
int UAIR_io_audit_add(io_context& ctx, const void* data, int size);

int UAIR_io_audit_retrieve(io_context& ctx, int id, void* data);

void UAIR_io_audit_dispose(io_context& ctx, int id);

int UAIR_io_audit_iter_begin(io_context& ctx);
int UAIR_io_audit_iter_next(io_context& ctx, int previous_id);
```

The first method stores a new audit, and, if successful, returns the ID generated for that log. Valid IDs are non 0 positive integers and they are managed by the Audit Logger.

The second and third methods retrieve and dispose existing audits respectively. To do that, they must received a valid ID.

Finally, the last two methods allow iterating over existing stored audits.

# Examples

To add an audit:
```c
io_context ctx;
UAIR_io_init_ctx(&ctx);

int new_id;
new_id = UAIR_io_audit_add(&ctx, ...);
if (ctx.error == IO_CONTEXT_ERROR_NONE)
   ; // audit was stored

```

To retrieve an audit:
```c
io_context ctx;
UAIR_io_init_ctx(&ctx);

int audit_size;
void* audit_data;
audit_size = UAIR_io_audit_retrieve(&ctx, id, NULL);
if (!ctx.error)
{
    audit_data = malloc(audit_size);
    UAIR_io_audit_retrieve(&ctx, id, audit_data);
    if (!ctx.error)
        ; // audit was read
}
```

To iterate all existing audits:
```c
io_context ctx;
UAIR_io_init_ctx(&ctx);

int id;
id = UAIR_io_audit_iter_begin(&ctx);
while(id && !ctx.error)
{
    //use / store id
    id = UAIR_io_audit_iter_next(&ctx, id);
}

```

To delete all existing audits:
```c
io_context ctx;
UAIR_io_init_ctx(&ctx);

int id;
id = UAIR_io_audit_iter_begin(&ctx);
while(id && !ctx.error)
{
    UAIR_io_audit_dispose(&ctx, id);
    id = UAIR_io_audit_iter_next(&ctx, id);
}

```

To calculate the total amount of size occupied by audits:
```c
io_context ctx;
UAIR_io_init_ctx(&ctx);

int id;
int total_size = 0;

id = UAIR_io_audit_iter_begin(&ctx);
while(id && !ctx.error)
{
    total_size += UAIR_io_audit_retrieve(&ctx, id, NULL);
    id = UAIR_io_audit_iter_next(&ctx, id);
}
```