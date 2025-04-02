GitHub Actions offers both reusable workflows and composite actions.  At a high level, the primary difference between a workflow and an action is the complexity and size/comprehensiveness of the workflow/action.  Whereas a workflow contains whole self-contained jobs, a composite action is made up of steps that form part of a job.  For more, see: https://docs.github.com/en/actions/sharing-automations/avoiding-duplication

This repo includes the following shared Workflows and Actions

# Reusable Workflows

## Diff

A self-contained job for generating a diff of frontend views across various versions of ArchivesSpace.  The workflow is intended to aid in planning for ArchivesSpace upgrades and ensure plugins that overwrite/extend frontend views remain in sync with core ArchivesSpace views.

For example, this workflow as defined on the main branch should be called like:

```
jobs:
  diff:
    uses: Smithsonian/caas-aspace-services/.github/workflows/diff.yml@main
```

# Composite Actions

## Setup ArchivesSpace

A composite action including 2 required, and 2 optional steps, for setting up ArchivesSpace in CI.  This action ensures that all our plugins are tested against a consistent ArchivesSpace, and also lightens the lift of repetitive tasks such as defining a version or versions to test again or adding a plugin to the proper plugins directory and config file before ASpace startup.

Available action inputs include:
- archivesspace-version (*required*) - based on the core [ArchivesSpace tag name](https://github.com/archivesspace/archivesspace/tags), for example `v4.0.0`
- db-port (optional) - necessary if mysql is required
- plugin (optional) - if supplied, will startup ArchivesSpace with the specified plugin name

This composite action should be called like:

```
steps:
  - name: Setup ArchivesSpace ${{ matrix.archivesspace_version }}
    uses: Smithsonian/caas-aspace-services/.github/actions/setup_archivesspace@main
    with:
      archivesspace-version: ${{ matrix.archivesspace_version }}
      db-port: ${{ env.DB_PORT }}
      plugin: ${{ github.event.repository.name }}
```

## Bootstrap

Borrowed from core ArchivesSpace, this composite action handles bootstrapping only the relevant/necessary parts of ArchivesSpace (e.g. backend only, backend and frontend and indexer, etc.).  The default bootstrap setting is `false`, so you must only specify those elements you wish to bootstrap.  It will also cache this setup for quicker runs in the future.

This composite action should be called like:

```
steps:
  - name: Bootstrap ArchivesSpace
    uses: Smithsonian/caas-aspace-services/.github/actions/bootstrap@main
    with:
      backend: 'true'
```