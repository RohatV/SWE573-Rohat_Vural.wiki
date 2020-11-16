# 1. Functional Requirements

***

##  1.1. Sign In & Login / Logout Process
* 1.1.1. In order to sign in, users should provide their username, name, surname, e-mail address and password. 
  > 1.1.1.1. System should reject sign-in attempts with username or e-mail that already in use, by sending a message.
* 1.1.2. In order to log in, users should fill username and password correctly.
* 1.1.3. Users should be able to reset their password by using their e-mail address in case they forget their password.
* 1.1.4. Users shall be able to log-out from the system by a log out button.

## 1.2. Data Management
### 1.2.1 Data fetching
* 1.2.1.1. Users should be able to fetch any data from Twitter by using keywords/Covid19/Trump/Lord of the rings.
  > 1.2.1.1.1 If nothing Twitted about keyword a message should appear on the screen! ("There are no twit about it!")
* 1.2.1.2 User should be able to determine fetching options.
  > 1.2.1.2.1. How many Twitts should be fetched.

  > 1.2.1.2.2. From which country or countries tweets will be fetched ?
* 1.2.1.3. Fetching should be continiously but not automaticly.
### 1.2.2. Data Storing
* 1.2.2.1. Users should be able to store data. 
* 1.2.2.2 Fetched data should be stored with informations listed below
  > 1.2.2.2.1. Keyword

  > 1.2.2.2.2. which user fetched it

  > 1.2.2.2.3. when did it Twitted


### 1.2.3. Data Processing  
* 1.2.3.1 A word cloud should be created from the top 15 words used with the keyword.
* 1.2.3.2 If more than one country is selected for fetching data, fetched data should be divided and word cloud should be created separately.
* 1.2.3.3 Based on word cloud, sentiment analyz should be done.

### 1.2.4. Deleting Stored Data
* 1.2.4.1. A data can be deleted by only user who stored it.
* 1.2.4.2. User should be able to chose deleting data with choosing keywords and twitted time period.

## 1.3. Output-Visualization
* 1.3.1. On the output page there should be a dashboard.
* 1.3.2.On the dashboard, words from word cloud should be display as a chart with numbers that shows how many time it has been used.
* 1.3.3.Twitts should be displayed as text and user should be able to scroll down.
* 1.3.4.If user choose to see change by time, the word cloud charts and sentiment analyz results should be displayed on the screen for each time period,but there should be a time peroiod options for twits whicl will be displayed.


# 2. Non - Functional Requirements
***
* 2.1. Data should stored safely to prevent atacks and information theft.
* 2.2. System language should be English.
* 2.3. There should be a "How to use" page in order to teach how to use API to the new users.