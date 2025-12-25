Azure DevOps Pipeline – Step-by-Step Explanation
1. Pipeline Overview

This YAML file defines the main CI pipeline for the AMT GO Java project.

The pipeline is responsible for:

Building Java and Angular code

Running unit and integration tests

Performing SonarQube code analysis

Managing release versions

Publishing build artifacts

2. Pipeline Parameters
parameters:

Purpose

Parameters allow users to control pipeline behavior when running it manually from Azure DevOps.

2.1 setNewReleaseVersion
- name: setNewReleaseVersion
  displayName: Set a new release version?
  type: boolean
  default: false


What happens

Displays a checkbox in the Run Pipeline screen

If true:

Maven project version is updated

If false:

Version update steps are skipped

2.2 newReleaseVersion
- name: newReleaseVersion
  displayName: New release version to set
  type: string


What happens

User enters a version number (example: 1.3.0)

Used only when setNewReleaseVersion = true

2.3 runBuildTestAnalysePublishJob
- name: runBuildTestAnalysePublishJob
  type: boolean
  default: true


What happens

Controls the main build job

If disabled:

Build

Tests

SonarQube

Artifact publishing
will NOT run

2.4 runBuildSmoketestPublishJob
- name: runBuildSmoketestPublishJob
  type: boolean
  default: true


What happens

Controls execution of smoke test job

Smoke tests perform basic validation after build

3. Pipeline Trigger
trigger:

3.1 Batch Mode
batch: true


What happens

If multiple commits are pushed quickly:

Older pipeline runs are canceled

Only the latest commit is built

3.2 Branch Filter
branches:
  include:
    - develop


What happens

Pipeline runs automatically only on develop branch

3.3 Path Filter
paths:
  exclude:
    - "wiki/**"


What happens

Pipeline does NOT run if only wiki files are changed

4. Agent Pool
pool:
  name: azure-vmss-ubuntu-ltcoe


What happens

Pipeline runs on a Linux (Ubuntu) VM

VM is part of a VM Scale Set

5. Pipeline Variables
variables:

Important Variables
Variable	Purpose
JDK_VERSION	Java version
NODE_VERSION	Node.js version
ANGULAR_CLI_VERSION	Angular CLI version
PYTHON_VERSION	Python version
MAVEN_OPTS	Maven memory & cache settings

Variables are reused across the pipeline using $(VARIABLE_NAME).

6. Stages
stages:
- stage: CreateArtifacts


What happens

Defines a logical phase of the pipeline

Contains multiple jobs

7. Job: BuildTestAnalysePublish
jobs:
- job: BuildTestAnalysePublish


Purpose

Builds code

Runs tests

Performs analysis

Publishes artifacts

8. Checkout Source Code
- checkout: self
  clean: true


What happens

Pulls latest code from repository

Cleans workspace before build

9. Git Configuration
git config --global user.email "javabuild@avanade.com"
git config --global user.name "Azure Pipeline"


Why

Required when pipeline modifies files (example: version updates)

Ensures commits have valid author details

10. NPM Configuration
cp .npmrc $(agent.tempdirectory)
npmAuthenticate


What happens

Copies .npmrc file

Authenticates with private NPM registry

11. Maven Configuration
mkdir ~/.m2
cp settings.xml ~/.m2/
MavenAuthenticate


What happens

Creates Maven configuration directory

Injects credentials for private Maven repositories

12. Install Node.js
- task: UseNode@1


What happens

Installs required Node.js version

Used for Angular frontend build

13. Display Angular CLI Version
ng version


Purpose

Confirms Angular CLI is installed correctly

14. SonarQube Preparation
- task: SonarQubePrepare@7


What happens

Configures SonarQube scanner

Prepares environment for code analysis

15. Maven Build
mvn clean install -DskipUnitTests=true


What happens

Compiles Java code

Creates build artifacts

Skips unit tests for speed

16. Unit Tests
mvn test -DskipIntegrationTests=true


What happens

Runs fast unit tests

Validates individual components

17. Integration Tests
mvn verify -DskipUnitTests=true


What happens

Runs integration tests

Validates interaction between components

18. SonarQube Analysis
- task: SonarQubeAnalyze


What happens

Analyzes code quality

Checks:

Bugs

Vulnerabilities

Code smells

Pipeline may fail if quality gate fails

19. Release Version Handling
Remove Snapshot Version
mvn versions:set -DremoveSnapshot

Set New Release Version
mvn versions:set -DnewVersion=${{ parameters.newReleaseVersion }}


Condition

Runs only if:

setNewReleaseVersion = true

Branch is develop

20. Final Build & Artifact Publishing
mvn clean install


What happens

Final production build

Artifacts are published to Azure DevOps

21. Conditions Usage
condition: and(succeeded(), eq(variables.isDevelop, 'true'))


What happens

Step runs only if:

Previous steps succeeded

Branch is develop
