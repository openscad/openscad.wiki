Experimental features are meant to give early access to new or changed functionality while the features are still not fully committed. This means there can still be changes to input parameters, output results or anything related to the functionality. It might even happen the feature is never published in a release, although that is not the intention.

## How does it work from user perspective

The preferences dialog of the development snapshot builds has an additional tab called `Features` which lists all available experimental features with a checkbox to enable/disable this feature.

From command line experimental features can be enabled via the `--enable` option.

## Defining a new experimental feature

All experimental features are defined in `feature.{h,cc}`. Adding a new entry is as simple as listing a new definition in the header file `feature.h`
```
  static const Feature ExperimentalTextMetricsFunctions;
```
and initializing this object in `feature.cc`
```
  const Feature Feature::ExperimentalTextMetricsFunctions("textmetrics",
        "Enable the <code>textmetrics()</code> and <code>fontmetrics()</code> functions.");
```
The first string is the key used in the `--enable` command line option and the UI configuration file / registry entry
```
[feature]
textmetrics=true
```
