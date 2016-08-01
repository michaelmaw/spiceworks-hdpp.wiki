# Help Desk PowerPack - Change Log

## Version History

### v3.5 (TBD)
- Fixed: "Ticket Rows" feature does not properly convert string values to integers, creating in unexpected results (such as only showing 1 row if "18" rows is selected)

### v3.4 (Apr 5, 2016)
- Added: Help Desk "Leaderboard" displaying the top-ten most productive help desk techs at the top-left of the ticket list
- Added: Help Desk stats/ranking toolbar on top of the ticket list showing the current user's ticket totals (last 7 days/last 30 days) & ranking compared to other help desk techs
- Added: "Ticket View Menu" config option - choose which options are displayed on the menu, and in what order
- Added: "Active Tickets" and "Waiting Tickets" totals now display on the ticket view dropdown
- Added: "Creator" is now a Quick Entry field option (read-only)
- Fixed: Ticket Counts do not display if ticket list is empty
- Fixed: Contact info does not refresh on contact cards after selecting a different person
- Fixed: Plugin config UI is lost when "Manage Apps" plugin list is refreshed
- Fixed: Plugin config UI has some CSS display issues when viewed with Mozilla Firefox

### v3.3 (Mar 1, 2016)
- Added: "Tidy multi-line comments also" option to the Tidy Comments plugin config section
- Added: Instructions to the "Required Values" section
- Fixed: If no Tidy Comments keywords are specified, all comments disappear from tickets by default

### v3.2 (Feb 29, 2016)
- Added: New plugin configuration UI for easier management
- Added: New customized message dialogs for displaying warnings/errors
- Added: Full compatibility with the "Subcategories XML for 7.3+" plugin (tested with v1.16)
- Added: The Quick Entry toolbar is now 100% customizable - add/remove/change order of ALL fields (incl. the default ones)
- Added: "Labor Total" can now be added to the Quick Entry toolbar, allowing you to quickly see total labour cost
- Added: Tidy Comments rules now work on both regular & labor comments, and can handle multi-line comments too
- Added: JavaScript code minified to improve performance
- Fixed: Required fields on New Tickets are not working properly
- Fixed: Tidy Comments/Images feature stopped working after upgrading to SW 7.5
- Fixed: You can once again force help desk users to enter a "Public Response" before closing a ticket
- Fixed: Ticket status should not change to "Closed" if user clicks "Delete" but then clicks "Cancel"

### v3.1 (May 24, 2015)
- Added: New plugin logo to the App Settings section
- Fixed: Left margin alignment on Quick Entry fields corrected
- Fixed: Text/Text Field, Currency, and Number fields now process correctly during required fields validation (this broke for users upgrading to Spiceworks 7.4)

## Known Issues/Limitations

- “Creator” and “Related Items” fields cannot be added to the Quick Entry toolbar
- Ticket counts are not available for Vendor/Service Tickets, Active Alerts, Shared Tickets, Urgent Tickets, and any other custom ticket views
- Tickets can be closed via email without required field validation (currently, it is impossible to restrict this with the current plugin API provided by Spiceworks)