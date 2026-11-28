# From a validated revision to a registry digest

A maintainer inspecting a published image needs to answer two questions. Which source revision went into the build? Which image content did the registry receive?

## Follow one build

1. CI validates a specific commit, including the MySQL-backed suite. The build uses that validated revision.
2. CI builds the application and web server images, inspects their contents and checks their source and revision metadata.
3. Publication requires an authorised revision and a successful validation job. After publishing, CI resolves the registry digest for each image and compares the image configuration referenced by the registry with the local build.

## Where the evidence ends

GitHub Actions recorded two successful validation runs on 27 November 2026. The distribution run also completed the image build, inspection, publication and digest checks. The reviewed gate still names the previous repository identity. Revalidation after the migration remains pending.

A digest identifies content. Establishing publisher trust needs separate evidence. The recorded jobs provide no target-host acceptance, uptime measurement or verified recovery on that host.

[Back to GOIKOL](../README.md)
