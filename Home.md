
1.In root build gradle of your your project , you need the following maven:   

      allprojects {
       repositories {
        google()
        jcenter()
        maven {url "https://jitpack.io"}
       }
     }


2.In build gradle under app folder of your project , add the following dependency:

       dependencies {
       implementation "com.github.Khosrov:IntlPhoneWidget:${rootProject.intlPhoneLibVersion}"
       }

# How to use: 
Place the following view some where in your xml layout where you like to use IntlPhoneWidget 

      <com.boloorian.android.intlphonewidget.IntlPhoneLayout
       android:id="@+id/intl_phoneView"
       android:layout_width="match_parent"
       android:layout_height="wrap_content"
       app:materialDesign="true"
       app:mode="@integer/COMPOSITVIEW"
      />
 

From your code you can get/set user phone number in International format (E164) 
By the `number` property of intl_phoneView , example:

      Val userIntlNumber  = intl_phoneView.number
Or for a setter operation:

      intl_phoneView.number = “+33684111111”


Regional Selection of Phone dropdown is notified by implementing this interface:

     interface ISelectionDelegate {
         fun onSelectRegion(regionItem:RegionItem)
     }
You can retrieve prefix, iso country code or name through RegionItem