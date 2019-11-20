# Community

template name                | purpose                   | used properties    | url
-----------------------------|---------------------------|--------------------|---------------------------------------------------
community                    | Community landing page    | groups             | (/:locale)/community
community-group              | Show a specific group     | group, posts       | (/:locale)/community/groups/:url
community-group-edit         | Edit a specific group     | group, posts       | (/:locale)/community/groups/:url/edit
community-groups             | Show all groups           | groups             | (/:locale)/community/groups
community-post               | Show a specific post      | post, group, posts | (/:locale)/community/posts/:id
community-post-edit          | Edit a specific post      | post, group, posts | (/:locale)/community/posts/:id/edit
community-post-new           | Create a new post         | post, group, posts | (/:locale)/community/groups/:group_url/posts/new
community-posts              | List all posts in a group | group, posts       | (/:locale)/community/groups/:group_url/posts
community-posts-all          | List *all* posts          | posts              | (/:locale)/community/posts(/:subset)
community-profile            | Show a specific profile   | profile            | (/:locale)/community/profile/:uuid
community-profile-current    | Show the current profile  | profile            | (/:locale)/community/profile
customer.login               | Allow customer login      | *                  | /w/customer/login


There is no need to implement all templates, only make those you need. For instance you might not need a separate landing page and a "list all groups"-page and forms to create new posts will probably be on groups and posts, so there is no need for a separate "create new post" page.

"customer.login.coy" is the login page for wm3; if the webshop is enabled, the webshop "customer.login.ws" is used instead.

## Drops

Using the community drops should *never* allow you to see anything you don't have the rights to see.

If you have problems where something doesn't appear to be working make sure you are logged in and may see the content.

If you ever see something you *shouldn't* have access to, that is a bug, please report it.

When you are logged into WM3 by default you are granted _all_ rights. This behaviour can be changed in the Community settings.

### `community`

property                   | description
---------------------------|-------------------------------------------------
groups                     | Always a list of the top-level groups
group                      | The relevant group for the page
posts                      | A list of posts
post                       | The relevant post for the page
current_profile            | The logged in profile, nil for anonymous access
profile                    | The currently viewed profile
by_url[:url]               | Any group selected by url
by_url.:url                | Any group selected by url, provided syntax works
latest_posts               | The twenty latest posts made
latest_posts_by_membership | The twenty latest posts made in any group where the current user is a member
profile_by_uuid            | Any profile selected by uuid

### `group`

property               | description
-----------------------|------------------------------------------------
id                     |
description            |
image_url              |
locale                 |
name                   |
position               |
url                    |
seo_title              |
seo_description        |
seo_keywords           |
title                  | Alias for name
link                   | Canonical uri for group
tags                   | List of tags for group
posts                  | List of top level posts in group
posts_count            | Number of top level posts in group
posts_total            | Total number of posts in group
children               | List of sub-groups for group
children_count         | Number of sub-groups for group
members_count          | Number of members in group
members                | Profiles of members in group
members_:key           | Profiles of members with :key role in group
parent                 | The parent of the group
ancestors              | The ancestors of the group, starting with the root and ending with the parent
properties.:key        | The dynamic field called :key
has_right.:right       | If the current account has the asked for right
active?                | Is this group is the main model for the page?
has_active_child?      | Is any child of this group or post in the group is active? *
has_active_parent?     | Is the parent of this group active? (Same as parent&.active?)
has_active_ancestor?   | Is any ancestor of this group active?
has_active_descendant? | Is any descendant group or post of this group active?
active_or_ancestor?    | Is this or any descendant of this group active? (Same as active? or has_active_descendant?)

Also all attached file properties.

\* has_active_child? works slightly different for posts and groups. Groups consider _any_ post in the group to be a child while posts only consider direct replies.

### attached file properties

Groups, posts and profiles have attached files; they all work the same way and are described here.


property          | description
------------------|------------------------------------------------
files.:key        | Any file accessed by key, provided :key is acceptable syntax
files[:key]       | Any file accessed by key
files_count       | Number of files
images.:key       | Any image accessed by key, provided :key is acceptable syntax
images[:key]      | Any image accessed by key
images_count      | Number of images
videos.:key       | Any video accessed by key, provided :key is acceptable syntax
videos[:key]      | Any video accessed by key
videos_count      | Number of videos

Obviously files include all images and videos.

### Looping files
Assign files drop and use **order_by** to skip key and get mediadrop. You must use assign to be able to use order_by filter.

```
{% assign files = community.group.files | order_by %}
{% for file in files %}
  <a href="{{ file.url }}">
    {{ file.pretty_name }}
  </a>
{% endfor %}
```

### `post`

property               | description
-----------------------|------------------------------------------------
id                     |
content                |
locale                 |
updated_at             |
created_at             |
link                   | Canonical uri for post
author                 | Profile of the author
deleted_at             | Yes, deleted posts are listed, explanation below
children               | Posts made in response to this post
children_count         | Number of posts made in response to this post
posts                  | Alias for children, to provide symmetry with groups
posts_count            | Alias for children_count, to provide symmetry with groups
has_right.:right       | If the current account has the asked for right
active?                | Is this post is the main model for the page?
has_active_child?      | Is any reply to this post active? *
has_active_parent?     | Is the the post this is a reply to or the group it belongs to active?
has_active_ancestor?   | Is any ancestor group or post of this post active?
has_active_descendant? | Is any descendant post of this post active?
active_or_ancestor?    | Is this or any descendant of this post active? (Same as active? or has_active_descendant?)


Also all attached file properties.

Deleted posts will still be listed because there can be replies to the post that aren't deleted. The post is kept with content cleared to allow a correct hierarchy to be shown.

\* has_active_child? works slightly different for posts and groups. Groups consider _any_ post in the group to be a child while posts only consider direct replies.

### `profile`

The profile holds *public* information about a user.

property                | description
------------------------|------------------------------------------------
uuid                    | The primary id for the profile.
company                 |
department              |
description             |
email                   |
first_name              |
last_name               |
handle                  | alias, screen-name, nickname…
phone                   |
title                   |
facebook                |
instagram               |
linkedin                |
twitter                 |
wechat                  |
whatsapp                |
xing                    |
youtube                 |
company_from_customer   | boolean, if the profile reads title from the user account
email_from_account      | boolean, if the profile reads email from the user account
first_name_from_account | boolean, if the profile reads first_name from the user account
last_name_from_account  | boolean, if the profile reads last_name from the user account
phone_from_account      | boolean, if the profile reads phone from the user account
title_from_account      | boolean, if the profile reads title from the user account
link                    | Canonical uri for profile
role                    | The role of the user for the group.
role_key                | The role key of the user for the group.
has_right.:right        | If the current account has the asked for right
role_level              | Role level for account

Also all attached file properties.

The `*_from_account` fields are mostly useful to allow the user to change them. The profile will automatically read the correct value.

Since roles cannot exist without talking about a specific group, `role` and `role_key` are only available if the profile was accessed from a group. That is only by accessing the members properties of groups.

### Rights

Rights are always connected to a group. Profiles and posts also have a `has_right` property, but they delegate to the relevant group.

right                   | may…
------------------------|------------------------------------------------
group_create_child      | …create sub groups
group_read              | …read data from the group
group_update            | …update the group
group_delete            | …delete the group
membership_create_own   | …join the group (only relevant for guest roles)
membership_read         | …read profiles of members in the group
membership_delete_own   | …leave the group (only relevant for member roles)
membership_delete_other | …kick others from the group
post_create_root        | …make posts
post_create_child       | …make responses to posts
post_read               | …read posts
post_update_own         | …change their own post
post_update_other       | …change others post
post_delete_own         | …delete own post
post_delete_other       | …delete others post


There are four more rights that can be asked for: "create", "read", "update" and "delete" . They are shortcuts so there is no need to be specific about _which_ right is asked for. Asking a group for "read" right is the same as asking for "group_read" while asking a post for it asks for "post_read".

This is particularly useful for "update" and "delete" as they have different rights based on the author.

# Javascript

## Community Class
The Community Class is a javascript representation of the Liquid Community drop and has many similarities to the its Liquid counterpart. The Community class enables dynamic access and editing of a Community.

### Methods
Parameter names on the tabels below represents the corresponding property in the Liquid community drop.

#### get
Community.get contains methods used to fetch community-related data. Returns a jQuery ajax request.

property                | description
------------------------|------------------------------------------------
all                     | Returns an object containing links for fetching groups, latest_posts, latest_posts_by_membership, notificaions and profile data.
profile                 | Returns a object containing the users profile information.
user (profile.uuid)     | Returns a object containing a specified users profile information.
groups                  | Returns a object containing all accessible groups.
group (group.url)       | Returns a object containing a specified group.
memberships             | Returns a object containing users memberships.
members                 | Returns a object containing all the groups members.
notifications           | Returns a object containing all notifications.
posts (group.url)       | Returns a object containing all posts from a group.
postsByMembership       | Returns a object containing posts by members of a group.


Example 1: `<script>Community.get.group('{{ community.group.url }}')</script>`

Example 2: `Community.get.group('my_group_path')`

Example 3:

```
Community.get.groups().then((groups) ->
  Community.get.group(groups[0].group.url).then((response)->
    console.log('group:', response.group)
  )
)
```


#### add
Community.add contains methods used to add content to a community. 

property                | description
------------------------|------------------------------------------------
posts (group.url [, data:Object, callback:Function]) | Adds a post to a specified group.

If no files are attached to the post and no callback function is set, this method will return a jQuery ajax request.

**Important!** When adding a post, the data parameter only becomes optional if at least one file has been added to the post using [Community.addFile](#addfile) or [Community.addFileList](#addfilelist).

Example 1:
```
post = {
  content: 'Hi there!'
  locale: 'en'
}

Community.add.post('mygroup', post)
```

Example 2:
```
files = $('input.my-file-input')[0].files
callback = (resp) -> console.log('File was posted to group!', resp)

Community.addFileList(files)
Community.add.post('mygroup', null, callback)
```

#### addFile

Scans for the first occurrence of a element with the selector '[name="post[files]"]' and attaches its files to the next submitted post.
#### addFileList
_parameters_: (FileList || Array[files])

Recieves a list of files and attaches them to the next submitted post.

