If you do not want all features from CacoCloud you can build a custom front end with the features you need.
For creating a custom build need to check out the latest version from GitHub and call **Grunt** with the parameter `module`.

Valid values are `mail` for the mail component, `feed` for the feed reader, `bookmark` which includes the bookmark manager or `pass` for the password manager.

# Examples

## Build CacoCloud containing just the password manager 

```
grunt --module=pass
```

## Build CacoCloud with the feed reader and the bookmark manager

```
grunt --module=bookmark,feed
```

## Build CacoCloud with all features 

For building CacoCloud with all features you can pass either all modules or no modules to Grunt 

```
grunt --module=bookmark,feed,mail,pass
```

```
grunt --module=
```