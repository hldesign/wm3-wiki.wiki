# Webshop - Groups

## Liquid

### Groups

Groups are available in all templates through the identifier `groups`, as long as the site has the webshop module.

The following list represent the available methods for the groups:

```liquid
.all                                        # Array with all the groups in the webshop
.root_items                                 # Array with the root groups
.tree                                       # Array with the root groups but will preload all their descendants
.group_url                                  # Group with matching url
.search                                     # Array with groups that match the search pattern
.group_url                                  # returns a single GroupDrop
['group_url']                               # returns a single GroupDrop
['group_url'].has_product[product.wm3_id]   # Returns boolean
```
Note: `request.search_term` will return the search term used in `groups.search`

### Group

In group pages, the current group can be accessed through the identifier `group`. 

The following list represents the available methods for the group:

```liquid
.id                              # group id
.name                            # group name
.position                        # group position
.image_url                       # group image url
.tags                            # returns an array of tag drops
.url                             # group url w/ full path. Ex.`http://demo.wm3.se/catalog/groups/my-group`
.default_url                     # group url w/o full path. Ex.`my-group`
.active?                         # true if this group is active
.has_active_child?               # true if a descendant of this group is active
.has_active_ancestor?            # true if an ancestor of this group is active
.has_active_parent?              # same as `has_active_ancestor?`
.active_or_ancestor?             # true if is active or is an ancestor of the active group. Same as `group.active? || group.has_active_child?`
.parent                          # returns the group parent
.children                        # returns array with the children of the group
.children_with_products          # returns array with the children of the group with products (do not use in combination with .children or .tree as this will preload twice.)
.tree                            # same as `children` but will preload all descendants
.descendants                     # same as tree
.products                        # returns array with products that belongs to the group
.subtree_products                # returns an array with products that belong to the current group and all the groups decendants.
.root                            # returns the root of this group's tree.
.sub_root                        # checks the group tree and returns the ancestor on the second level
.path                            # Breadcrumbs for group. Scopes model on path records of the record
.excerpt                         # Returns raw text version of the groups publisehd editables
.published_editables
.saved_editables
.groups_with_products_in_common  # See Groups with products in common
.visible                         # Returns boolean
.visible?                        # Returns boolean
```

### Templates

Group template names need to start with "groups." and have the extension ".ws", a valid group template name would be groups.awesome_group.ws.

In a group page we have access to group editables:

```liquid
{{ 'main' | group_editable }}
```

A group can have multiple editables but the name cannot be the same. It's used as a unique identifier.

You can add a class to an editable, use following:

```liquid
{{ 'main' | group_editable: class: 'my-class' }}
```

If you want to create an editable and specify the type, use:
```liquid
{{ 'main' | group_editable: type: 'p' }}
```
You can check if an editable has content or not using:

```liquid
{{ 'main' | has_group_editable }}

{{ 'main' | group_editable_if_has }}
```

The above will return `true` or `false`.


### Groups with products in common

Returns groups that have products that are included in the group.

```liquid
all                              # Returns Array<GroupDrop>. All groups
children_of_brand                # Returns Array<GroupDrop>. All groups that are children of group w/ url 'brand'
descendants_of_brand             # Returns Array<GroupDrop>. All groups that are descendants of group w/ url 'brand'
descendants_of_brand_at_depth_2  # Returns Array<GroupDrop>. All groups that are descendants of group w/ url 'brand' and are at depth 2. Read note below.
include_subtree                  # Includes the groups decendants in the results
```
Note: Depth is related to how deep the group is in the tree. Root groups are at depth 0, a root child is at depth 1 and root grandchild is at depth 2 and so on.

