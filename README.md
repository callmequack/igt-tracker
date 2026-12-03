
# IGT Tracker

Tool that allows users to keep their IGT's organized and easing the finding of the next entry
Runs on your browser, no install required, saves the data until it's cleared

Vibecoded with ChatGPT

Thanks Jackcappe and Misut0 for helping with feedback and ideas

# IGT

The IGT is calculated with the code in ff7igt.html, specifically designed for PSX
Features present in that file are also present in the final tool

## Features

- **Export/Import:** Data and Layout can be Exported/Imported to ease sharing between users
- **Import .Txt:** Create new categories and import your own .txt files
- **Create Categories:** Create Categories to keep each IGT table independent of each other, available settings to Rename/Re-order/Delete categories
- **Layout Editing:** In the Bottom right corner you can edit the elements in the layout, Re-size / Move around.
- **Entry List:** The list where all IGT entries are present with various features tailored to be intuitive and easy to use:
    - *Variance:* Adds desired off-set, search the closest entry after calculation of IGT + Variance > Freezes the list, Highlights the closest entry and places the list in the middle
    - *Highlight:* Adds desired off-set, search the closest entry after calculation of IGT + Highlight > Highlights the entry but keeps the list functionality intact. Use in conjunction with Entry Speed
    - *Save Variance/Highlight:* Ties the specified setting into the category, tick and save
    - *Entry Speed:* The speed the List will fade-out older/obsolete entries, works as a "Delay", old entry will fade out after specified amount of Seconds
    - *Show Entries:* Change the total amount of entries displayed, works in conjunction with Layout Editing (Drag Entry list to make it bigger)
    - *Freeze List:* Stops Entry List Live tracking
    - *Hotkeys:* Opens a Pop-up window with various hotkey/keybinding settings
    - *Jump to:* Jumps the list a certain amount of entries, arrows next to it available to move Up/Down by 1
