# Portal Commander website

A static website for downloading Portal Commander. The site uses no application secrets or database.

Shkipper reads the existing `infrastructure/drh-mini` and `infrastructure/tertium` server entries from Envlock. `shkipper status` checks the configured targets. After reviewing server paths and DNS, use `shkipper site add dev` and `shkipper deploy dev` to set up and publish the development site; use the corresponding `prod` commands for production. The public directory is deployed as the site root.
