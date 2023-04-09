# Analyzer

The analyser is a core functionality of i18n-studio. We distinguish here between two different forms of analyses:

## Soft Analysis

The Soft Analysis compares all translation files with each other, and checks whether the number of keys is identical. If this is not the case, a corresponding value is written to the analysis results.

This form of analysis is relatively performant because it does not compare every key. However, not every error can be found with this method.

## Hard Analysis

The Hard Analysis compares all translation files with each other and checks whether the keys match.

This form of analysis is more resource hungry. However, any error can be found with this method.