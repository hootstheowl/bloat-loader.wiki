## Import Syntax:

### Importing Modules

Import a single member of a module:
`import { myMember } from 'my-module';`

Import multiple members of a module:
`import { foo, bar } from 'my-module';`

Import a member with a more convenient alias:
`import { reallyReallyLongModuleMemberName as shortName } from 'my-module';`

Import an entire module's contents:
`import * as myModule from 'my-module';`

Import multiple members of a module with aliases:
`import { reallyReallyLongModuleMemberName as shortName, anotherLongModuleName as short } from 'my-module';`

Import an entire module for side effects only, without importing any bindings.
`import 'my-module';`

###Importing Defaults

Directly import the default:
`import myDefault from 'my-module';`

Default import declared first, with wildcard applied to alias:
`import myDefault, * as myModule from 'my-module';`

Default import declared first, with specified 
`import myDefault, { foo, bar } from 'my-module';`