#GlotPress as a WP Plugin Agenda

Agenda for the GlotPress as a WordPress Plugin chat on October 22th @ 13:00 UTC in the #glotpress Channel on Slack.

##1. New Issues/PRs:

For issues the goal is to set a release tag and owner for issues, technical discussion of the issue can be done in the GitHub ticket.

For PR's the goal is to make a decision if it is:
* ready to merge
* not ready but should be targeted at the next release milestone
* not ready and will be targeted at a future release milestone
* will not be merged (declined)

New PR's that have previous related tickets with the 1.0 tag will be listed in the "Outstanding Issues/PR's" agenda item.

###Issues/PR's:

* [IS50](https://github.com/deliciousbrains/GlotPress/issues/50) Add doc blocks for actions and filters []
* [IS52](https://github.com/deliciousbrains/GlotPress/issues/52)/[PR83](https://github.com/deliciousbrains/GlotPress/pull/83) $wpdb->insert() is not a direct replacement for $gpdb->insert() [toolstack(Greg Ross)]
* [IS55](https://github.com/deliciousbrains/GlotPress/issues/55)/[PR56](https://github.com/deliciousbrains/GlotPress/pull/56) After importing originals GP redirects to the import page again [toolstack(Greg Ross)]
* [IS61](https://github.com/deliciousbrains/GlotPress/issues/61)/[PR79](https://github.com/deliciousbrains/GlotPress/pull/79) Don't store options in the meta table [toolstack(Greg Ross)]
* [IS67](https://github.com/deliciousbrains/GlotPress/issues/67) Review '$_GET = gp_urldecode_deep( $_GET);' []
* [IS70](https://github.com/deliciousbrains/GlotPress/issues/70) Replace gp_redirect() with wp_redirect() []
* [IS71](https://github.com/deliciousbrains/GlotPress/issues/71)/[PR88](https://github.com/deliciousbrains/GlotPress/pull/88) backpress_set_cookie() and backpress_gmt_strtotime() [toolstack(Greg Ross)]
* [IS74](https://github.com/deliciousbrains/GlotPress/issues/74)/[PR76](https://github.com/deliciousbrains/GlotPress/pull/76) WordPress thinks every GlotPress page is_home, does not honor permalink setting []
* [IS75](https://github.com/deliciousbrains/GlotPress/issues/75)/[PR82](https://github.com/deliciousbrains/GlotPress/pull/82) Trying to log out shows Are you sure? message []
* [IS78](https://github.com/deliciousbrains/GlotPress/issues/78)/[PR91](https://github.com/deliciousbrains/GlotPress/pull/91) Incorrect use of wpdb::prepare on delete actions []
* [IS85](https://github.com/deliciousbrains/GlotPress/issues/85) gp-settings.php shouldn't include function declarations []
* [IS86](https://github.com/deliciousbrains/GlotPress/issues/86) PHP 7 compatibility []
* [IS92](https://github.com/deliciousbrains/GlotPress/issues/92)/[PR93](https://github.com/deliciousbrains/GlotPress/pull/93) No UI to delete a project [toolstack(Greg Ross)]
* [IS94](https://github.com/deliciousbrains/GlotPress/issues/94) Remove unused function gp_add_slash

##2. Outstanding Issues/PR's with 1.0 tag

The goal is to assign an owner if none exists, determine if it should still be targeted at the 1.0 release or postpone to a future release and what the next steps are for it (needs PR, needs review, needs testing, ready to merge, decline).

* [IS1](https://github.com/deliciousbrains/GlotPress/issues/1) Attempting to "import originals" times out [SergeyBiryukov]
* [IS5](https://github.com/deliciousbrains/GlotPress/issues/5)/[PR20](https://github.com/deliciousbrains/GlotPress/pull/20) Remove GP_User [A5hleyRich]
* [IS9](https://github.com/deliciousbrains/GlotPress/issues/9) Backwards Compatibility []
* [IS15](https://github.com/deliciousbrains/GlotPress/issues/15)/[PR16](https://github.com/deliciousbrains/GlotPress/pull/16) Make plugin translation ready [polevaultweb]
* [IS19](https://github.com/deliciousbrains/GlotPress/issues/19)/[PR20](https://github.com/deliciousbrains/GlotPress/pull/20) Convert GP permissions to WP roles []
* [IS21](https://github.com/deliciousbrains/GlotPress/issues/21)/[PR22](https://github.com/deliciousbrains/GlotPress/pull/22)/[PR84](https://github.com/deliciousbrains/GlotPress/pull/84) Flush rewrite rules on plugin (de)activation []
* [IS23](https://github.com/deliciousbrains/GlotPress/issues/23)/[PR24](https://github.com/deliciousbrains/GlotPress/pull/24) Convert scripts to WP-CLI commands []
* [IS31](https://github.com/deliciousbrains/GlotPress/issues/31)/[PR32](https://github.com/deliciousbrains/GlotPress/pull/32) Unit tests [gilbitron]

##3. Release Target
Soft target of end of 2015.

##4. New Items/Technical Dicsussions/Open Discussion
To be discussed during meeting.

