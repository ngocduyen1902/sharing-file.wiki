# Sharing file in android (Sharing App)

### :blue_book: **Step 1** create new project

  Use android studio to create android phone project (blank)

### :green_book: **Step 2** config sharing file in `AndroidManifest.xml`

```xml
...
<intent-filter>
<action android:name="android.intent.action.SEND_MULTIPLE" />
    <category android:name="android.intent.category.DEFAULT" />
    <data android:mimeType=“*/*" />
</intent-filter>
...

```

:pushpin: Read more code of file `AndroidManifest.xml` at [here](https://github.com/ngocduyen1902/sharing-file/blob/master/demo1/app/src/main/AndroidManifest.xml)

### :orange_book:**Step 3** config file  `MainActivity.java`

##### :one: Modify *MainActivity.java* follow:

  After create project, we require library needed (Impotant is **import android.support.v4.content.FileProvider**)
and implements class MainActivity for app


```java
package com.example.ngocduyen.demo1;
import android.app.Activity;
import android.content.Context;
import android.content.Intent;
import android.net.Uri;
import android.support.v4.content.FileProvider;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.util.Log;
import android.view.View;
import android.widget.AdapterView;
import android.widget.ArrayAdapter;
import android.widget.Button;
import android.widget.ListView;
import android.widget.Toast;

import java.io.File;
import java.util.ArrayList;



public class MainActivity extends AppCompatActivity implements View.OnClickListener {
    ...........
    // Code here
    ...........
}
```

##### :two: Get list file and show list file be sharing

  Use function `getFilesDir()` to get diretory of file in app `Demo1 (Sharing app)`. Define new object file in android to handle files in this diretory. Show list file in view

```java
....

// Bước 2: Lấy danh và hiển thị sách file chia sẻ vào listview
mPrivateRootDir = getFilesDir();
mImagesDir = new File(mPrivateRootDir, "images");
mImageFiles = mImagesDir.listFiles();
....
```



##### :three: Use *FileProvider* to generate URL

Use method `getUriForFile()` of Class `FileProvider` to generate uri for
files We get in the previous step 

```java
....

// Bước 3: Tạo URI sử dụng FileProvider
Uri fileUri = FileProvider.getUriForFile(
            MainActivity.this,
            "com.example.ngocduyen.demo1.fileprovider",
            requestFile);
....

```

##### :four: Implement Intent with constant ACTION_RETURN_FILE

Define new [Intent](https://developer.android.com/reference/android/content/Intent.html) to set temporary permissions for this url

```java
....

// Bước 4: Khởi tạo Intent
Intent mResultIntent = new Intent("com.example.ngocduyen.demo1.ACTION_RETURN_FILE");
....

```

Use function `addFlags()` of Class `Intent` to grant permissions for this url 

##### :five: Grant temporary permission for Intent

```java
....

// Bước 5: Cấp quyền tạm thời
mResultIntent.addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION);
....

```
##### :six: Sharing file when have request from other app

Use method `setDataAndType()` to assign data need handle to intent be created in previous step

Assign this intent to result when have request of other app `Demo2 (Requesting App)`

```java
....

// Bước 6: Chia sẻ file khi “Requesting App” gởi yêu cầu.
mResultIntent.setDataAndType(fileUri, getContentResolver().getType(fileUri));
MainActivity.this.setResult(Activity.RESULT_OK, mResultIntent);
....
```

##### :seven: Get file and show in requesting

Finish process and return value for `Requesting App`

```java
....

// Bước 7: Quay lại “Requesting App”
finish();
....

```

:pushpin: Read more code of file `MainActivity.java` at [here](https://github.com/ngocduyen1902/sharing-file/blob/master/demo1/app/src/main/java/com/example/ngocduyen/demo1/MainActivity.java)


### :notebook: **Step 4** config file  *activity_main.xml*
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.example.ngocduyen.demo1.MainActivity"
    android:orientation="vertical">

    <ListView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:id="@+id/listView"
        android:layout_weight="1" />

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Done"
        android:id="@+id/btnDone"
        android:layout_gravity="right" />
</LinearLayout>

```