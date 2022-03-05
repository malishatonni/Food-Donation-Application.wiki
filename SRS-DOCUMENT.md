**Software Requirement Specification Documents**

**Course Code:**  CSE-327

**Course Name:** Software Engineering

**Semester Name:** Spring’22 

**Project Name:** “AHAR **(আহার)**”- A Food Donating Mobile Application.

**Date of Submission:** 4th March, 2022.

**Section:**  06

**Group No:** 05

**Submitted By:**
1.	Md.Rezowan Khan Rahat
ID- 1922050042
2.	Malisha Rahman Tonni
ID- 1921946042
3.	Md. Abid Hossain Fahim
ID- 1921355042
4.	Al Mehedi Hasan
ID- 1921132042

**Submitted To:**

Dr. Md. Musfique Anwar

Professor, Department of Electrical and Computer Engineering,

North South University.





**1.	Introduction**
***


**1.1.	Purpose**

Food waste is roughly comparable to stealing from the poor. It's a common phenomenon for many people who contribute to the world's food waste problem. According to the most recent United Nations report, 17 percent of the food produced globally each year is wasted. That equates to 1.03 billion tons of food, or one-third of total food consumption. Food waste is not just a sign of contamination, but it also causes a slew of financial problems. Food waste is a serious problem in densely populated countries like Bangladesh. It is abundantly demonstrated by the lanes, roads, trash containers, cafes, wedding ceremonies, and landfills. And food waste leads a country to hunger and malnutrition. And according To Daily Star, Bangladesh was ranked 75th out of 107 qualifying countries in the Global Hunger Index (GHI) 2020, with a score of 20.4. 

The first step toward resolving this issue should be to start small and create a path to reduce food waste. Food Donation is a mission to end hunger and food waste in order to create a world without hunger. The goal of this project is to reduce the amount of food that is wasted and given to those in need.

As a result, we are developing an android-based application through which a person can donate food based on his or her ability, while also allowing organizations or individuals to place requests based on their needs. Because it displays the nearest possible people who need help, this software will make it easier for anyone to donate anything they want in the simplest and least troublesome way possible.



**1.2.	Intended Audience** 

Target audience of our projects are the people who want to donate food and the people who need them. Our first step is to primarily manage donations. The idea is to make it simple to find information about needy families. In addition, the person in need may request a donation. The goal is to either enter or obtain information about a family or individuals. Due to the current surroundings, the application will be an android-based mobile application.

People usually donate to people they know who are in need or to a charitable organization. But this is not always the case. When someone moves to a new city, or when they don't know many people in need, or when they want to help people who are in a more difficult situation. This new concept will give the unfortunate people a better chance of receiving donations via a modern system.

If someone is truly in need, they may not have access to modern technologies. So, we're developing this solution in which anyone with a basic understanding of technology can create a profile for these people by simply providing their location and contact information. Again, this may not be the case for all families; however, this project is intended to assist those who are unable to assist themselves, as well as to encourage people to take action by donating or creating profiles for people they know who may require assistance.


**1.3.	Intended Use**

The following services will be provided by this application: 

**Users**

**1.**	Users (Organizations/NGO’s) who want to provide information.

•	They will be able to create a profile with all of the required information (contact, location, etc.).

•	Add/check reviews.

**2.**	Users who want to donate. 

•	They will have access to profiles based on the criteria they specify. 

•	Add/check reviews.

**Admins**

•	Maintain the whole system via logging in.



**1.4.	Product Scope**

Donating healthy food for human consumption keeps food out of landfills and puts food on the table for needy families and help limiting world hunger. And so does our moto. This web application's goal is to make it easier for people to donate food, especially during this pandemic.

Coming to its benefits, this project has no financial costs because the tools we used to develop this application are all free and open-source. Only time and human effort will be required. However, the second part comes at a high cost. The submission fee is required for submitting the app to a specific app store. In addition, the app's regular maintenance, management of an increased usage, and data storage will incur costs.

In terms of technology, this project is also feasible. All necessary tools are available, and it only takes a reasonable amount of time to learn how to use them. The most basic requirement for using this application is a smartphone. Admins will maintain and monetize the whole system where our users can give/take the donations.
 
Situations like Covid, when many average workers lost their jobs and are in need, this application can make the difference in our society and thus our goal will be achieved.



**1.5.	Risk Definitions**

The web application's usability is limited in some ways. There might be lots of risks and hazards before or after development of our project. The app will be doing the best it can with calculating social impact; however, there will be some serious flaws eventually. 

One issue is that there’s just no good way to measure the true impact of these apps in terms of reduced food waste. We might measure the apps’ success through pounds of food moved. But once the food has been delivered, there’s no way of knowing what happens to it.

Users might raise a question that they have no idea how much of the food recovered is actually consumed versus tossed by our company or recipient for various reasons- like they could technically donate 500 pounds and we have it count as 450 meals.

Misuse or misunderstanding of the app by clients is a common challenge, as well. Some people believe that food sharing apps provide plate scraps rather than food that is left on the buffet table or in the kitchen. Establishments that offer discounted food at the end of the day may be hesitant to use an app for fear that customers will wait until closing time to get their favorite foods rather than dining during regular hours. 

However, scaling appears to be the most difficult issue. Many food-waste apps, particularly those in North America, have a small user base. FlashFood, for example, is currently only available in Canada. BuffetGo is currently available in California and New York. "Share The Meal," an Android application, undergoes from the same issue. So, this is the section where we will be spending the majority of our time.

Another way in which potential impact is limited is that most food-waste apps address food recovery — rerouting surplus food and lef
***
tovers from events. Far fewer help restaurants offer end-of-day discounts or address household food-waste issues such as managing perishables, leaving a window of opportunity that’s not being tapped.

Geography is also an issue. These apps work better in urban areas than the suburbs and rural areas because the population is dense, demand for deliveries is high, and there are many drivers to make deliveries. As a result, rural areas have proven difficult to reach. 

There are lots of pros and cons but until the larger system is fixed, this app may be an important part of closing the gap between abundance and need.



**2.	Overall Description**
***


**2.1.	User Classes and Characteristics**

**2.1.1.	User Classes**

**1.	The Donators:** The donator will be able to view, rate, ask questions and donate the food. Thus, the name, email, donation request login information, and other details should be present for donation requests.

**2.	The Organization:** A representative from the organization will log in to his account with an email and password to accept request and other necessary information. 

**3.	Admin:** The admin can update, maintain the application, and view donors’ details. In order to manage the application properly, the admin's verified information such as id, password, and email will be required.

**4.	Send Request:** The donators can send requests to the organization to donate their food where the donators will be able to see all their necessary information.

**5.	Accept Request:** The organization can accept the request of food donation and send a volunteer to the donor to collect the food.


**2.1.2.	User Characteristics**

 The user is required to have internet access and have a basic understanding of browsing through applications.



**2.2.	User Needs** 

Our Food Donation application “আহার” is a mission to end hunger and no wasting of food to make a hungry-free world. Our android based mobile application revolves around helping the needy by connecting organizations (NGOs) and donors. The donors shall be able to see a plurality of options by which they can donate. The organizations will get the details of the persons wishing to donate via our application, and thus a network is established between donors, people who aid the donors in donating organizations (NGOs), and the actual needy people to whom the donated item is sent. The donor will send the request to the organization to donate the food and the organization will accept the request to collect the food via our mobile application. On the other hand, our admin Admins will maintain and monetize the whole system where our users can give/take the donations through the website. Our mobile application aims to bring about transparency, clarity, and swiftness in the process of donation, thus aiming to mitigate prevailing issues in whatever zone it is possible for us to do so.


**2.3.	Operating Environment**

**2.3.1.	Feature**

After doing the background research, we have found the above-mentioned solutions. All of these solutions have some limitations. In our solution, we not only tried to overcome these problems but also tried to add some new and efficient features. 

•	Using this application, one can donate any amount of food.

•	This app will use Google Maps API for live location sharing.

•	Through this, donors can get detailed information about their donations.

•	Since the application does not receive any payment donation, it makes the whole donation process more-simpler.

•	It will create a network between donors and organizations.

•	The organization, that will receive the donation primarily will be verified by a higher authority before it gets added to the organization list.

•	This app will use google authentication.

•	The donor can donate food to nearest organization or any specified organization they want.


**2.3.2.	Technical Details**

**Software:**

**1.	Android Studio:** It is a standard IDE for android development.

**2.	Postman:** Postman is available as Chrome extension and is used to manage REST calls.

**3.	Microsoft Visual Studio:** Microsoft Visual Studio is an IDE which is used for different types of software development such as websites, web apps, web services, and mobile apps.

**4.	VS Code:** Visual Studio Code can be classed as an integrated development environment (IDE), meaning that developers can write and test code at the same time.


**Backend Framework:**

**1.	ASP.NET CORE:** With ASP.NET Core, we can build web apps and services, Internet of Things (IoT) apps, and mobile backends.

**2.	NODE-JS:** Node-js is primarily used for non-blocking, event-driven servers and used for traditional web sites and back-end API services.

**Database:**

**1.	MY SQL:**  It is a Data Management System. MySQL is used to populate the tables needed in the database.

**2.	Firebase:** Firebase is a Backend-as-a-Service (BaaS) app development platform that provides hosted backend services such as a real-time database, cloud storage, authentication, crash reporting, machine learning, remote configuration, and hosting for static files.


**ORM:**

**1.	Ef Core:** EF Core works with many databases, including SQL Database (on-premises and Azure), SQLite, MySQL, PostgreSQL, and Azure Cosmos DB.


**Languages:**

**1.	Java:** Java is used as the server-side language for most back-end development projects, including those involving big data and Android development.

**2.	Java Script:** JavaScript is a text-based programming language used both on the client-side and server-side that allows you to make web pages interactive.

**3.	C#:** C# can be used to create a number of different programs and applications: mobile apps, desktop apps, cloud-based services, websites, enterprise software and games.


**Third party API:**

**1.	GOOGLE APIs:** Google Cloud APIs are programmatic interfaces to Google Cloud Platform services.

**2.	REST API:** A REST API is an application programming interface that conforms to the constraints of REST architectural style and allows for interaction with RESTful web services.


**Hardware and Organizations:**

**1.	Processor:** A 2.6-Ghz processor, therefore, can run 2.6 billion instructions in a second, while a 2.3-Ghz processor can run 2.3 billion instructions per second.

**2.	RAM:** RAM is essentially short-term memory where data is stored as the processor needs it. This isn't to be confused with long-term data that's stored on hard drive.

**3.	Hard Disk:** It is said to be rigid magnetic disc that stores data. It is located within a drive unit.


**2.4.	Constraints**

•	Our application will be based on android mobile application although the admins will be maintaining the system via website.

•	The donator cannot donate their food instantly after installing the application; they need to be registered and signed in first and then they will be able to donate. Same goes for the users who will be collecting the donation.

•	There will be no voice search command for the use.


**2.5.	Assumptions**

We are assuming that people who will be using this app will have the basic knowledge over internet and android application as well as English, and have a smartphone or any electronic device connected with the internet and support browsers like Chrome, Opera, Mozilla Firefox, etc. User who has no knowledge in the mentioned fields can find help easily by someone who has a smartphone. Also, data charges in Bangladesh are minimum, so we are assuming that consumers will not face any problem regarding data charges. 


**3.	Requirements**

***

**3.1.	Functional Requirements**

**1. Register/Signup**

**Donor:** As a donor, I want a registration system so that I can log in to my account to donate.

**Organization:** As an organization representative, I want a registration system so that I can log in to my account.

**Admin:** Admin can sign up if he gets approval from the admin panel. Only then he will be enlisted in the database and he can log in to the system with his verified information.



**Confirmation:**

•	The new user will sign up by providing an email or phone number and setting up a password. 

•	Password needs to be strong.

•	The Strongness of the password will be rated as well.

•	Password and confirm password don't match.

•	Donors can also use a suggestion password. 

•	Valid user logged in and redirected to the login page.

•	If registration is failed.

•	Display "Email format not right".

•	If the user is already registered.

•	Use another user name.

•	Donors can also sign up by using their Google, Facebook, Twitter and Instagram account. 


**2. Login**

**Donor:** As a donor, I want a login feature so that I can donate food to the organizations through the mobile application. 

**Organization:** As an organization representative, I want a login feature so that I can receive donations for my organization from the mobile application.

**Admin:** As an admin, I want a login feature from the website so that I can maintain the mobile application.

**Confirmation:**

•	Valid user logged in, redirect him to homepage.

•	"Remember me" ticked- ensures automatic login next time.

•	"Remember me" not ticked- forces user to login next time.

•	"Forgot password" ticked- save the new password.

•	The new password can be reset through the OTP code that will be sent to the email or phone number. 

•	Failure.

•	Display " Incorrect user name try again" if the user’s name is incorrect.

•	Display " Incorrect password try again", if the password is incorrect.

•	Display "Did you register yet? Register here", if a user is not registered.

•	Display "Service unavailable try again later" if service isn't available.

•	Account has expired –refer to the renewal page.



**3. Searching Specific Organization:** 
	
**Donor:** As a donor, I want a search option so that I can find specific organizations to donate to.

**Confirmation:**

•	If the organization name is written correctly.

•	A new page will be shown where users can make the donation request.

•	For incorrect organization name.

•	“No organization found” notice will be shown.

•	For similar to the user's searched organization-

•	Suggest the organization.

•	Users can also search an organization by its unique registration number correctly.

•	A new page will be shown where users can make the donation request.

•	For incorrect organization number-

•	“No organization found” notice will be shown.



**4.  Ratings & Review**

**Donor:** As a donor, I need to know the ratings of the organization so that I can trust the service. I also want to review the service I get from an organization.

**Confirmation:**

•	Donors can rate the product between 0 to 5 stars.

•	Donors can see previous ratings as well.

•	Donors can skip the rating interface if they want.

•	Donors can add comments and give reviews to the organization.


**5. Donation Request**


**Donor:** As a donor, I want to make a donation request. 

**Organization:** As a representative of the organization, I want a request accepting feature to receive donors' requests.

**Confirmation:**

•	The donor will make a donation request.

•	If the organization representative accepts the request, the donor will be notified.

•	If the organization representative declined the request, the donor will be notified.

•	The organization representative will have the access to log in.

•	The organization representative panel will find donors' requests.

•	The organization representative will decide whether they will grant the request or not.



**6. Frequently Asked Questions (FAQ)**

**Donor:** As a donor, I want to know more detailed information about the application or contact the admin panel so that I understand how the donation will be processed or how I can complain or solve any issue.

**Admin:** As an admin, I want to help the donors with detailed information so that they can donate without hesitation.

**Organization:** As an organization representatives, if I want to see the policy how the app works or how to complain about any donators and solve any issue, I will look into the FAQ section.

**Confirmation:**

•	Donors and Organizations can see the policy of the app.

•	Donors can ask questions.

•	The admin panel can answer questions as well.

•	Donors can see previously asked questions as well.

•	Donors and organizations can also read articles about the idea and goal of our mobile application.

•	The organization representative can write about their food distribution process.

•	The donors and organizations can contact the admins through live chat and email by clicking Contact us in the subsection of the FAQ.



**7. Leaderboard:**

**Donor:** As a donor, I want a leaderboard so that I get know about other people's donations. 

**Admin:** As an admin, I want to see which donator is contributing more and maintain and update the leader board regularly so that they get more encouraged to donate more.

**Confirmation:**

•	The donor will find him on the leaderboard if he donates more.

•	Admin can see the leaderboard. 

•	The top 5 donators will be rewarded.

•	According to the leaderboard, the donor will receive badges like silver, gold, platinum, etc. 



**8. Finding Nearest Organization:**

**Donor:** As a donor, I want to donate to my nearest organization so that they can collect the food easily and early.

**Admin:** As an administrator, I want all the default donation requests sent to the nearest organization automatically. 

**Confirmation:**

•	Using Google Maps API, the nearest organization will be found.

•	The request will be sent to the nearest organization by live location.

•	 Finding nearest location will be done automatically. 



**9. Live Chat:**

**Donor:** As a donor, I want to contact with the organization about more details after the organization accepted the donation request so that they can reach to me easily.

**Organization:** As an organization, if I get connected with the donors to confirm their exact location or how much food they are going to donate. It will help them to distribute the food among the hungry people.

**Admin:** As an administrator, both donors and organization can contact with me through live chat for any problem so that the admin can help them.

**Confirmation:**

•	There will be live chat option in the mobile application.

•	Both donor and organization can chat with admin if they face any difficulties.

•	Donor and Organization can chat with each other when they send or accept the request.

•	Donors and Organization can share detailed information through live chat.





**3.2.	Non-Functional Requirements**


**Portability:**

The system will be portable and can easily fit on any platform like Android, ios, Mac, Linux, Windows, etc.

**Reliability:**

Our application can work on any operating system. 

**Availability:**

The application will work all the time except the maintenance break.

**Maintainability:** 

Most of the information will be stored in the database and it would be maintained regularly. 

**Security:**

Our application will try to provide the best security. The organization will find donators phone number only after accepting the request. 

 **User-friendly:**

It would be a very simple application. People of all ages and professions will be able to use it because of its simple UI.


**Performance:**

The application will work fast and smoothly.


**Efficient:**

We have used a few data to maintain efficiency. The system won’t lag. 


**Safety:** 

Data in the database of the system should not be lost or damaged.



**Privacy:** 

Personal data will not be disclosed to anyone.



***

***
