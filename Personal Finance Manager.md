# Personal Finance Manager

###### A personal finance management application built with Python and wxPython. The program provides a set of tools to help users manage taxes, track stock prices, and handle accounts efficiently.

#### Features:

•	Login/Registration System: Users can create an account, log in, and recover forgotten passwords.

•	Tax Calculator: The app allows users to calculate taxes using both the old and new tax regimes, applying relevant deductions.

•	Tax History: A history of past tax calculations is saved and can be exported to a PDF format.

•	Stock Tracker: The app provides a real-time stock price tracker for selected companies.

•	Watchlist: Users can add stocks to a personal watchlist and track their prices.

•	Account Management: Users can update their account details or delete their account.

#### Dependencies:

This program requires the following Python libraries:

•	wxPython: For creating the graphical user interface (GUI).

•	matplotlib: For visualizing stock price trends.

•	reportlab: For generating PDF reports.

To install the required dependencies, run:

pip install wxPython matplotlib reportlab

#### File Structure:

•	users.csv: Stores user credentials, security questions, and answers.

•	tax\_{username}.csv: Stores tax calculation history for each user.

•	watchlist\_{username}.csv: Stores the watchlist of stocks for each user.

Running the Application

To run the application, ensure all dependencies are installed and simply execute the program:

python app.py

This will launch the application window where you can register, log in, and use the various features such as tax calculation, stock tracking, and more.









#### Explanation of the Program:

•	wxPython is used to create the graphical user interface (GUI), providing users with an interactive environment for managing their finances.

•	The program supports two tax regimes—Old Regime and New Regime—to calculate taxes based on the user's annual income and deductions.

•	Users can track stocks with predefined values and see their price trends on a graph.

•	The Watchlist feature allows users to keep track of specific stocks, and the Account Management feature lets them update or delete their profiles.

#### Detailed Features:

•	Login \& Registration: A simple login screen allows users to enter a username and password. They can also register for a new account or reset their password if forgotten.

•	Tax Calculation: The app calculates taxes based on user input income and applicable deductions.

•	Tax History: Every tax calculation is saved to a CSV file for the user. The user can also export this data to a PDF report.

•	Stock Tracker: The program tracks a set of predefined stocks. Users can see a plot of their historical prices and add stocks to a personal watchlist for quick access.

•	Account Management: Users can update their username and password or delete their account entirely. Deleting an account removes all associated data, including tax records and

&nbsp;       watchlist         





