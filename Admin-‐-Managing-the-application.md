## Overview

The `admin` application role is required for operations described on this page.

## Service Management

### Start the Service
Creates and starts the RelationalAI service.

```sql
CALL relationalai.app.start_service('<control_plane_compute_pool>','<warehouse>');
```

### Drop the Service

```sql
CALL relationalai.app.drop_service();
```

### Suspend the Service

```sql
CALL relationalai.app.suspend_service();
```

### Resume the Service

```sql
CALL relationalai.app.resume_service();
```
