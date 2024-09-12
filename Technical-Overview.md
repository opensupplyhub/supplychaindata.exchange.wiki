# Technical Overview

## Core

The draft core schema of [the SCDEX standard can be found here](https://github.com/opensupplyhub/supplychaindata.exchange.schema/blob/main/schema/schema.md), and this wiki page is a longer discussion on why each field is included, the different standards that are referenced within the exchange standard, and considerations of how the standard might be implemented for different use cases.

Our main objective for the SCDEX is to align on a format for publishing information about supply chain locations and the organizations affiliated with them in machine readable JSON. The main parts of the schema are locations, organizations, and affiliations. 

### Locations
This refers to the geospatial data about where a supply chain location is located. This might look like coordinates, an address, a field boundary, a region, or any point of surface area on earth. We prioritize referencing existing data standards, which is why the schema includes  optional fields for coordinates, country, or address but required field for "one of IDs". Some of these IDs can be used both as location and organization identifiers, and the IDs that the exchange standard recommends can be found [here].

### Organizations
This refers to the [...]

## Extensions
[...]


_The SCDEX technical standard is current under review but open issues for comment can be found [here](https://github.com/opensupplyhub/supplychaindata.exchange.schema/issues). Please chime in and contribute to any open discussions, and join in any of the technical working sessions through this [calendar here](https://calendar.google.com/calendar/embed?src=c_fd4d5a796ed9aa10910af10faaed09247ccac713ef9b77cf4d7874db20304398%40group.calendar.google.com&ctz=America%2FDenver)._