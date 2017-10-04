Make sure you test using the [example app](https://github.com/Vydia/ReactNativeBackgroundUploadExample):
1. iOS and Android devices and simulators
1. Both raw and multipart uploads

Once everything is good, you can publish.  To publish:
1. Ensure all your updates are committed and in master.
1. Bump the version in `package.json`.
1. Add a tag.  Example (just replace 4.1.0 with the actual version): `git tag -a v4.1.0 -m "v4.1.0" && git push origin v4.1.0`
1. Add a release in github
1. `npm publish`


