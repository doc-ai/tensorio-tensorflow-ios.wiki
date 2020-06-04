## TensorFlow Compatibility

Since its 1.13 release, TensorIOTensorFlow is versioned so that its major.minor release matches that of the TensorFlow build which it vends. If you require a specific build of TensorFlow, use this table to lock TensorIOTensorFlow to a version that targets the desired build.

<table>
<tr><th>TensorIOTensorFlow</th><th>TensorFlow</th></tr>
<tr><td>v1.13</td><td>v1.13</td></tr>
<tr><td>v1.15</td><td>v1.15</td></tr>
<tr><td>v2.0</td><td>v2.0 - v2.2</td></tr>
</table>

Patch updates with a major.minor release will continue to target that version of TensorFlow and usually include changes to the ops that are compiled into the build but may also include patch updates to that release of TensorFlow. 

A release that targets TensorFlow 2.0 is in progress and is hopefully forthcoming.

~

Last Updated 6/4/20