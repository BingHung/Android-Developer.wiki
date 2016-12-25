
# Understanding Activity States

* AppCompatActivity
* activity states : onCreate / onDestroy / onPause ...
* print out log information
 * import android.util.Log;
 * private static final String TAG = "MyMssage";
 * Log.i(TAG,"onCreate");

# Example for Changing States

* Code Completion
* onCreate / onStart / onResume / onPause / onStop / onRestart / onDestroy / onSaveInstanceState / onRestoreInstanceState
* Console > Edit Filter Configuration > FilteName > LogTag(MyMessage)
* Run App
 * onCreate -> When App is load (first state of activity , app load up UI ...)
 * onStart -> 
 * onResume ->
* Hit Back Button
 * onPause 
 * onStop -> app stop execution
 * onDestroy -> return resource
* Hit Home Button
 * onPause
 * onSaveInstanceState
 * onStop
* Open from Home
 * onRestart
 * onStart
 * onResume

# Building The User Interface (1)

* Start a new project (Empty Activity)
* TextView
* TextFields (Email , Password)
* Button

# Building The User Interface (2)

* TEXT XML
* pixel -> dp
* resources > strings.xml

# Building The User Interface Using Java

* extends Activity 
* relative layout
 * import android.widget.RelativeLayout;
 * import android.widget.Button;
* Java code to design user interface 