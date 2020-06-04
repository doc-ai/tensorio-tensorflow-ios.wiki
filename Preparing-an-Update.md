## Prepare the Framework

There is a *source* directory associated with this pod which is not checked into the repo. That directory is the working directory for the following commands.

After generating a new build of TensorFlow, replace *TensorIO-TensorFlow-2.0/Frameworks/tensorflow.framework/tensorflow* with the new version of the library. Make sure it is named *tensorflow* and `chmod +x` it.

Tarzip the entire *TensorIO-TensorFlow-2.0* folder, versioning the target filename, for example, with:

```
tar -czvf TensorIO-TensorFlow-2.0_0.tar.gz TensorIO-TensorFlow-2.0
```

Upload that file to the tensorio-build GCS bucket and make the file publicly accessible on GCS.

You should also upload the *tensorflow* lib to the same bucket. There will already be a file named *tensorflow*, which is used in the current version of the framework. Rename that file, versioning it, and update the current build of *tensorflow*. Make that file is publicly accessible as well.

## Update the Podfile

In the *pod* directory that contains this repository, update the *TensorIOTensorFlow.podspec*:

Update `s.version`

Update `s.source` to point at the GCS upload

## Submit to Cocoapods

From the *pod* directory, run:

```
$ pod spec lint
$ pod trunk push TensorIOTensorFlow.podspec
```

You must use *spec lint* instead of *lib lint* as the latter lints the pod locally but this pod uses a remote source that contains the actual contents.

In some cases it may be necessary for you reset the cocoapods cache or sync with trunk in order to see your update. Some or all of the following may be required:

```
$ rm -rf "${HOME}/Library/Caches/CocoaPods"
$ pod cache clean --all
$ pod repo update
```

In extreme cases the Cocoapods CDN may not be updating correctly at all, in which case you can add the following to the top of podfiles for projects that require immediate access to the update. Be sure to remove the line later:

```rb
source 'https://github.com/CocoaPods/Specs.git'
```

~

## When TensorIOTensorFlow is in Development

If you are testing a development branch of TensorIOTensorFlow prior to its release you will need to refer to its Podspec directly. For example:

```rb
target 'ExampleApp' do

  pod 'TensorIOTensorFlow', podspec: 'https://raw.githubusercontent.com/doc-ai/tensorio-tensorflow-ios/r2.0/TensorIOTensorFlow.podspec'

end
```

Last Updated 6/1/20