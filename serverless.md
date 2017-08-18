https://serverless.com/

Trouble Shooting
----------------

If run `$ serverless deploy` without `npm install`, error messages like below has shown. (v1.12.0)

```
Unable to import module 'campaigns': Error
at Function.Module._load (module.js:417:25)
at Module.require (module.js:497:17)
at require (internal/module.js:20:19)
at Object.<anonymous> (/var/task/campaigns.js:1:78)
at Module._compile (module.js:570:32)
at Object.Module._extensions..js (module.js:579:10)
at Module.load (module.js:487:32)
at tryModuleLoad (module.js:446:12)
at Function.Module._load (module.js:438:3)
```

https://github.com/serverless/serverless/issues/4075
