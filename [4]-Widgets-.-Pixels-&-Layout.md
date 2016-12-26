# How to Add Properties to Widgets 

* MainActivity.java
 * import android.graphics.Color;
 * myLayout.setBackgroundcolor(Color.BLUE);
 * myButton.setBackgroundcolor(Color.GREEN);
 * myButton.setText("Click Here");
 * RelativeLayout.LayoutParams buttonDetails = new RelativeLayout.LayoutParams{ RelativeLayout.LayoutParams.WRAP_CONTENT RelativeLayout.LayoutParams.WRAP_CONTENT };
 * buttonDetails.addRule(RelativeLayout.CENTER_HORIZONTAL);
 * buttonDetails.addRule(RelativeLayout.CENTER_VERTICAL);
 * myLayout.addView(myButton, buttonDetails);

* content_main.xml
* one advantage using Java create UI ... dynamic changing

# How to Add Multiple Widgets

* MainActivity.java
 * import android.widget.EditText;
 * EditText username = new EditText(this);
 * myButton.setId(1);
 * username.setId(2);
 * RelativeLayout.LayoutParams usernameDetails = new RelativeLayout.LayoutParams{ RelativeLayout.LayoutParams.WRAP_CONTENT RelativeLayout.LayoutParams.WRAP_CONTENT };
 * usernameDetails.addRule(RelaytiveLayout.ABOVE,myButton.getID());
 * usernameDetails.addRule(RelaytiveLayout.CENTER_HORIZONTAL);
 * usernameDetails.setMargins(0,0,0,50);
 * myLayout.addView(username, usernameDetails);

# How to Convert DIP to Pixels

* MainActivity.java
 * import android.context.res.Resources;
 * import android.util.TypeValue;
 * using pixel (different devices have different resolution...) -> density independence pixel (DIP)
 * Resources r = getResources();
 * int px = (int) TypeValue.applyDimension(TypeValue.COMPLEX_UNIT_DIP,200,r.getDisplayMatrics());
 * username.setWidth(px);

# Understanding Layout : Grid Layout 

* open New Project 
* Palette
 * GridLayout
 * Button (row 0 , column 0) -> Text (CENTER)
 * Button -> Text (LEFT)
 * Button -> Text (RIGHT)
 * Button -> Text (RIGHT)
 * Green Bar to Shift Row and Col
 * Out of Range not accept in Grid Layout , drop place matter
 * Span -> Just Drag it