## Prepare the Framework

There is a *source* directory associated with this pod which is not checked into the repo. That directory is the working directory for the following commands.

After generating a new build of TensorFlow, replace *TensorIO-TensorFlow-1.15/Frameworks/tensorflow.framework/tensorflow* with the new version of the library. Make sure it is named *tensorflow* and `chmod +x` it.

Tarzip the entire *TensorIO-TensorFlow-1.15* folder, versioning the target filename, for example, with:

```
tar -czvf TensorIO-TensorFlow-1.15_0.tar.gz TensorIO-TensorFlow-1.15
```

Upload that file to the tensorio-build GCS bucket and make the file publicly accessible on GCS.

You should also upload the *tensorflow* lib to the same bucket. There will already be a file named *tensorflow*, which is used in the current version of the framework. Rename that file, versioning it, and update the current build of *tensorflow*. Make that file is publicly accessible as well.

## Update the Podfile

In the *pod* directory that contains this repository, update the *TensorIOTensorFlow.podspec*:

Update `s.version`

Update `s.source` to point at the GCS upload

## Submit to Cocoapods

From the *pod* directory, run `pod spec lint` to ensure you have no errors. You must use *spec lint* instead of *lib lint* as the latter lints the pod locally but this pod uses a remote source that contains the actual contents.

If the spec lints correctly, run `pod trunk push TensorIOTensorFlow.podspec` to push to the cocoapods trunk.

In some cases it may be necessary for you reset the cocoapods cache or sync with trunk in order to see your update. Some or all of the following may be required:

```
$ rm -rf "${HOME}/Library/Caches/CocoaPods"
$ pod cache clean --all
$ pod repo update
```

~

Last Updated 5/26/20