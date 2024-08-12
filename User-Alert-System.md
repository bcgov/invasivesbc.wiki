# Prompt System
The alert system was made to overhaul the MUI `Snackbar` system that has limitations by way of displaying on item. The solution boasts a versatile fix for customizing information while displaying Toasts

## Table of Contents

1. [Controller](#controller)
2. [Alerts](#modals)

```mermaid
---
title: Workflow 
---
sequenceDiagram
participant User
participant Website UI
participant Redux
participant Alert Controller
participant Alert

User->>Website UI: User turns on 'Track me Geo'
Website UI->>Redux: Dispatch call to Reducer (using auto-close)
Redux->>Alert Controller: Update state with new Alert entry
Alert Controller ->> Alert: Controller displays alert
Alert Controller-->>Redux: After Timeout, Controller pushes delete action to redux
Redux -->> Alert Controller: State updated 
Alert Controller -->> Alert Controller: Rerenders without the Alert

```
## Controller

The Alert Controller manages the Toast system by way of an array.
Array elements can contain an optional auto close parameter to be self-resolving

## Alerts

![image](https://github.com/user-attachments/assets/09972801-2f9d-42b7-86dd-bc4e12f3152c)

The Modal design is scalable with customization options between Severity and displayed Icons using enumerators. Icons can be expanded on my updating the imports in the controller, and adding values to the Enumerator that defines them.
