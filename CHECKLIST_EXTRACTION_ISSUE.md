# Checklist Extraction Issue Summary

## Problem
The Jira ticket extractor Chrome extension is not successfully extracting checklist/todo list items from Jira tickets. The `checklists` array in the extracted JSON is always empty (`[]`), even when checklists are visible on the page.

## Reproducing with synthetic data

Use a disposable Jira test project and create a fake ticket with two checklist items: one complete and one incomplete. For local fixture names, use the ignored `.local-debug/` directory. Do not commit HTML captures or ticket exports from a real tenant.

## Expected output

```json
{
  "checklists": [
    {
      "id": "demo-list-1",
      "title": "Example checklist",
      "items": [
        {"id": "demo-item-1", "text": "Example done", "completed": true},
        {"id": "demo-item-2", "text": "Example pending", "completed": false}
      ]
    }
  ]
}
```

Use the synthetic ticket to identify the checklist wrapper, item element and completion indicator. Save only minimal, fabricated markup for a public example.

## Current Implementation
The current `extractChecklists()` function:

1. **Searches for panels**: `.issue-panel`, `[class*="checklist"]`, `[data-testid*="checklist"]`
2. **Finds todo lists**: `.todo-list`, `ul.item-details`, `ul[class*="todo-list"]`
3. **Extracts items**: `.todo-item`, `li[class*="todo-item"]`, `li[data-id]`
4. **Gets text**: Multiple selectors including `.item-content`, `.todo-item-token-text`
5. **Gets progress**: `[data-testid="completion-badge"]`
6. **Gets checkbox state**: `input[type="checkbox"]`
7. **Gets metadata**: From `title` attribute on `.view` element

## What We've Tried

1. **Multiple selector strategies**: Tried various combinations of class selectors
2. **Fallback searches**: Added fallback to search for todo items directly if panels aren't found
3. **Virtual panels**: Created virtual panel objects when todo lists are found without panels
4. **Broader searches**: Expanded search to include `.panel-position-left`, `.panel-position-right`
5. **Direct item search**: Added fallback to find `li[class*="todo-item"]` anywhere on page

## Test Case

- **Ticket**: DEMO-123 on a disposable test tenant.
- **Current failure**: the extractor can return an empty checklist array.
- **Expected**: the export includes both synthetic items and their completion states.

## Possible Issues

1. **Timing**: Checklists might be loaded dynamically after the content script runs
2. **Selector mismatch**: The actual DOM structure might differ from what we're searching for
3. **Shadow DOM**: Checklists might be in shadow DOM (unlikely but possible)
4. **React/Virtual DOM**: Jira uses React, so the structure might be different than the HTML source
5. **Hidden/Filtered**: Items might be hidden or filtered (e.g., "Hide completed items" is enabled)

## Debugging Suggestions

1. **Console logging**: Add `console.log` statements to see what selectors are finding
2. **DOM inspection**: Use browser DevTools to inspect the actual DOM structure when the page is loaded
3. **Timing delays**: Add delays or wait for specific elements before extraction
4. **Event listeners**: Wait for checklist-specific events or mutations
5. **Test selectors**: Test each selector individually in the browser console

## Files Involved

- **Main extraction logic**: `extractor.js`
  - Function: `extractChecklists()` (lines ~146-242)
  - Called from: `extractTicket()` (line ~1025)
  - Included in: `ticketData` object (line ~1135)


## Next Steps

1. **Inspect live DOM**: Open the Jira ticket in browser, inspect the checklist elements, and note the exact selectors
2. **Add timing**: Wait for checklist to load before extraction
3. **Test selectors**: Create a test script to verify each selector works
4. **Check for React**: If using React DevTools, inspect the component structure
5. **MutationObserver**: Use MutationObserver to detect when checklists are added to DOM

## Code Location
The checklist extraction function is in:
`extractor.js`
Starting at line 146: `function extractChecklists()`

