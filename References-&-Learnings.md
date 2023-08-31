# References:

Initially, the typescript server was giving a warning about some Astro import modules being missing.
``` md
Cannot find type definition file for 'astro/client'.
```
Upon searching, I found out that Astro doesn't work with Yarn's Plug'n'Play. Referencing this [issue](https://github.com/withastro/astro/issues/3450), where I found out that `nodeLinker` needs to be set to `node-modules` with Yarn v2+. Also, they have mentioned this in their [Troubleshooting Documentation](https://docs.astro.build/en/guides/troubleshooting/#using-astro-with-yarn-2-berry) as well.
