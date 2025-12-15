# MIPS Frontend Host

## Overview

The Frontend Host is the central web application for the Made in Portugal Store. Its role is to compose the final website by loading and rendering components provided by multiple independent microfrontends.

This page documents how the host fits into the frontend architecture and how other teams integrate with it. It is intended as reference documentation, not a step by step tutorial.

## Architectural role

The frontend architecture follows a microfrontend approach based on Module Federation.

* Each service owns and deploys its own frontend independently.
* The Host does not contain business specific UI.
* Page composition is handled at runtime by loading remote components from other microfrontends.

This setup allows teams to develop, deploy, and scale their frontends without coupling releases across the system.

## Request flow

When a user navigates to madeinportugal.store:

1. The browser loads the Host application.
2. The Host resolves the current route.
3. Required remote components are fetched from their respective microfrontends.
4. The Host renders the complete page as a single application.

Infrastructure and deployment details are documented separately in the Infrastructure wiki.

## Service endpoints

The Host is available at:

* [https://frontend.madeinportugal.store/](https://frontend.madeinportugal.store)
* [https://microfrontend-host-1054126107932.europe-west1.run.app/](https://microfrontend-host-1054126107932.europe-west1.run.app)

These endpoints serve the same application. The Host acts as the Module Federation container responsible for assembling the final UI.

## Integration model

Microfrontends are integrated into the Host through configuration rather than direct code sharing.

At a high level, integration consists of:

* Registering the remote microfrontend in the Host configuration
* Declaring which components are consumed by the Host
* Associating those components with application routes

Remote components are loaded lazily to avoid impacting initial load time and to isolate failures.

## Stability considerations

Because remote components are developed and deployed independently, the Host treats them as potentially unavailable.

For this reason:

* Remote components should be isolated where possible
* Nested remote components are wrapped with safety boundaries
* A failing microfrontend should not break unrelated pages

## Creating a new microfrontend

New microfrontends should follow the established example repository and expose only stable, well defined components to the Host.

Each microfrontend:

* Defines its own Module Federation configuration
* Explicitly exposes the components intended for external use
* Is deployed independently, typically to Google Cloud Run

A Terraform template is provided to standardize deployments.

## Ownership and support

The Frontend Host is maintained collectively by the frontend community of practice.

Questions, issues, or architectural discussions should be raised in the frontendCoP channel on Teams.