=== Cron Zombies ===
Contributors: revnoah
Donate link: https://donate.noahjstewart.com/ 
Tags: cron, admin
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 7.2
Stable tag: 1.0.2
License: GPLv2 or later  
License URI: https://www.gnu.org/licenses/gpl-2.0.html  

Manage and delete WordPress cron jobs directly from the admin dashboard. Easily kill lingering or "zombie" cron jobs and execute cron tasks manually.

== Description ==

Manage and delete WordPress cron jobs directly from the admin dashboard. Easily kill lingering or "zombie" cron jobs and execute cron tasks manually.

= Features =
* **View all registered cron jobs** in a sortable table.
* **Bulk delete cron jobs** directly from the admin interface.  
* **Run cron jobs manually** with a simple button click.  
* Review scheduled hooks to help identify unwanted jobs. Orphan detection is manual.

== Installation ==

1. Download the plugin files or clone the repository.
2. Upload the plugin folder to your WordPress `/wp-content/plugins/` directory.
3. Go to the **Plugins** menu in WordPress and activate **Cron Zombies**.

== Usage ==

1. Navigate to **Tools → Cron Zombies** in the WordPress admin menu.

2. Select jobs and choose **Delete Selected**, or use a row's **Delete** or **Run Now** button.
3. Run Now invokes the selected event's registered callbacks with its saved arguments. It leaves the scheduled event in place.

== Frequently Asked Questions ==

= Can I undo deletion? =
No. Check the hook before deleting. Other plugins may schedule the event again.

= Does this detect orphaned jobs automatically? =
No. Review the hooks manually. A missing callback can also mean that a plugin only registers it during cron requests. Run Now reports when no callback is available in the current admin request.

= Who can manage jobs? =
Administrators receive the manage_cron_zombies capability. Other roles need that capability explicitly assigned.

== Screenshots ==

1. Tools / Cron Zombies

== Changelog ==

= 1.0.2 =
* Synchronize release metadata and translation template.
* Fix action dispatch, event argument handling, bulk deletion, sorting, and one-time labels.
* Check action permissions, escape table output, and remove nested forms.
* Load scoped admin styles and correct plugin documentation.

= 1.0.1 =
Minor updates with escape variables, languages support.

= 1.0.0 =
* Initial release.

== Upgrade Notice ==

= 1.0.2 =
Fixes running and deleting individual cron events, action permissions, and the admin table.

= 1.0.0 =
First release.

== License ==

This plugin is licensed under the GNU General Public License v2.0 or later.  
See https://www.gnu.org/licenses/gpl-2.0.html for full license text.
