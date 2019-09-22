# Rakenne - Centralised Configuration for netcore

## What is it?

Rakenne is a library for centralising configuration in a data source, currently supporting Mongo and Azure's CosmosDB SQL API.

The aim is to help teams that work remotely, and also onboarding new developers, by having a central set of application settings that can be retrieved on a per-environment (or a per-environment and per-tenant) basis.

This reduces the risk of private values being pushed up to repositories and the occasional battle of appsettings being pushed up to a repo.

You obviously still need some appsettings in order to reach the database, but these values can be stored in shared documentation, and you are still reducing the surface for uploading values that should never be in the public domain.