# Sharing file in android (Requesting App)

### :blue_book: **Step 1** create new project

  Use android studio to create android phone project (blank)

### :green_book: **Step 2** Config sharing file in `AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.ngocduyen.demo2">
    <!--<uses-permission android:name="android.permission.INTERNET" />-->
    <!--<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />-->
    <!--<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />-->
    <!--<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />-->
    <!--<uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />-->
    <!--<uses-permission android:name="android.permission.CHANGE_NETWORK_STATE" />-->
    <!--<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />-->
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

:pushpin: Read more code of file `AndroidManifest.xml` at [here](https://github.com/ngocduyen1902/sharing-file/blob/master/demo2/app/src/main/AndroidManifest.xml)

### :orange_book:**Step 3** Config file  `MainActivity.java`

##### :one: Modify *MainActivity.java* follow:

 After create project, we require library needed and implements class MainActivity for app

```java
package com.example.ngocduyen.demo2;
import android.content.Intent;
import android.database.Cursor;
import android.net.Uri;
import android.os.ParcelFileDescriptor;
import android.provider.OpenableColumns;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.util.Log;
import android.view.View;
import android.widget.Button;
import android.widget.ImageView;
import android.widget.TextView;
import android.widget.Toast;

import java.io.BufferedInputStream;
import java.io.BufferedOutputStream;
import java.io.File;
import java.io.FileDescriptor;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;

public class MainActivity extends AppCompatActivity implements View.OnClickListener {
    ...........
    // Code here
    ...........
}
```

##### :two: create funcion `requestFile()`

This function help we send request to app `Demo1 (Sharing app)` to get data we need.

```java
....

protected void requestFile() {
    mRequestFileIntent = new Intent(Intent.ACTION_PICK);
    mRequestFileIntent.setType("image/jpg");
    startActivityForResult(mRequestFileIntent, 0);
}

```


##### :three: define function `onActivityResult()`

Function help web handle data geted form app `Demo1 (Sharing app)`, web can get basic file info 
(Ex: file name, file size, file type,...) And show this data to screen

```java
....

public void onActivityResult(int requestCode, int resultCode, Intent returnIntent) {
        if (resultCode != RESULT_OK) {
            return;
        } else {

            // Get the file's content URI from the incoming Intent
            Uri returnUri = returnIntent.getData();
            //Lấy Loại file
            String mimeType = getContentResolver().getType(returnUri);

            Cursor returnCursor = getContentResolver().query(returnUri, null, null, null, null);
            // Lấy file name
            int nameIndex = returnCursor.getColumnIndex(OpenableColumns.DISPLAY_NAME);
            // Lầy file size
            int sizeIndex = returnCursor.getColumnIndex(OpenableColumns.SIZE);
            returnCursor.moveToFirst();

            TextView nameView = (TextView) findViewById(R.id.txtFileName);
            ImageView imgImg = (ImageView) findViewById(R.id.imgImage);

            nameView.setText("File name: " + returnCursor.getString(nameIndex));
            nameView.append("\n\nFile size: "+ returnCursor.getLong(sizeIndex));
            nameView.append("\n\nFile type: "+ mimeType);
            imgImg.setImageURI(returnUri);
        }
    }
....
```

:pushpin: Read more code of file `MainActivity.java` at [here](https://github.com/ngocduyen1902/sharing-file/blob/master/demo2/app/src/main/java/com/example/ngocduyen/demo2/MainActivity.java)



### :notebook: **Step 4** Config file  *activity_main.xml*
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
