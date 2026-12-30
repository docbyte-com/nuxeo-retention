[![Build Status](https://jenkins.platform.dev.nuxeo.com/buildStatus/icon?job=retention/nuxeo-retention/lts-2025)](https://jenkins.platform.dev.nuxeo.com/job/retention/job/nuxeo-retention/job/lts-2025/)

# Nuxeo Retention

The Nuxeo Retention addon adds the capability to create and attach retention rules to documents in order to perform advanced record management

For more details around functionalities, requirements, installation and usage please consider this addon [official documentation](https://doc.nuxeo.com/nxdoc/nuxeo-retention-management/).

## This fork

Docbyte Vault only uses the backend library, `com.docbyte.nuxeo.retention:nuxeo-retention`. The Web UI module and the marketplace package were removed in 27.1: Vault has its own UI and its own package (`vault-core-retention-package` in vault-core).

Vault 2026.1 and 2026.2 still install the package, in the published version `2026.02.28-14`. A fix for those releases needs a branch from before the removal.

- **nuxeo-retention**: the library
- **ci**: pipeline files of the original project, not used by Docbyte

## Build and test

```shell script
mvn clean install
```

# About Nuxeo

The [Nuxeo Platform](http://www.nuxeo.com/products/content-management-platform/) is an open source customizable and extensible content management platform for building business applications. It provides the foundation for developing [document management](http://www.nuxeo.com/solutions/document-management/), [digital asset management](http://www.nuxeo.com/solutions/digital-asset-management/), [case management application](http://www.nuxeo.com/solutions/case-management/) and [knowledge management](http://www.nuxeo.com/solutions/advanced-knowledge-base/). You can easily add features using ready-to-use addons or by extending the platform using its extension point system.

The Nuxeo Platform is developed and supported by Nuxeo, with contributions from the community.

Nuxeo dramatically improves how content-based applications are built, managed and deployed, making customers more agile, innovative and successful. Nuxeo provides a next generation, enterprise ready platform for building traditional and cutting-edge content oriented applications. Combining a powerful application development environment with
SaaS-based tools and a modular architecture, the Nuxeo Platform and Products provide clear business value to some of the most recognizable brands including Verizon, Electronic Arts, Sharp, FICO, the U.S. Navy, and Boeing. Nuxeo is headquartered in New York and Paris.
More information is available at [www.nuxeo.com](http://www.nuxeo.com).