The Roles plugin provides more granular control over your Elgg site than Elgg’s default user
distinction. Elgg basically recognizes two types of users: members (ordinary users) and
administrators (users who can do everything on the site). There is a 3rd type of pseudo-user, the
“not-logged-in users”, who I’ll refer to as visitors from now on.

More often than not, you’d need additional user types and associated privileges what each “user
type” can do to your site. You might want to limit group creation privileges to certain users, or
maybe you need special admin users (moderators) who can handle reported content, but can’t
access other admin features (like installing new plugins).

These are just two of the many use cases I can think of, but this – and much more - is absolutely
possible with the Roles plugin. Before starting to use the plugin, please understand that 
**the Roles plugin**, in its current state, **is rather a framework than a full stand-alone plugin**.
You’ll need to make additional tweaks to make the above-described functionality of special roles
work.