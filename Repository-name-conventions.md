In the interests of consistency and sorting and grouping in the GitHub UI, we've established conventions about the way repositories and packages are named within this organization. If you'd like to contribute an SDK or a runner image, please follow these guidelines.

For a programming language or environment `${LANGUAGE}`, here are the patterns that we follow:

## SDK

*Client-side bindings that let users submit jobs to a Cloudpipe cluster in a particular language.*

 * **GitHub repository name:** `cloudpipe/sdk-${LANGUAGE}`
 * **package manager name:** `cloudpipe`

## Runner

*The Docker image used to accept and execute jobs submitted by the corresponding SDK.*

 * **GitHub repository name:** `cloudpipe/runner-${LANGUAGE}`
 * **DockerHub automated build:** `cloudpipe/runner-${LANGUAGE}`
 * **package manager name:** `cloudpipe-runner` *(if applicable)*
 * **executible command:** `cloudpipe-${LANGUAGE}-runner`