Create a new private repository at https://github.com/pcf-guides. Each GSG lives in its own repository at GitHub under the [pcf-guides](https://github.com/pcf-guides) organization. This step requires help from an owner on the pcf-guides organization. Name the repo draft-gs-<name of guide>. Ultimately, the “draft” part of the title will be dropped when the new guide is ready to be published. The Cosmos web site is designed to look for all gs-* repositories and publish those to the guides section. By initially naming the repository with a _draft_ prefix, Cosmos will ignore the repository.

Draft:

    draft-gs-service-registry

Published:

    gs-service-registry

## Configure description

The description field in the repository is used on the Cosmos web site to display the title and description for each guide. Edit the description to include the title and description separated by a double colon “::”. This is used by the Cosmos web site to parse the two values. Enter the Cosmos URL for the guide in the repository website field. Do not include “draft”.

Description format:

    <title> :: <description>

URL:

    http://cosmos-dev.cfapps.io/guides/gs/service-registry/

> **Note:** do not use HTTPS URL

## Add collaborators

Add _committers_, _administrators_, and _viewers_ teams to the repository collaborators. 

