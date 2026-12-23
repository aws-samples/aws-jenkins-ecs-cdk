# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2023-04-07

### Added

- Initial Release

## Features
- Jenkins Configuration as Code with required plugins.
- Jenkins Configuration with Amazon ECS plugin.
- Jenkins custom controller and agent container builds with private root CA import.
- Jenkins global environment variables and sample job configurations as code.
- Jenkins sample cross account (workload) deployment from DevOps account.
- Jenkins persistent file system leveraging EFS.
- Jenkins sample job configurations as code and sample CloudFormation templates demonstrating integration with Github.
- Jenkins Private Certificate Authority setup with self-signed (default mode) certificate and optional AWS Private CA mode. 
- Jenkins deployment to private hosted zone with restricted access from Bastion host.
- Leveraging values from Secrets Manager and Parameter Store in CDK.
- CDK Pipeline using parallel stages and post hooks.
- CDK Code Build authentication with Docker Registry using Secrets Manager.
- Docker cached build and image tag versioning using parameter store.
- ECR Repo Creation, Lifecycle rules and Container Scanning.
- Dynamic variables using CDK context.json.
- CDK Unit tests for the CDK project.


## [1.0.1] - 2023-07-25

### Added

- CDK upgrade and minor updates

## Features
- Upgrade CDK to 2.88.0
- Updated the Jenkins Configuration Plugin.
- Updated README and steps.

## [Unreleased]

### Changed

- Jenkins controller image moved from `lts-jdk11` to `2.580.3-lts-jdk21`; agent image from `latest-jdk11` to `3398.v6017b_7079644-2-jdk21`. Jenkins no longer supports Java 11 or 17.
- Plugins: configuration-as-code 2165.vcf993974c8eb_, workflow-aggregator 608.v67378e9d3db_1, amazon-ecs 1.50, pipeline-aws 779.v9ca_09b_01e5f3, git 5.11.1, github 1.48.0, job-dsl 3759.v91c1108cc4dd.
- Removed the deprecated `agentProtocols` setting from `jenkins.yaml`.
- `jenkins.yaml` is installed as `jenkins.yaml.override`, so the image config replaces the copy kept on EFS.
- Controller task role can call `ecs:ListTagsForResource` on task definitions, required by amazon-ecs 1.47 and later.
