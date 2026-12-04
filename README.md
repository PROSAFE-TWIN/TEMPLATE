<!--
Copyright 2026 Fraunhofer-Gesellschaft zur Förderung der angewandten Forschung e. V.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

SPDX-FileCopyrightText: Fraunhofer-Gesellschaft zur Förderung der angewandten Forschung e.V.
SPDX-License-Identifier: Apache-2.0
-->

<!-- This file was developed with AI assistance. -->

# PROSAFE-TWIN repository template

A starting point for PROSAFE-TWIN repositories, with Apache-2.0 licensing and shared pull-request checks. Repositories created from this template receive its files, but not its repository settings.

## Repository creator checklist

After creating a repository, use the [TEMPLATE settings](https://github.com/PROSAFE-TWIN/TEMPLATE/settings) as the baseline. Administrative access is required; settings are not inherited from the template.

- [ ] **Repository preferences:** review **Settings > General** against the template, including e.g. allowed merge methods and automatic deletion of merged branches. You may of course adjust these settings according to repository-specific differences.

- [ ] **Branch rules:** in the [TEMPLATE repository](https://github.com/PROSAFE-TWIN/TEMPLATE) under **Settings > Rules > Rulesets**, export the template's branch rulesets as JSON and import them into the new repository. On GitHub Free, branch protection and branch rulesets are available for public repositories, not private repositories.

- [ ] **Private vulnerability reporting:** for public repositories, enable it under **Settings > Advanced Security**. The shared security policy and reporting form do not enable this setting.

- [ ] **Ownership and verification:** fill in [CODEOWNERS](.github/CODEOWNERS) with the repository's owners. Teams must be visible and have explicit write access.

## Included files

- [LICENSE](LICENSE): the repository's Apache-2.0 license.
- [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt): the license text required by REUSE.
- [CODEOWNERS](.github/CODEOWNERS): a placeholder for repository-specific ownership rules; no owners are assigned by default.
- [Agent guidelines](AGENTS.md): directs agents to fetch the current central guidelines and provides space for repository-specific additions. Fetching depends on the agent's capabilities and network access; the link does not provide automatic inheritance.
- [Organization checks](.github/workflows/organization-checks.yml): runs shared checks on pull requests, currently REUSE license and copyright compliance. It references the shared workflow on `main` in `PROSAFE-TWIN/.github`, so updates to those checks apply automatically.

Repository ownership and required reviews are configured separately from these files.

## Contributing

The [organization's contribution guidelines](https://github.com/PROSAFE-TWIN/.github/blob/main/CONTRIBUTING.md) cover reporting issues, submitting changes, and AI-assisted contributions. Eligible repositories use the organization's default code of conduct, security policy, and issue and pull request templates unless they provide their own corresponding files.

## License and copyright metadata

Add SPDX copyright and license headers to new files using the actual copyright holder and applicable license. For files that cannot contain comments, use a neighboring `.license` file. Preserve third-party notices and add any additional license texts under `LICENSES/`.

The [REUSE documentation](https://reuse.software/tutorial/) describes the metadata format. With the REUSE tool installed, check compliance from the repository root:

```sh
reuse lint
```
