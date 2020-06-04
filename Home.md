## TensorFlow Compatibility

Since its 1.13 release, TensorIOTensorFlow is versioned so that its major.minor release matches that of the TensorFlow build which it vends. If you require a specific build of TensorFlow, use this table to lock TensorIOTensorFlow to a version that targets the desired build.

<table>
<tr><th>TensorIOTensorFlow</th><th>TensorFlow</th></tr>
<tr><td>v1.13</td><td>v1.13</td></tr>
<tr><td>v1.15</td><td>v1.15</td></tr>
<tr><td>v2.0</td><td>v2.0</td></tr>
</table>

Patch updates with a major.minor release will continue to target that version of TensorFlow and usually include changes to the ops that are compiled into the build but may also include patch updates to that release of TensorFlow. 

Our on-device build of TF 1.15 is compatible with models built through TF 2.0 while our on-device build of TF 2.0 is compatible with models built through TF 2.2

TensorIOTensorFlow v2.0 will be the last foreseeable major.minor update to this pod, Support for building the full version of TensorFlow for iOS has been completely removed from the TensorFlow repository as of r2.1.

~

Last Updated 6/4/20