# Lead Tracker

A Chrome extension for saving and managing leads (URLs) from your browsing sessions. Perfect for sales professionals, researchers, or anyone who needs to collect and organize web links.

## Features

- **Save Manually**: Enter any URL or text and save it to your leads list
- **Save Current Tab**: One-click saving of the active Chrome tab's URL
- **Persistent Storage**: Leads are automatically saved to local storage and persist between browser sessions
- **Delete All**: Double-click to clear all saved leads
- **Clickable Links**: Saved leads become clickable links that open in a new tab

## Installation

1. Download or clone this repository
2. Open Chrome and navigate to `chrome://extensions/`
3. Enable "Developer mode" (toggle in top right corner)
4. Click "Load unpacked"
5. Select the folder containing the extension files
6. The Lead Tracker icon should appear in your Chrome toolbar

## Usage

### Save a lead manually
- Type a URL or text into the input field
- Click the **SAVE INPUT** button

### Save current tab
- Navigate to the webpage you want to save
- Click the **SAVE TAB** button
- The current page URL will be automatically added

### Delete all leads
- **Double-click** the **DELETE ALL** button to clear your entire leads list

## Project Structure

```
Lead-Tracker/
├── manifest.json    # Extension configuration
├── index.html       # Popup interface
├── index.css        # Styling
├── index.js         # Core functionality
└── icon.png         # Extension icon
```

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
- Chrome Extension APIs
- Local Storage API

## Permissions

This extension requires the following permission:
- **tabs** - Required to access the current tab's URL when using the "SAVE TAB" feature

## File Details

### manifest.json
Configuration file declaring extension version 3, permissions, and popup settings.

### index.html
The popup interface containing:
- Text input field
- Save Input button
- Save Tab button
- Delete All button
- Unordered list for displaying leads

### index.css
Styling includes:
- Green theme (#5f9341)
- Responsive design with minimum 400px width
- Hover effects and button styling
- Custom link styling

### index.js
Core logic includes:
- Rendering leads as clickable links
- Saving to localStorage
- Retrieving saved leads on startup
- Chrome tabs API integration
- Event listeners for all buttons

## How It Works

1. When the popup opens, it loads any previously saved leads from localStorage
2. Leads are displayed as a list of hyperlinks
3. Each saved entry opens in a new tab when clicked
4. The "SAVE TAB" button uses Chrome's tabs API to get the active tab URL
5. All data persists in localStorage until manually deleted

## Development Notes

- The DELETE button requires a double-click to prevent accidental deletions
- Empty inputs can be saved (no validation enforced)
- The extension uses an unordered list (`<ul>`) with dynamically generated list items

## Future Enhancements

- Edit individual leads
- Delete single leads
- Categorize/folder leads
- Export/import leads as JSON or CSV
- Search/filter functionality

## License

This project is open source and available for personal or commercial use.

## Version

1.0
