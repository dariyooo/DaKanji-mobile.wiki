## Building tan executable

## Android
To build the app as app bundle just invoke
```
flutter build appbundle
```

To obfuscate, save the symbol files and build the app.
```{bash}
flutter build appbundle --obfuscate --split-debug-info=obfuscate_debug_info
```

To build an fat apk:
```
flutter build apk --obfuscate --split-debug-info=obfuscate_debug_info
```

and platform dependent, smaller apk's:
```
flutter build apk --split-per-abi --obfuscate --split-debug-info=obfuscate_debug_info
```