* `/ui/repo/:selectedRepo/` - Collections
  * menu item
  * links go to `/ui/repo/:selectedRepo/:namespace/:collection`

* `/ui/repo/:selectedRepo/:namespace` - Collections under a namespace
  * linked from `/ui/namespaces`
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


* `/ui/repo/:selectedRepo/my-namespaces/:namespace` - My Collections under a namespace (2 tabs, also available on `/ui/my-namespaces/:namespace`, some links go there)
  * conflict between `:namespace=my-namespaces/:collection=whatever` vs `my-namespaces/:namespace=whatever`

* `/ui/namespaces` - Namespaces .. links go to `/ui/repo/:selectedRepo/:namespace`
* `/ui/my-namespaces` - My Namespaces .. links go to `/ui/repo/:selectedRepo/my-namespaces/:namespace`

