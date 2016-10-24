![](http://www.linuxuser.co.uk/wp-content/themes/linuxuser/images/logos/dark.png)

If you're a Linux user you may encounter the following issue while trying to download a generator :

> Error: EACCES: permission denied, access '/usr/local/lib/node_modules'

> npm ERR!     at Error (native)

> npm ERR!  { [Error: EACCES: permission denied, access '/usr/local/lib/node_modules']

> npm ERR!   errno: -13,

> npm ERR!   code: 'EACCES',

> npm ERR!   syscall: 'access',

> npm ERR!   path: '/usr/local/lib/node_modules' }

This issues is caused by the fact that npm is installing with wrong user permissions.
To resolve the issue you can type

`sudo chown -R $(whoami) $(npm config get prefix)/{lib/node_modules,bin,share}`

This will change the permissions of the sub-folders used by npm and some other tools (lib/node_modules, bin and share)
if this doesn't work, you can do 
`sudo chown -R $USER /usr/local`
and it'll will work.

By [Ethernum](https://github.com/ethernum)