Expense Tracker and Budget Planner

A simple web app to track monthly income, expenses, savings and investments. Set how much of your income to save and invest, and the app shows your targets, progress and remaining balance.

Features --->
Add income, expenses, 
savings and investments
Set save % and invest % (spending limit is calculated for you)
Dashboard with earned, saved, spent, invested and remaining balance
Progress bars, advice and a last 6 months table
Month picker to view any month
Data stays saved after restart


Built with --->
Java 17, Spring Boot, Spring Data JPA, H2 database, HTML, CSS and JavaScript


How to run --->
Install JDK 17 or newer.
Open a terminal in the folder that contains pom.xml.
Run:
.\mvnw.cmd spring-boot:run

(On Mac or Linux use ./mvnw spring-boot:run)


When you see Started ExpenseTrackerApplication, open http://localhost:8081
Remaining balance
Remaining balance = Income - Saved - Invested - Spent
Author

Bharath Bodapati
