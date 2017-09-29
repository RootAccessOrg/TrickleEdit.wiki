# Creating edits

1. User writes edit using normal editor
2. Content script adds <kbd>Queue Edits</kbd> button
3. User clicks <kbd>Queue Edits</kbd> button
4. Content script retrieves data and send to background script:
    * FormData
        * Post title
        * Post body
        * Tags
        * Edit comment
    * Current user ID
    * Current user name?
    * Post ID
    * Current post revision
5. Background script saves in storage (see issue #1)
6. If previously no pending edits, register timer event

# Applying edits

1. Timer triggers activating background page
2. Background page checks conditions and submits edit
    1. Request edit page (not inline)
    2. Check current user ID matches (can use StackExchange JS property)
    3. Scrape fkey from page (again, SE JS prop)
    4. Update stored FormData with new fkey
    5. Submit as normal edit request
3. Check response, if error then notify user
4. If applying a batch of >1, repeat
5. Add timer for next event?

## Conditions for applying edit

Always:
* The most recent revision should be the same as when the edit was first created
    * Edge case, within the 5 min "ninja edit" timeout the text could have changed even if the revision number didn't

Optional:
* Some user-configurable time since last batch
* Some user-configurable minimum "other" posts since last batch
* Maybe some mix of the above, e.g. "after X other posts OR at least Y mins", "after X other posts AND at least Y mins"
    * Too complex?

## Error types

* User not logged in
    * Show notification, prompt user to log in
* A different user is logged in
    * Show notification
* Other error response
    * Show notification