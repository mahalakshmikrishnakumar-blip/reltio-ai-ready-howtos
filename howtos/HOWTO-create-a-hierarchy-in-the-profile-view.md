# HOWTO: Create a hierarchy in the Profile view

Organize your entities into parent-child structures — configure hierarchy types in your tenant, enable the Hierarchy tab in the UI, and build hierarchy instances directly from the Profile view.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#000066', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#0000CC', 'lineColor': '#000033', 'textColor': '#000033', 'secondaryColor': '#f5f5f5', 'tertiaryColor': '#f0f4ff', 'edgeLabelBackground': '#f0f4ff', 'clusterBkg': '#f0f4ff', 'clusterBorder': '#0000CC'}, 'themeCSS': '.edgeLabel { color: #000033 !important; background-color: #f0f4ff !important; font-weight: 500 !important; } .edgeLabel rect, .edgeLabel foreignObject { fill: #f0f4ff !important; }', 'flowchart': {'nodeSpacing': 40, 'rankSpacing': 55, 'curve': 'basis', 'padding': 12}}}%%
flowchart LR
    A[Configure hierarchy types] --> B[Enable Hierarchy tab]
    B --> C[Open profile]
    C --> D{Create or import?}
    D -- Create --> E[Build hierarchy]
    D -- Import --> F[Upload file]
    E --> G[Add nodes]
    F --> G
    G --> H[Move or copy nodes]
```

## Overview

This guide walks you through the end-to-end process of setting up and using hierarchies in the Reltio Hub Profile view. You'll configure the backend and UI settings, then create, import, and manage hierarchy structures for your entities.

This guide is for these Reltio roles: **Data Steward**, **Reltio Configurator**, **System Administrator**. For more information on data unification roles in the Reltio Context Intelligence Platform, see [About roles](https://docs.reltio.com/en/roles/about-roles).

## Contents

1. [Getting started](#1-getting-started)
2. [Key concepts](#2-key-concepts)
3. [Configure tenant business settings for hierarchy](#3-configure-tenant-business-settings-for-hierarchy)
4. [Configure UI settings for the Hierarchy tab](#4-configure-ui-settings-for-the-hierarchy-tab)
5. [Create a hierarchy in the Profile view](#5-create-a-hierarchy-in-the-profile-view)
6. [Import a hierarchy from a file](#6-import-a-hierarchy-from-a-file)
7. [Add parent and child nodes](#7-add-parent-and-child-nodes)
8. [Move or copy hierarchy nodes](#8-move-or-copy-hierarchy-nodes)
9. [Troubleshooting](#9-troubleshooting)
10. [Further reading](#10-further-reading)
11. [Glossary](#glossary)

## 1. Getting started

Before you begin, confirm the following:

- A Reltio tenant hosted on **AWS**. Hierarchy in the Profile view is currently available only in AWS environments — support for GCP and Azure will be available in a future release.
- Access to the [tenant business configuration](#glossary) (admin role required) to define [hierarchy types](#glossary).
- Access to the UI configuration (`config.json`) to enable the **Hierarchy** tab.
- The `ROLE_API` or `MDM.Data.Hr` permission assigned to your account (for creating and editing hierarchies).
- At least one [entity type](#glossary) configured in your tenant with profiles you want to organize into hierarchies.

> **Learn more:** [Hierarchy perspective](https://docs.reltio.com/en/applications/hub/profiles-at-a-glance/profile-perspectives-tabs/profile-perspectives-navigation/hierarchy-perspective) in the Reltio documentation.

## 2. Key concepts

Before working with hierarchies, understand these core terms:

- **[Hierarchy type](#glossary)** — a named classification (such as "Organization Hierarchy" or "Location Hierarchy") defined in the tenant business configuration. Each hierarchy type has a URI and an optional list of allowed entity types.
- **[Hierarchy instance](#glossary)** — a specific hierarchy structure created for an entity using a hierarchy type. A single entity can have multiple hierarchy instances of different types.
- **[Hierarchy tab](#glossary)** — the tab in the Profile view that displays and manages hierarchy instances for a selected entity. It must be enabled through UI configuration.
- **Versioning** — when enabled on a hierarchy instance, you can create multiple versions of the same hierarchy, each with its own name, start date, and end date. This lets you track how an organizational structure changes over time.
- **Effective date** — a date filter that adjusts the displayed hierarchy structure to match a specific point in time, based on the start and end dates of versioned hierarchy connections.

> **Learn more:** [Hierarchy perspective](https://docs.reltio.com/en/applications/hub/profiles-at-a-glance/profile-perspectives-tabs/profile-perspectives-navigation/hierarchy-perspective) in the Reltio documentation.

## 3. Configure tenant business settings for hierarchy

Define hierarchy types in your tenant business configuration before you can create hierarchies in the Profile view. Each hierarchy type entry specifies a URI, an optional label, and an optional list of entity types that can use it.

### Hierarchy type fields

The following fields are available for each hierarchy type:

| Field | Required | Description |
|---|---|---|
| `uri` | Yes | URI of the hierarchy type. Must follow the pattern `configuration/hierarchyTypes/{{HierarchyTypeName}}`. |
| `label` | No | Display label shown in the UI when selecting a hierarchy type. |
| `allowedEntityTypes` | No | Array of entity type URIs that can use this hierarchy type. If omitted, the hierarchy type is available to all entity types. |

### Add hierarchy types to the tenant business configuration

Add a `hierarchyTypes` section to your tenant business configuration. Here's an example with three hierarchy types — one open to all entity types, one restricted to locations, and one restricted to healthcare entities:

```json
"hierarchyTypes": [
  {
    "uri": "configuration/hierarchyTypes/CommonHierarchy"
  },
  {
    "uri": "configuration/hierarchyTypes/LocationHierarchy",
    "allowedEntityTypes": [
      "configuration/entityTypes/Location"
    ]
  },
  {
    "uri": "configuration/hierarchyTypes/EntityHierarchy",
    "label": "Hierarchy type for Entity",
    "allowedEntityTypes": [
      "configuration/entityTypes/HCP",
      "configuration/entityTypes/HCO"
    ]
  }
]
```

### Retrieve the hierarchy configuration

Verify your hierarchy types with this API call:

```
GET /{{tenant}}/configuration/hierarchyTypes
```

This request requires an admin role and a bearer token.

### Inheritance behavior

When `hierarchyTypes` entries with the same `uri` exist at multiple configuration levels, values are resolved as follows:

- **`label`** — the L3 value overrides the inherited value.
- **`allowedEntityTypes`** — values are merged from L2 and L3.

> **Learn more:** [Configure tenant business settings for hierarchy](https://docs.reltio.com/en/applications/hub/profiles-at-a-glance/profile-perspectives-tabs/profile-perspectives-navigation/hierarchy-perspective/configure-tenant-business-settings-for-hierarchy) in the Reltio documentation.

## 4. Configure UI settings for the Hierarchy tab

The **Hierarchy** tab is configured in `config.json` as a profile screen with `class: "Hierarchy"`. To display the tab in the Profile view for an entity type, add a Hierarchy screen object to the top-level `profile` array.

### Hierarchy tab fields

The following fields are supported:

| Field | Required | Description | Example |
|---|---|---|---|
| `class` | Yes | Identifies the screen type. Must be `"Hierarchy"`. | `"class": "Hierarchy"` |
| `label` | Yes | Tab label shown in the Profile view. | `"label": "Hierarchy"` |
| `visible` | No | Restricts the tab to specific entity types. If omitted, the tab appears for all entity types. | `"visible": ["configuration/entityTypes/HCO"]` |
| `canRead` | No | Lists the roles allowed to see the tab. | `"canRead": ["ROLE_ADMIN", "ROLE_USER"]` |

### Add the Hierarchy tab to config.json

Place the Hierarchy object inside the `profile` array alongside your other profile screens (such as Profile and Relationships):

```json
{
  "layout": [...],
  "pivoting": [...],
  "profile": [
    {
      "class": "Profile",
      "label": "HCO Profile",
      "visible": ["configuration/entityTypes/HCO"],
      "entityTypes": {
        "configuration/entityTypes/HCO": {
          "views": [...],
          "layout": [...]
        }
      }
    },
    {
      "class": "Relationships",
      "label": "Relationships",
      "visible": ["configuration/entityTypes/HCO"]
    },
    {
      "class": "Hierarchy",
      "label": "Hierarchy",
      "visible": ["configuration/entityTypes/HCO"]
    }
  ],
  "properties": {...}
}
```

### Minimal example

To add a basic Hierarchy tab for the HCP entity type:

```json
{
  "class": "Hierarchy",
  "label": "Hierarchy",
  "visible": ["configuration/entityTypes/HCP"]
}
```

> **Note:** Before configuring the UI tab, make sure the required tenant business configuration and tenant physical configuration for hierarchy are in place.

> **Learn more:** [Configure UI settings for the Hierarchy tab](https://docs.reltio.com/en/applications/hub/profiles-at-a-glance/profile-perspectives-tabs/profile-perspectives-navigation/hierarchy-perspective/configure-ui-settings-for-the-hierarchy-tab) in the Reltio documentation.

## 5. Create a hierarchy in the Profile view

Create a new [hierarchy instance](#glossary) when you need to organize an entity within a [hierarchy type](#glossary), prepare a hierarchy for future updates, or create a new versioned hierarchy instance.

Follow these steps to create a hierarchy:

1. In the Reltio Hub, select the profile you want to view.
2. In the Profile view, select the **Hierarchy** tab. If no hierarchy exists for the profile, the tab shows an empty state with options to create a new hierarchy or import one.
3. Select **+New Hierarchy** and then select **Create**.
4. From the **Hierarchy type** dropdown, select the type of hierarchy you want to create. The hierarchy types available here are those configured in the tenant business configuration where the current entity type is included in the `allowedEntityTypes` list.
5. In the **Hierarchy name** field, enter a name for the hierarchy.
6. To create a versioned hierarchy, select **Enable versioning**.
7. In the **Version name** field, enter a name for the version.
8. In the **Start Date** and **End Date** fields, select the date range for which the version is valid.
9. Under **Initial connection to entity name**, select **Add child** or **Add parent**.
10. Select the entity for the initial connection.
11. Select **Save**.

The new hierarchy instance is created and appears in the **Hierarchy** tab for further updates.

> **Learn more:** [Add a hierarchy in the Profile view](https://docs.reltio.com/en/objectives/manage-profiles/profile-management-at-a-glance/profile-management-operation/add-a-hierarchy-in-the-profile-view) in the Reltio documentation.

## 6. Import a hierarchy from a file

Use this approach when a profile doesn't yet have a hierarchy and you want to load the hierarchy structure from a supported `.csv` or `.json` import file instead of building it manually.

Follow these steps to import a hierarchy:

1. In the Reltio Hub, select the profile you want to view.
2. In the Profile view, select the **Hierarchy** tab. If no hierarchy exists for the profile, the tab shows an empty state with the message **Create your first hierarchy**.
3. Select **+New Hierarchy** and then select **Import from file**.
4. In the **Import hierarchy** dialog, select **DOWNLOAD TEMPLATE** to get the import template.
5. Open the downloaded file and enter your hierarchy data following the template structure.
6. In the **Select file** area, drag the completed file into the dialog, or select **BROWSE** to locate the file.
7. Select **IMPORT HIERARCHY**.

After the import completes, the hierarchy instance appears in the **Hierarchy** tab and is available for review and further updates.

> **Note:** You must have access to a hierarchy template. Use the **DOWNLOAD TEMPLATE** option in the import dialog to get the correct format for your tenant.

> **Learn more:** [Import a hierarchy in the Profile view](https://docs.reltio.com/en/objectives/manage-profiles/profile-management-at-a-glance/profile-management-operation/import-a-hierarchy-in-the-profile-view) in the Reltio documentation.

## 7. Add parent and child nodes

After creating a hierarchy, expand it by connecting other profiles as parent or child nodes.

Follow these steps to add nodes:

1. In the Reltio Hub, select the profile you want to view.
2. In the Profile view, select the **Hierarchy** tab.
3. In the **Hierarchy type** list, select the hierarchy you want to update.
4. In the hierarchy tree, find the node you want to update and hover over it to view available actions.
5. To add a parent node, select the **Add parent** icon. In the **Select parent** field, search for and select the profile you want to add as the parent node.
6. To add a child node, select the **Add child** icon. In the **Select child** field, search for and select the profile you want to add as the child node.

The selected profiles are added to the hierarchy in the position you specified. Repeat these steps to continue building the hierarchy structure.

> **Learn more:** [Add parent and child nodes in a hierarchy](https://docs.reltio.com/en/objectives/manage-profiles/profile-management-at-a-glance/profile-management-operation/add-parent-and-child-nodes-in-a-hierarchy) in the Reltio documentation.

## 8. Move or copy hierarchy nodes

Relocate a node from one place in the hierarchy to another, or reuse the same node in more than one place. When you select a node to move or copy, all of its descendant nodes are included.

Follow these steps to move or copy nodes:

1. In the Reltio Hub, select the profile you want to view.
2. In the Profile view, select the **Hierarchy** tab.
3. In the **Hierarchy type** list, select the hierarchy you want to update.
4. In the hierarchy tree, find the node you want to move or copy.
5. Hover over the node to view additional options and select the **Move** or **Copy** option.
6. Select **Move** to relocate the node, or **Copy** to duplicate it.
7. Select the new location for the node. When a valid target is available, the hierarchy shows a placement option such as **PASTE AS CHILD**.
8. Select **PASTE AS CHILD** to complete the operation.

If you move a branch, the selected node is removed from its current location and added to the new location. If you copy a branch, the node remains in its original location and a duplicate appears at the new location.

> **Learn more:** [Move or copy hierarchy nodes](https://docs.reltio.com/en/objectives/manage-profiles/profile-management-at-a-glance/profile-management-operation/move-or-copy-hierarchy-nodes) in the Reltio documentation.

## 9. Troubleshooting

Common issues and their solutions:

| Symptom | Cause | Fix |
|---|---|---|
| **Hierarchy** tab doesn't appear in the Profile view | The UI configuration is missing the Hierarchy screen object, or the entity type isn't in the `visible` array | Add a Hierarchy entry to the `profile` array in `config.json` with the correct entity type URI |
| No hierarchy types available in the dropdown | Hierarchy types aren't defined in the tenant business configuration, or the current entity type isn't in `allowedEntityTypes` | Add a `hierarchyTypes` section to your tenant business configuration and include the entity type URI in `allowedEntityTypes` |
| "Permission denied" when creating or editing a hierarchy | Your account is missing the `ROLE_API` or `MDM.Data.Hr` permission | Contact your System Administrator to assign the required permission |
| Hierarchy feature not working at all | Tenant is hosted on GCP or Azure | This feature is currently available only in AWS environments |
| Import fails or no template available | Missing hierarchy template access or incorrect file format | Use the **DOWNLOAD TEMPLATE** option in the import dialog to get the correct format, and ensure your file is `.csv` or `.json` |

> **Learn more:** [Hierarchy perspective](https://docs.reltio.com/en/applications/hub/profiles-at-a-glance/profile-perspectives-tabs/profile-perspectives-navigation/hierarchy-perspective) in the Reltio documentation.

## 10. Further reading

These resources provide additional detail on hierarchy features and related configuration:

- [Hierarchy perspective](https://docs.reltio.com/en/applications/hub/profiles-at-a-glance/profile-perspectives-tabs/profile-perspectives-navigation/hierarchy-perspective) — overview of the Hierarchy tab capabilities
- [Configure tenant business settings for hierarchy](https://docs.reltio.com/en/applications/hub/profiles-at-a-glance/profile-perspectives-tabs/profile-perspectives-navigation/hierarchy-perspective/configure-tenant-business-settings-for-hierarchy) — backend hierarchy type configuration
- [Configure UI settings for the Hierarchy tab](https://docs.reltio.com/en/applications/hub/profiles-at-a-glance/profile-perspectives-tabs/profile-perspectives-navigation/hierarchy-perspective/configure-ui-settings-for-the-hierarchy-tab) — UI configuration reference
- [Add a hierarchy in the Profile view](https://docs.reltio.com/en/objectives/manage-profiles/profile-management-at-a-glance/profile-management-operation/add-a-hierarchy-in-the-profile-view) — creating hierarchies
- [Import a hierarchy in the Profile view](https://docs.reltio.com/en/objectives/manage-profiles/profile-management-at-a-glance/profile-management-operation/import-a-hierarchy-in-the-profile-view) — importing hierarchies from files
- [Add parent and child nodes in a hierarchy](https://docs.reltio.com/en/objectives/manage-profiles/profile-management-at-a-glance/profile-management-operation/add-parent-and-child-nodes-in-a-hierarchy) — expanding hierarchy structures
- [Move or copy hierarchy nodes](https://docs.reltio.com/en/objectives/manage-profiles/profile-management-at-a-glance/profile-management-operation/move-or-copy-hierarchy-nodes) — reorganizing hierarchy branches
- [Configure profile screens](https://docs.reltio.com/en/objectives/configure-the-reltio-ui/ui-configuration-at-a-glance/configure-reltio-ui-with-the-configuration-file/configure-profile-screens) — general profile screen configuration

## 11. Glossary

**Entity type:** A classification in the Reltio data model that defines a category of real-world objects, such as HCP (Health Care Provider) or HCO (Health Care Organization). Entity types determine the attributes, relationships, and behaviors available for profiles of that type.

**Hierarchy instance:** A specific hierarchy structure created for an entity under a particular hierarchy type. Each instance represents a tree of parent-child connections between entity profiles.

**Hierarchy tab:** The tab in the Profile view that displays and manages all hierarchy instances associated with the selected entity. Configured as a profile screen with `class: "Hierarchy"` in `config.json`.

**Hierarchy type:** A named classification defined in the tenant business configuration that represents a category of hierarchies, such as "Organization Hierarchy" or "Location Hierarchy." Each type has a URI and optionally restricts which entity types can use it.

**Profile view:** The main screen in the Reltio Hub where you view and manage a single entity's data, including its attributes, relationships, and hierarchy connections.

**Tenant business configuration:** The backend configuration that defines the data model and business rules for a Reltio tenant, including entity types, relationship types, match rules, and hierarchy types.

---

> **Disclaimer:** AI-generated from the Reltio documentation snapshot 2026-05-06 02:14 UTC (3,240 topics). AI output can contain subtle inaccuracies, and the knowledge base syncs twice a week — so the content here may lag [docs.reltio.com](https://docs.reltio.com). Verify anything critical against the official docs and your own tenant. Full disclaimer: [DISCLAIMER.md](../DISCLAIMER.md).
