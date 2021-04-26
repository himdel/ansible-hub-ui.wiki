* `/ui/repo/:selectedRepo/` - Collections
  * menu item
  * links go to `/ui/repo/:selectedRepo/:namespace/:collection`

* `/ui/repo/:selectedRepo/:namespace/:collection` - Collection detail, tab Details
  * linked from `/ui/repo/:selectedRepo/`, `/ui/repo/:selectedRepo/:namespace`
  * has tabs, as routes

* `/ui/repo/:selectedRepo/:namespace/:collection/docs` - Collection detail, tab Documentation
  * has tabs, as routes

* `/ui/repo/:selectedRepo/:namespace/:collection/content` - Collection detail, tab Contents
  * links go to `/ui/repo/:selectedRepo/:namespace/:collection/docs`
  * has tabs, as routes

* `/ui/repo/:selectedRepo/:namespace/:collection/import-log` - Collection detail, tab Import log
  * has tabs, as routes

* `/ui/namespaces` - Namespaces
  * menu item
  * links go to `/ui/repo/:selectedRepo/:namespace`

* `/ui/repo/:selectedRepo/:namespace` - Collections under a namespace
  * linked from `/ui/namespaces`, breadcrumbs under namespace
  * links go to `/ui/repo/:selectedRepo/:namespace/:collection`

* `/ui/my-namespaces` - My Namespaces
  * menu item
  * links go to `/ui/repo/:selectedRepo/my-namespaces/:namespace`
  * has a "Create" modal

* `/ui/repo/:selectedRepo/my-namespaces/:namespace` - My Collections under a namespace
  * linked from `/ui/my-namespaces`
  * conflict between `:namespace=my-namespaces/:collection=whatever` vs `my-namespaces/:namespace=whatever`
  * has an "Upload Collection" modal, links to `/ui/my-imports?namespace=:namespace`
  * has an "Edit Namespace" action, links to `/ui/my-namespaces/edit/:namespace` (no repo)
  * has an "Imports" action, links to `/ui/my-imports?namespace=:namespace`
  * has tabs, as params
    * Collections
      * has an "Upload new version" modal, links to `/ui/my-imports?namespace=:namespace`
      * links go to `/ui/repo/:selectedRepo/:namespace/:collection` (no my-namespaces)
    * CLI Configuration
  * also available on `/ui/my-namespaces/:namespace` (bug?)

* `/ui/my-namespaces/edit/:namespace` - Edit a namespace
  * linked from `/ui/repo/:selectedRepo/my-namespaces/:namespace`, `/ui/my-namespaces/:namespace`
  * has tabs, as params
    * Edit details
    * Edit resources
  * Save/Cancel links go to `/ui/my-namespaces/:namespace`

* `/ui/my-namespaces/:namespace` - My Collections under a namespace (alias)
  * identical to `/ui/repo/:selectedRepo/my-namespaces/:namespace`
  * linked from `/ui/my-namespaces/edit/:namespace`

* `/ui/my-imports?namespace=:namespace` - Imports filtered by namespace
  * linked from `/ui/repo/:selectedRepo/my-namespaces/:namespace`, `/ui/my-namespaces/:namespace`, 
  * links go to `/ui/repo/:selectedRepo/:namespace/:collection`

* `/ui/repositories` - Repository Management
  * menu item
  * has tabs, as params
    * Local
      * links to `/ui/token`
    * Remote
      * has an "Edit"/"Configure" modal

* `/ui/token` - Token Management
  * menu item "API Token"
  * linked from Local `/ui/repositories`

* `/ui/approval-dashboard` - Approval dashboard
  * menu item "Approval"
  * links go to `/ui/repo/:selectedRepo/:namespace/:collection`
  * has an "View Import Log" action, links to `/ui/my-imports?namespace&collection&version`

* `/ui/containers` - Container Registry
  * menu item
  * TODO

* `/ui/users` - Users
  * menu item
  * TODO

* `/ui/group-list` - Groups
  * menu item
  * TODO

* `/ui/settings/user-profile` - User menu > My Profile
  * dropdown item
  * TODO