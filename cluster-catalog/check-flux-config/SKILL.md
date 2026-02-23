---
name: scrape-release-notes
description: Scrapes release notes from a given GitHub repository and extract relevant information. Use when user wants to plan an upgrade of a service (ex. HelmChart) and needs to know what changes are included in the new version and if it introduces any breaking changes. The skill can extract information such as new features, bug fixes, and breaking changes from the release notes. This information can then be used to determine if the upgrade is necessary and to plan for any potential issues that may arise during the upgrade process.
---

# Scrape Release Notes

## Gather Context

### Step 1: [Gather GitHub URL]
- Ask the user for the GitHub repository URL from which they want to scrape release notes.
- Validate the URL to ensure it is a valid GitHub repository link.
- If the service doesn't have a GitHub repository, inform the user that this skill only supports GitHub repositories.

### Step 2: [Identify Current version tag name]
- Search the repository for existing tags to identify the current version.
- If the version cannot be identified, ask the user for the current version tag name of the service they are using.
- Make sure the provided version tag name exists in the repository.

Make sure to verify the exact version tag name, as some repositories may have specific naming conventions for their tags.
- <service-name>-<version> (e.g., kube-prometheus-stack-41.5.0)
- v<version> (e.g., v1.2.3)
- <version> (e.g., 1.2.3)

#### Example:
If a user wants to upgrade the HelmChart for "kuber-prometheus-stack" and says that the current version is "41.5.0", you would try to verify that "41.5.0" exists in the repository tags.
You would soon find that this version tag is invalid. Prometheus has a monorepo for all HelmCharts, so they prepend the chart name to the version tag. The correct version tag is "kube-prometheus-stack-41.5.0".
It is extremely important to verify the version tag name, as release notes are tied to specific version tags.

### Step 3: [Identify Target Version]
- Make sure you know the current version tag name before asking for the target version.
- If the user wants to upgrade to the latest version, omit this step and remember that the target version is "latest".
- Ask the user for the target version they want to upgrade to. It doesn't have to be the exact version tag name, just the version number is sufficient.
- Once you have the target version replace the version number in the current version tag name from the previous step. This will give you the target version tag name.
- Verify that the target version tag name exists in the repository.

#### Example:
If the current version tag name is "kube-prometheus-stack-41.5.0" and the user wants to upgrade to version "42.0.0", the target version tag name would be "kube-prometheus-stack-42.0.0".
Make sure to verify that "kube-prometheus-stack-42.0.0" exists in the repository tags.

### Step 4: [Final Confirmation]
Make sure you have the following information before proceeding to scrape the release notes:
- GitHub repository URL (arg: "repo_url")
- Current version tag name (arg: "current_version_tag")
- Target version tag name or "latest" if the user wants to upgrade to the latest version (arg: "target_version_tag")

## Run Scrape Release Notes Script
The script binary is under `scripts/release-notes-scraper`.
The documentation for the script is under `references/README.md`.

### Understanding Script Arguments

#### `-repo` (required): GitHub repository in format `owner/repo`
Understanding this argument is crucial as it specifies the exact repository from which to scrape release notes. The format `owner/repo` is standard for GitHub repositories, where `owner` is the username or organization name, and `repo` is the repository name.

Example: If the user provides the GitHub URL `https://github.com/prometheus-community/helm-charts`, the corresponding `-repo` argument would be `prometheus-community/helm-charts`.

#### `-tag-filter`: Filter releases by tag name using regex pattern 
If the current version tag name has a specific prefix (e.g., `kube-prometheus-stack-`), it is important to use the `-tag-filter` argument to ensure that only relevant releases are considered. This helps in filtering out unrelated tags that may exist in the repository.

Example: For the `kube-prometheus-stack-` prefix, the regex pattern would be `'^kube-prometheus-stack-.*'`. This pattern matches any tag that starts with `kube-prometheus-stack-`.

Example: For the `v` prefix, the regex pattern would be `'^v.*'`. This pattern matches any tag that starts with `v`.

#### `-min-version`: Minimum semantic version to include (e.g., `'3.5.0'`)
This is the current version that the user is using. This should be only the version number without any prefixes from arg: "current_version_tag".

#### - `-max-version`: Maximum semantic version to include (e.g., `'3.6.0'`)
This is the target version that the user wants to upgrade to. This should be only the version number without any prefixes from arg: "target_version_tag". If the user wants to upgrade to the latest version, this argument must be omitted.

#### Do not use the following arguments (let them be default)
- `-per-page`: Number of releases per page, max 100 (default: 30)
- `-max-pages`: Maximum number of pages to fetch, 0 = all (default: 0)

#### Troubleshooting
- If you encounter rate limiting issues, suggest the user provide a GitHub personal access token via the `-token` argument or set it in the `GITHUB_TOKEN` environment variable.

### Execute the Script
Construct the command to run the script using the gathered information and the appropriate arguments.

If the user wants to upgrade to the latest version:
```release-notes-scraper -repo <owner/repo> -min-version '<current-version>'```

If the user wants to upgrade to a specific target version:
```release-notes-scraper -repo <owner/repo> -min-version '<current-version>' -max-version '<target-version>'```

If the user wants to upgrade to the latest version but needs to filter by tag prefix:
```release-notes-scraper -repo <owner/repo> -tag-filter '<tag-prefix-regex>' -min-version '<current-version>'```

If the user wants to upgrade to a specific target version but neets to filter by tag prefix:
```release-notes-scraper -repo <owner/repo> -tag-filter '<tag-prefix-regex>' -min-version '<current-version>' -max-version '<target-version>'```

### Capture Output
Capture the output of the script execution, which contains the scraped release notes between the current and target versions.
This output is the vital information needed to inform the user about the changes between their current version and the target version.
Use this output to generate a summary of changes, highlighting new features, bug fixes, and any breaking changes that may impact the upgrade process.

#### Example:

Execution command:

```bash
release-notes-scraper -repo prometheus-community/helm-charts -tag-filter '^prometheus-pushgateway-.*' -min-version '3.5.0' -max-version '3.6.0'
```

Output:

Output can be found in `references/prometheus-pushgateway-changelog.md`.
