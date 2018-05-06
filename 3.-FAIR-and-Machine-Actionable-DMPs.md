# FAIR principles

The main driver for the DSW is now to offer a convenient helpful tool for data stewards and researchers. Given a limited funding, we focus on this mission now. Howevever, from a long-term perspective, the richness of knowledge contained in the Wizard definitively calls for being FAIR. On this page we track the progress of compliance with the [FAIR principles](https://www.force11.org/group/fairgroup/fairprinciples).

## Findability

### F1. (meta)data are assigned a globally unique and eternally persistent identifier.

#### Done:
- [Knowledge model (KM)](https://github.com/DataStewardshipPortal/ds-km) elements (questions, answers, experts, resources) have unique UUID (to merge)

#### To do:
- URIs of elements
- Convert the [KM](https://github.com/DataStewardshipPortal/ds-km) to RDF

### F2. data are described with rich metadata.

#### To do:
- Create RDF metadata

### F3. (meta)data are registered or indexed in a searchable resource.

#### Done:
- Everything in GitHub => Google

#### To do: ?

### F4. metadata specify the data identifier.

#### To do: ?

## Accessibility

### A1  (meta)data are retrievable by their identifier using a standardized communications protocol.
### A1.1 the protocol is open, free, and universally implementable.
### A1.2 the protocol allows for an authentication and authorization procedure, where necessary.

#### Done:
- Questions in the [Book](https://www.crcpress.com/Data-Stewardship-for-Discovery-A-Practical-Guide-for-Data-Experts/Mons/p/book/9781498753173) are retrievable by short URIs presented there.

#### To do:
- make the rest of REST API

### A2 metadata are accessible, even when the data are no longer available.

Not applicable, the data should be always available.

## Interoperability

### I1. (meta)data use a formal, accessible, shared, and broadly applicable language for knowledge representation.

The [KM](https://github.com/DataStewardshipPortal/ds-km) is now stored in JSON. In the future we want to support RDF representation.

### I2. (meta)data use vocabularies that follow FAIR principles.

TODO

### I3. (meta)data include qualified references to other (meta)data.

TODO

## Reusability

### R1. meta(data) have a plurality of accurate and relevant attributes.
### R1.1. (meta)data are released with a clear and accessible data usage license.

The license is [Apache License 2.0](https://github.com/DataStewardshipPortal/ds-km/blob/master/LICENSE).

### R1.2. (meta)data are associated with their provenance.

#### To do:
- https://github.com/DataStewardshipPortal/ds-km/issues/15

### R1.3. (meta)data meet domain-relevant community standards.

- There are not many standards in this domain, right now, we follow [RDA DMP Common Standards WG](https://www.rd-alliance.org/groups/dmp-common-standards-wg).

# Machine-Actionable DMPs

We are part of the initiative http://activedmps.org/. Here, we will post updates on concrete steps, mostly with the respect to [the identified use cases](https://doi.org/10.3897/rio.3.e13086). The work on this front will continue according to our available capacity and funding.
