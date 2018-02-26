Welcome to the Jobless wiki!

Name of the Application: JOBLESS

Application's icon
 
[[Images/logo.png]]

The purpose of the application is to provide information about unemployment compensation rate in case people: lost their jobs; were laid off from work;  were working part time, due to reducing the work hours by the employer. 
Our goal is to provide user friendly interface, with clear design and  outstanding performance. This application would help the people to calculate unemployment compensation, furthermore, it would display the total amount of weeks to collect benefits, weekly amount and the total amount for the current base year. Also if the person does not cover the requirements, we will display a message to the user that he is not eligible for benefits.

The calculation is base on the information provide by the Department of Labor and Workforce Development. We are using in our calculations the current year unemployment maximum benefit - $677.00 as an upper bound, maximum weekly benefit for part time workers’ - $896 as an upper bound, the amount of weekly earnings required to establish a base weeks (earning less than $168 per week does not count as work week - base week)  in order to eligible for unemployment benefit- $168, the minimum number of base week - 20, in case the claimant did not earn more than $8400 for the period for which he is applying. The Department of Labor and Workforce Development breaks the calendar year on 4 quarters and they calculate the unemployment compensation base on what the person  earned in pass years:  applying quarter minus 1 year and 3 months - this is the starting point and from there, the next 12 months create the base year. We are using the following calculation to retrieve the person’s unemployment benefit: 60 percent of total income, which is  divide on the total amount of base week(week where the income is more than $168.00). The result is the the weekly benefit rate.

When the application is installed and started for a first time,  a global class would be created(we use MVC pattern). The global glass is created before the main activity, so it is visible to all activities and classes in this application.The class stores temporary the user information which can be dynamically change during the application run time and also holds methods which are implement by the most of the activities, plus all the methods necessary for the calculation of the final result. 

The first displayed screen is the home screen will few options to: new estimate button, previous estimate button and draft button if we have any saved draft.  When the user clicks on the new estimate button a new screen will be display with option to the user to enter his personal information, if the user click on the draft button the same screen will be display with the saved information. The previous estimate button displays an screen with the final result. The designs of all screens in the application are similar. Each screen has an action bar with a going back option and next option which are displayed. In addition to this we have a graphic icon menu, which holds exit and save options (the save option saves the user information in a database). Their is only one difference between the new estimate screen and the previous screen - on the action bar, instead of the next option we have edit option. If the user selects the edit option, the new estimate will be display with filled fields which can be edited. 

[[Images/main_page.jpg]]

The new estimate screen holds the following options to the user: entering first name (EditText), second name(EditText), date of birth (DatePickerDialog), gender (EditText) and selecting the job’s count number for the last year and a half. The job’s count can be selected by clicking on one of the buttons, as a result the background and text color will change to indicating that they were been clicked. The user also have an option to enter the job’s names by clicking on the  enter job’s names button. This would cause an alert dialog  to be display with a custom view, where the user can enter and save the job’b names, furthermore ,they will be dynamically added to a list view with the functionality  to be edit be clicking on them). If the user does not enter any names we will autogenerate default names base on the job’s count number, for instance: Job1, Job2.

[[Images/second_page.png]]

The third screen has an list view which displays the job’s names, invisible TextView and invisible button. We display the TextView when the user did not select any job’s count number on the previous screen with a text saying: No Jobs Added. The button will be display when the user is done entering the jobs details. The list view here is a custom view with a TextView and couple ImageViews. The TextView holds the text with the job’s name, one of the image views is the right arrow and also we have done sign which will be visible only when the user completes the information for that specific job. On this screen if the user clicks on the  job name a new screen will be display. 

[[Images/jobs-list.png]]

The follow screen will prompt the user to enter his job position and the first and last day of work. We use Date Format Class here to validate the dates if they are correct and most important the last day of work can not be before the first date of the base year. If this is true, the job is not part of our calculation and we will display a message saying that the job is not eligible for compensation. Also this is true also if the start day of work is after the last day of the base year.

[[Images/enter_job_info.png]]

Important thing here is the payment type, because base on that we will create the income date intervals, which will be displayed on a separate screen as list view where the user can enter the correspondent income. This screen also will have done button. Clicking that button will call a method which will store the information entered by the user for the final calculations, furthermore the screen with the job’s names will be displayed again where the job will be mark as complete. Moreover, the user can continue the entering the information for the other jobs, if any or he can edit the previous entered information . When the user is done entering the information for all job’s a button called estimate unemployment compensation will be displayed. By clicking on this button, the unemployment compensation will be calculated and a screen called “previous screen” will be displayed with the result information. Here the user can save his result as a complete estimate to the database. 

[[Images/final_page.png]]

As conclusion after testing the application (simulate common mistakes) we can state that this application has simple design, it is  user friendly and perform immaculate calculations. This application will help many people who suffer with the complicity of the calculation. Also in case of mismatch between the amount provided by the Department of Labor and Workforce Development and the amount calculated by the application, the person can file a claim, which can help to determinate the correct benefit amount.
