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

# Understanding Layout : Grid Layout 