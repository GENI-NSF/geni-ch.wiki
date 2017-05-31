This wiki page describes the steps to add aggregates to or remove aggregates from the service registry.
The GENI Portal gets the list of aggregates from the service registry, so it will automatically update
most of its data. There are a couple of things that should be updated on the portal though, see below.

# Table of Contents

1. [Add an aggregate](#add-an-aggregate)
2. [Remove an aggregate](#remove-an-aggregate)
3. [Update portal data](#update-portal-data)

# Add an aggregate

## Gather the required information

The following information is required to add an aggregate to the service registry:

| Item | Description |
| ---- | ----------- |
| shortname | Short name of the aggregate, matches the nickname used by omni |
| longname | Human readable name for the aggregate. This is displayed on the portal. |
| description | Text description of the aggregate. This isn't used anywhere. |
| URN | URN of aggregate. Must satisfy the [GENI URN requirements](https://github.com/GENI-NSF/geni-docs/blob/master/GeniApiIdentifiers.adoc). |
| URL | URL of the AM. If there is more than one, choose the URL for the AM API v2 endpoint. |
| UI Type | A single UI type. See [UI Types](#ui-types) below. |
| UI Categories | A space separated list of categories. See [UI Categories](#ui-categories) below. |
| Speaks For | 'Y' if the aggregate supports speaks-for authorization. 'N' if it does not. |

### UI Types

The UI type is used to group aggregates with similar capabilities. The list of possible UI types is:

| Type | Description |
| ---- | ----------- |
| ui_instageni_am | InstaGENI |
| ui_exogeni_am | ExoGENI |
| ui_foam_am | FOAM |
| ui_other_am | Other (including OpenGENI) |

### UI Categories

    Note: Every aggregate must have one and only one of 
        ui_prod_cat, ui_dev_cat, ui_experimental_cat. Likewise, every aggregate
        gets one and only one of ui_compute_cat and ui_network_cat. 
        ui_stitchable_cat and ui_federated_cat are optional attributes.

    ui_compute_cat: Is this aggregate a compute aggregate (provides PCs / VMs)
    ui_network_cat : Is this aggregate a network aggregate 
        (provides paths / flows)
    ui_prod_cat: Is this aggreate deemed to be 'production' 
       i.e. the aggregate is stable and running according to documented
       procedures in the aggregate-providers agreement.
    ui_dev_cat : Is this aggregate deemed to be 'development' 
       i.e. the aggregate is under development and isn't considered
       to be stable (could come down at any time, may have bugs or 
       new untested features)
    ui_experimental_cat: Is this aggregate deemed to be 'experimental'
        i.e. the aggregate provides new experimental capabilities to
        ressearchers, and is, like 'development', provided without
        stability assurances. 
    ui_stitchable_cat: Is this aggregate stitchable (listed in SCS, connected
        to a switch configured with stitching VLANs etc.)
    ui_federated_cat : Is this agggregate a member of a different (non-GENI)
        federation, and is federated by mutual agreement between GENI and
        the aggregate's federation?
   Speaks-for: Y if the aggregate handles speaks-for credentials, N if not. 
        Currently, this is Y for InstaGENI and OpenGENI aggregates, N for ExoGENI 
        and FOAM aggregates.

# Remove an aggregate

Not documented yet.

# Update portal data

## Update Jacks context

See the portal's [Jacks context wiki page](https://github.com/GENI-NSF/geni-portal/wiki/Jacks-Context).

## Update map data

See the portal's [update map wiki page](https://github.com/GENI-NSF/geni-portal/wiki/Update-Map).