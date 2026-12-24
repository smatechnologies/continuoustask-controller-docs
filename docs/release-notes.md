---
title: Kubernetes ContinuousTask Controller release notes
description: Version history and change details for Kubernetes ContinuousTask Controller, including new features and improvements.
tags:
  - type/reference
  - role/automation-engineer
  - role/system-administrator
sidebar_label: 'Release notes'
---

# Kubernetes ContinuousTask Controller 

## 3.0.0

Requires matching ACS Continuous task 26.0.3.

Requires CA-Issued (or self generated) certificate for the connection between OpCon and the Kuberenetes ContinuousTask Controller Rest-API.

Currently supports NONE or OPCON as host system targets for automated OpCon task creation.
When OpCon tasks are created an default frequency of all days is used.

### What's new

:eight_spoked_asterisk: **CON-3239** Support deployment of multiple Continuous Task Controllers to support specific namespaces. This allows controllers to be installed within the Kubernetes cluster to monitor and execute tasks within a specific namespace only.

## 2.1.0

Requires matching ACS Continuous task 26.0.3.

Requires CA-Issued (or self generated) certificate for the connection between OpCon and the Kuberenetes ContinuousTask Controller Rest-API.

Currently supports NONE or OPCON as host system targets for automated OpCon task creation.
When OpCon tasks are created an default frequency of all days is used.

### What's new

:eight_spoked_asterisk: Included certificate requirement for a /api/heartbeat request .

# ACS Continuous Task 

## 26

### 26.0.3

:eight_spoked_asterisk: The Continuous Task agent connects to the Continuous Task Controller over HTTPS and presents the client certificate set in the **Client Certificate** and **Certificate Password** fields on every call, including the heartbeat.

:eight_spoked_asterisk: The **Client Certificate** field is now required in the Continuous Task agent definition.

:eight_spoked_asterisk: The new **Validate Server Certificate** option rejects a Continuous Task Controller certificate that is untrusted, expired or does not match the **API Address**.

:eight_spoked_asterisk: When a task cannot reach the Continuous Task Controller, for example because the client certificate cannot be loaded, the task fails with the error text instead of a bare "Failed", and the job log shows the full error.




