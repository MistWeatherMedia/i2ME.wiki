# Prerequisites

Start by installing the [.NET 6.0 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-6.0.36-windows-x64-installer) from Microsoft's website.

As for installing i2ME, you have two options:
- [Download the latest release](https://github.com/mewtek/MistWX-i2ME/releases/latest) (Usually best for stability)
- [Download the latest artifact](https://github.com/mewtek/MistWX-i2ME/actions) (More up to date, but can be less stable.)

For the majority of use cases, downloading the latest release is the recommended option. However, if for some reason you're having an issue with the latest release, it may be worth seeing if the bleeding edge builds have fixed the issue.

**NOTE:** The bleeding edge builds do not come with the `temp` directory and the empty `config.xml` files typically found in the release builds. You will have to run the executable once for these to generate.

# Configuration

After installing i2ME, you will need to edit the base `config.xml` file in order to run the program. For the majority of use cases, there are only two things to change:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Config>
  <TwcApiKey>REPLACE_ME</TwcApiKey>
  ...
  <MachineProductConfig>C:\Program Files (x86)\TWC\i2\Managed\Config\MachineProductCfg.xml</MachineProductConfig>
  ...
</Config>
```

Replace the ``<TwcApiKey>`` tag with your key for The Weather Company's API. 

The ``<MachineProductConfig>`` key is usually correct, but you may need to change it if you've made any modifications to how the I2 points to data. If, for some reason, you still get an error saying that i2ME can't locate the MachineProductCfg file, you may need to copy you configuration over to a new directory, and point to that instead.

After setting these configuration variables, you should be set to just run the program executable, and it will immediately start generating data for your unit's locations!