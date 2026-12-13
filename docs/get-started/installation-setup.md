# Installation & Setup
Super Table has been [retired](https://verbb.io/blog/so-long-super-table) for Craft 5. When you upgrade a site with Super Table from Craft 4 to Craft 5, its Super Table blocks are migrated to entries, the same as Matrix blocks.

The fields themselves stay as Super Table fields until you convert them to Matrix fields. Once the upgrade has finished, run the following command from your Craft project’s directory:

```shell
php craft super-table/migrate
```

The command updates your project config, so run it in an environment that allows admin changes, then deploy the updated project config to your other environments.

Read the [blog post](https://verbb.io/blog/so-long-super-table) for further detail.
