# Application Category Management

Intuneomator now includes built-in support for managing Microsoft Intune application categories directly from within the application. This feature allows you to create, edit, and delete custom application categories that can be used to organize your apps in the Intune console.
![Category Main Window](images/category-list.png)
## Overview

Application categories help organize and filter applications in Microsoft Intune, making it easier for both administrators and end users to find and manage apps. With Intuneomator's category management feature, you can:

- View all existing application categories (both system and custom)
- Create new custom categories
- Edit existing custom categories  
- Delete custom categories you no longer need
- Automatic synchronization with your main app data

## Accessing Category Management

To open the Application Category Manager:

1. Use the menu: Window → App Categories Manager
![Category Menu Item](images/category-menu-item.png)
## Using the Category Manager

### Viewing Categories

The Category Manager window displays all application categories in a table with the following information:

- **Display Name**: The name of the category as it appears in Intune
- **Type**: Shows whether the category is "System" (built-in) or "Custom" (user-created)
- **ID**: The unique identifier for the category

![Category Types](images/category-types.png)

### System vs Custom Categories

**System Categories** are built-in categories provided by Microsoft and cannot be modified or deleted. These include:
- Business
- Productivity  
- Development & Design
- Photos & Media
- And others...

**Custom Categories** are categories you create and can be freely edited or deleted.

### Creating a New Category

1. Click the **Add** (+) button
2. Enter a descriptive name for your new category in the dialog
3. Click **Add** to create the category
![App Category Add](images/category-add.png)
The new category will be created in Intune and automatically appear in your category list.

### Editing a Category

1. Select a custom category from the list
2. Click the **Edit** button or double-click the category
3. Modify the display name in the dialog  
4. Click **Update** to save your changes

**Note**: Only custom categories can be edited. System categories are read-only.

### Deleting a Category

1. Select a custom category from the list
2. Click the **Delete** (-) button
3. Confirm the deletion in the warning dialog

**⚠️ Warning**: Deleting a category is permanent and cannot be undone. Make sure you no longer need the category before deleting it.

## Automatic Data Synchronization

The Category Manager automatically keeps your main Intuneomator application data synchronized:

- When you create, edit, or delete categories, the changes are immediately reflected in your main app data
- Category information is refreshed when the Category Manager window closes
- No manual refresh is needed - everything stays in sync automatically

## Best Practices

### Naming Categories
- Use clear, descriptive names that make sense to your organization
- Keep names concise but meaningful
- Consider using consistent naming conventions across your categories

### Organization Strategy
- Plan your category structure before creating multiple categories
- Group related applications logically
- Avoid creating too many categories that might confuse users

### Category Cleanup
- Periodically review your custom categories
- Remove categories that are no longer needed
- Consolidate similar categories when appropriate

## Requirements

To use the Application Category Manager:

- Active Microsoft Graph connection with proper authentication
- Appropriate permissions in your Intune tenant for category management
- Internet connectivity for communicating with Microsoft Graph API

## Troubleshooting

### Categories Not Loading
If categories don't appear in the manager:
1. Check your Microsoft Graph authentication in Settings
2. Verify internet connectivity
3. Ensure you have proper permissions in your Intune tenant

### Cannot Edit/Delete Categories
If you cannot modify a category:
- Verify it's a "Custom" category (System categories cannot be modified)
- Check that you have write permissions in your Intune tenant
- Try refreshing the category list

### Changes Not Appearing
If changes don't appear immediately:
- The window will automatically refresh when closed
- Changes may take a moment to sync with Microsoft Graph
- Check the application logs for any error messages

## Related Features

The categories you manage here can be used when:
- Uploading applications through Intuneomator's automation features
- Organizing apps in the main application table
- Filtering applications in the Intune console

For more information about using categories with application automation, see the [Application Management](link-to-app-management-page) documentation.

---

*App Category management support is available starting in Intuneomator version 1.0.1.x*