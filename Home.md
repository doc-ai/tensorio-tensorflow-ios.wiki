# Submitting to Cocoapods

Run `pod spec lint` to ensure you have no errors. You must use *spec lint* instead of *lib lint* as the latter lints the pod locally but this pod uses a remote source that contains the actual contents.

If the spec lints correctly, run `pod trunk push TensorIOTensorFlow.podspec` to push to the cocoapods trunk.