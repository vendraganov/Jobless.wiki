Welcome to the Jobless wiki!

Name of the Application: JOBLESS

Application's icon
 
[[Images/logo.png]]

The purpose of the application is to provide information about unemployment compensation rate in case people: lost their jobs; were laid off from work;  were working part time, due to reducing the work hours by the employer. 
Our goal is to provide user friendly interface, with clear design and  outstanding performance. This application would help the people to calculate unemployment compensation, furthermore, it would display the total amount of weeks to collect benefits, weekly amount and the total amount for the current base year. Also if the person does not cover the requirements, we will display a message to the user that he is not eligible for benefits.

The calculation is base on the information provide by the Department of Labor and Workforce Development. We are using in our calculations the current year unemployment maximum benefit - $677.00 as an upper bound, maximum weekly benefit for part time workers’ - $896 as an upper bound, the amount of weekly earnings required to establish a base weeks (earning less than $168 per week does not count as work week - base week)  in order to eligible for unemployment benefit- $168, the minimum number of base week - 20, in case the claimant did not earn more than $8400 for the period for which he is applying. The Department of Labor and Workforce Development breaks the calendar year on 4 quarters and they calculate the unemployment compensation base on what the person  earned in pass years:  applying quarter minus 1 year and 3 months - this is the starting point and from there, the next 12 months create the base year. We are using the following calculation to retrieve the person’s unemployment benefit: 60 percent of total income, which is  divide on the total amount of base week(week where the income is more than $168.00). The result is the the weekly benefit rate.

When the application is installed and started for a first time,  a global class would be created(we use MVC pattern). The global glass is created before the main activity, so it is visible to all activities and classes in this application.The class stores temporary the user information which can be dynamically change during the application run time and also holds methods which are implement by the most of the activities, plus all the methods necessary for the calculation of the final result. 

The first displayed screen is the home screen will few options to: new estimate button, previous estimate button and draft button if we have any saved draft.  When the user clicks on the new estimate button a new screen will be display with option to the user to enter his personal information, if the user click on the draft button the same screen will be display with the saved information. The previous estimate button displays an screen with the final result. The designs of all screens in the application are similar. Each screen has an action bar with a going back option and next option which are displayed. In addition to this we have a graphic icon menu, which holds exit and save options (the save option saves the user information in a database). Their is only one difference between the new estimate screen and the previous screen - on the action bar, instead of the next option we have edit option. If the user selects the edit option, the new estimate will be display with filled fields which can be edit. 

[[Images/final_page.png]]

[[Images/second_page.png]]

