# Webshop - Groups

## Liquid

### Groups

Groups are available in all templates through the identifier `groups`, as long as the site has the webshop module.

The following list represent the available methods for the groups:

```liquid
.root_items  # Array with the root groups
.tree        # Array with the root groups but will preload all their descendants
.group_url   # Group with matching url
.search      # Array with groups that match the search pattern
```
Note: `request.search_term` will return the search term used in `groups.search`


### Group

In group pages, the current group can be accessed through the identifier `group`. 

The following list represent the available methods for the group:

```liquid
.id                              # group id
.name                            # group name
.position                        # group position
.image_url                       # group image url
.url                             # group url w/ full path. Ex.`http://demo.wm3.se/catalog/groups/my-group`
.default_url                     # group url w/o full path. Ex.`my-group`
.active?                         # true if this group is active
.has_active_child?               # true if a descendant of this group is active
.has_active_ancestor?            # true if an ancestor of this group is active
.has_active_parent?              # same as `has_active_ancestor?`
.active_or_ancestor?             # true if is active or is an ancestor of the active group. Same as `group.active? || group.has_active_child?`
.children                        # returns array with the children of the group
.tree                            # same as `children` but will preload all descendants
.descendants                     # same as tree
.products                        # returns array with products that belongs to the group
.root                            # returns the root of this group's tree.
.sub_root                        # checks the group tree and returns the ancestor on the second level
.path                            # Scopes model on path records of the record
.groups_with_products_in_common  # See Groups with products in common
```

### Groups with products in common

Returns groups that have products that are included in the group.

```liquid
all                              # Returns Array<GroupDrop>. All groups
children_of_brand                # Returns Array<GroupDrop>. All groups that are children of group w/ url 'brand'
descendants_of_brand             # Returns Array<GroupDrop>. All groups that are descendants of group w/ url 'brand'
descendants_of_brand_at_depth_2  # Returns Array<GroupDrop>. All groups that are descendants of group w/ url 'brand' and are at depth 2. Read note below.
```
Note: Depth is related to how deep the group is in the tree. Root groups are at depth 0, a root child is at depth 1 and root grandchild is at depth 2 and so on.

