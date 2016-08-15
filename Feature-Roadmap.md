## Import Syntax

### Importing Modules

~~Import a single member of a module:~~ -- **Completed 8/12/2016**

`import { myMember } from 'my-module'`

~~Import multiple members of a module:~~ -- **Completed 8/12/2016**

`import { foo, bar } from 'my-module'`

~~Import a member with a more convenient alias:~~ -- **Completed 8/13/2016**

`import { reallyReallyLongModuleMemberName as shortName } from 'my-module'`

~~Import an entire module's contents:~~ -- **Completed 8/15/2016**

`import * as myModule from 'my-module'`

~~Import multiple members of a module with aliases:~~ -- **Completed 8/13/2016**

`import { reallyReallyLongModuleMemberName as shortName, anotherLongModuleName as short } from 'my-module'`

Import an entire module for side effects only, without importing any bindings:

`import 'my-module'`

###Importing Defaults

~~Directly import the default:~~ -- **Completed 08/11/2016**

`import myDefault from 'my-module'`

Default import declared first, with wildcard applied to alias:

`import myDefault, * as myModule from 'my-module'`

Default import declared first, with specified:

`import myDefault, { foo, bar } from 'my-module'`

## Require()

Roadmap to come...