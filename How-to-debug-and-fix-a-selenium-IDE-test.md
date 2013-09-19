##What can cause a Selenium IDE test to fail?
 
Selenium IDE performs simple operations such as click, select, type something in, wait for element to be present, and verify that an element is present. Each command is a line in Selenium IDE window. When the test fails to run a command that line turns red. Possible reasons for failure include:

1) Selenium IDE can not locate the element because its locator has changed. For example: Selenium IDE was accessing a field by css/xpath and css of the web page has changed. 

2) The element Selenium IDE was waiting to access did not appear on the web page and the operation timed out.
This could happen if response from CLC is slow for some reason such as problems with internet connection or just being "hammered" by too many requests. In this case try running the test on a somewhat slower setting.

3) The element Selenium IDE was trying to access was not created by a previous test. 
For example: In rare cases when a dialog is looping and creating copies of itself, Selenium IDE will access the copy in the background and "run " all the commands in the test without triggering any action, so you will see that the test "succeeded"  and turned green, but it, in fact, failed to execute the action. 

To verify of reason for failure, repeat the test until the failed test case, turn Selenium IDE setting to "slow" and run the failed test case. In the place of failure click pause on Selenium IDE and click on the line of the failed command. The error message might provide clues why the operation failed. While still on the line of the failed command in Selenium IDE, click the "Find" button. If the element fails to highlight in yellow on the web page: Selenium IDE can not access it by the provided locator. 

####If you see the desired field or element on the page, but Selenium IDE fails to access it, you must check the locator to verify if there have been a change in the code that caused the locator to change and then either update the locators in the test or change the UI code to match the old locator.

With Selenium IDE window open right click on the element you need to locate. Selenium IDE will give you a list of options that you can use. If this is not good enough, try inspecting the element with firebug and come up with a locator based on html. 

Tutorials on finding locators for web elements:

http://www.guru99.com/locators-in-selenium-ide.html 

http://www.ministryoftesting.com/2011/04/selenium-commands-locators-explained/

After you find locators that work, edit the test in your branch and run it to make sure that it consistently locates the problem element(s).  

After you successfully updated the test in your branch, file an issue for it in Selenium IDE issue tracker. That way all se34euca users will be notified. Ton issue a pull request refer to  ["Guidelines to contributing to se34euca project"](https://github.com/eucalyptus/se34euca/wiki/Guidelines-to-contributing-to-se34euca-project)





 