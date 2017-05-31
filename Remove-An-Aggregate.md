In order to remove an aggregate from the service registry, the steps in
[Add An Aggregate](https://github.com/GENI-NSF/geni-ch/wiki/Add-An-Aggregate)
must, in essence, be reversed.

1. [Remove from aggregate data](#remove-from-aggregate-data)
1. [Remove from Makefile](#remove-from-makefile)
1. [Remove from RPM spec](#remove-from-rpm-spec)
1. [Remove from database](#remove-from-database)

# Remove from aggregate data

data/sr/aggdata.csv

# Remove from Makefile

data/Makefile

# Remove from RPM spec

geni-chapi.spec

# Remove from database

## Remove from service_registry_attributes

Replace `INSERT-URN-HERE` with the actual URN.

```sql
delete from service_registry_attribute 
  where service_id = (select id from service_registry 
          where service_urn = 'INSERT-URN-HERE');
```

## Remove from service_registry

Replace `INSERT-URN-HERE` with the actual URN.

```sql
delete from service_registry
  where service_urn = 'INSERT-URN-HERE';
```

## (optional) Remove CA cert from service registry

This one uses the short name instead of the URN.

```sql
delete from service_registry
  where service_type = 7
    and short_name = 'INSERT-SHORT-NAME-HERE';
```
