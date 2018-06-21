Due to a bug in current AOSP, [`getExternalFilesDirs`](https://developer.android.com/reference/android/content/Context#getExternalFilesDirs(java.lang.String)) is not returning SDCard paths.

To get SDCard root,

- call  [`StorageOptions.getExternalSDCardPaths(context, true, true)`](https://gist.github.com/namenu/4f95249d8d001a89a1b6bc3bd69f68f0#file-storageoptions-java-L21)

To get second partition,

- call `getExternalFilesDir`