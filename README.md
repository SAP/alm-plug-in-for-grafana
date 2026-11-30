[![CI](https://github.com/SAP/alm-plug-in-for-grafana/actions/workflows/main_ci.yaml/badge.svg)](https://github.com/SAP/alm-plug-in-for-grafana/actions/workflows/main_ci.yaml)
[![REUSE status](https://api.reuse.software/badge/github.com/SAP/alm-plug-in-for-grafana)](https://api.reuse.software/info/github.com/SAP/alm-plug-in-for-grafana)

# ALM Plugin for Grafana

[![Latest release](https://img.shields.io/github/v/release/SAP/alm-plug-in-for-grafana)](https://github.com/SAP/alm-plug-in-for-grafana/releases/latest)

The ALM plugin for Grafana connects **SAP Cloud ALM** or **SAP Focused RUN** to Grafana so you can build dashboards for application lifecycle management. It retrieves data through a REST interface and supports table and time series formats.

For SAP Cloud ALM, the plugin uses the [SAP Cloud ALM Analytics API](https://api.sap.com/api/CALM_ANALYTICS/overview). The API provides REST and OData endpoints for building dashboards and reports from the analytics data it exposes.

The SAP Cloud ALM Analytics API lets you:

- Access analytics through a single entry point.
- Combine analytics data across SAP Cloud ALM use cases through a standard API.
- Retrieve time series and table data through the same interface.
- Use analytics in SAP Analytics Cloud or other OData consumers without writing code.
- Build integrations with third-party frontend applications.


## Compatibility

- **Grafana** >= 12.0 (built against Grafana 12.x APIs)
- **SAP Cloud ALM** Analytics API
- **SAP Focused RUN** 3.0 FP01 (Beta) and higher


## Content

This repository contains the [data source plugin](sap-alm-dp-api-datasource). See the [data source plugin documentation](sap-alm-dp-api-datasource/README.md) for installation, setup, and query configuration.


## Getting Started

1. [Build and install the data source plugin](sap-alm-dp-api-datasource/README.md#package-assembly) in your Grafana instance.
2. [Configure your SAP Cloud ALM or SAP Focused RUN connection](sap-alm-dp-api-datasource/README.md#setup).
3. [Configure queries](sap-alm-dp-api-datasource/README.md#query-configuration) to build your dashboards.


## Want to Learn More?

Learn more about SAP Cloud ALM:

- [SAP Cloud ALM on SAP Support Portal](https://support.sap.com/en/alm/sap-cloud-alm.html)
- [SAP Community for application lifecycle management](https://community.sap.com/topics/application-lifecycle-management)
- [SAP Cloud ALM video playlist](https://www.youtube.com/playlist?list=PLFrwZZeBUtfiJyWpJ2nmokXOFSue_Z7sQ)

Explore the SAP Cloud ALM APIs:

- [API Guide for SAP Cloud ALM on SAP Help Portal](https://help.sap.com/docs/cloud-alm/apis/about)
- [SAP Cloud ALM APIs on SAP Business Accelerator Hub](https://api.sap.com/package/SAPCloudALM)


## How to Obtain Support

[Open a GitHub issue](https://github.com/SAP/alm-plug-in-for-grafana/issues) to report a bug or ask a question about the plugin or its documentation.

For questions and discussions about SAP Cloud ALM, visit the [SAP Community page for application lifecycle management](https://community.sap.com/topics/application-lifecycle-management).


## Contributing

See the [contribution guidelines](CONTRIBUTING.md).


## License

Copyright (c) 2026 SAP SE or an SAP affiliate company. All rights reserved. This project is licensed under the Apache Software License, version 2.0 except as noted otherwise in the [LICENSE](LICENSE) file.
