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

# How to Convert DIP to Pixels

# Understanding Layout : Grid Layout 