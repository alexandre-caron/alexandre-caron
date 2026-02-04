# n8n Workflows

This folder contains n8n workflow templates and automations.

## How to Use

### Import a Workflow

1. Open your n8n instance
2. Go to **Workflows** > **Add Workflow**
3. Click the **...** menu > **Import from File**
4. Select the `.json` file you want to import

### Export a Workflow

1. Open the workflow in n8n
2. Click the **...** menu > **Download**
3. Save the JSON file to this folder

## Workflows

| File | Description |
|------|-------------|
| `sample-workflow.json` | A template demonstrating common n8n patterns: HTTP requests, data transformation, and conditional logic |

## Sample Workflow Overview

The `sample-workflow.json` demonstrates:

- **Manual Trigger** - Start the workflow manually
- **HTTP Request** - Fetch data from an API
- **Set Node** - Transform and reshape data
- **IF Node** - Conditional branching logic

```
[Manual Trigger] -> [HTTP Request] -> [Transform Data] -> [IF Condition]
                                                              |
                                                    [True]    |    [False]
```
