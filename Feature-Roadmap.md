## Import Syntax

### Importing Modules

~~Import a single member of a module:~~ -- _Completed 8/12/2016_

`import { myMember } from 'my-module'`

~~Import multiple members of a module:~~ -- _Completed 8/12/2016_

`import { foo, bar } from 'my-module'`

~~Import a member with a more convenient alias:~~ -- _Completed 8/13/2016_

`import { reallyReallyLongModuleMemberName as shortName } from 'my-module'`

Import an entire module's contents:

`import * as myModule from 'my-module'`

~~Import multiple members of a module with aliases:~~ -- _Completed 8/13/2016_

`import { reallyReallyLongModuleMemberName as shortName, anotherLongModuleName as short } from 'my-module'`

Import an entire module for side effects only, without importing any bindings:

`import 'my-module'`

###Importing Defaults

~~Directly import the default:~~ -- _Completed 08/11/2016_

`import myDefault from 'my-module'`

Default import declared first, with wildcard applied to alias:

`import myDefault, * as myModule from 'my-module'`

Default import declared first, with specified:

`import myDefault, { foo, bar } from 'my-module'`

## Require()

Roadmap to come...