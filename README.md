🌍 Travelling Web Application
A beginner-friendly ASP.NET Core MVC project designed to record and display visitor details for a tourism/travelling website. The application allows users to register their visit, give a rating, and view all previously recorded visitors.
-------------------------------------------------------------------------------------------------------------------------------------------

🌟 Overview
This project demonstrates the core concepts of MVC architecture, controllers, models, views, dependency injection, and EF Core with SQLite.
It is built for learning how a complete MVC workflow functions inside a real web application.
-------------------------------------------------------------------------------------------------------------------------------------------

🚀 Key Features
👉 Register any visitor with name + rating
👉 Automatically updates visit count and recent visit date
👉 Displays all visitors in a clean table format
👉 Uses SQLite database (site.db) for storage
👉 Demonstrates dependency injection (IVisitCounter)
👉 Clean folder structure following MVC principles
👉 Beginner-friendly code with easy-to-understand flow
--------------------------------------------------------------------------------------------------------------------------------------------

🛠️ Tech Stack
ASP.NET Core 9.0 (MVC)
C#
Entity Framework Core (SQLite Provider)
Razor Views
Dependency Injection
HTML + Basic Styling
--------------------------------------------------------------------------------------------------------------------------------------------

📂 Project Structure (Simplified)
Controllers/
   └── HomeController.cs        # Handles requests for Index and Register

Models/
   ├── Visitor.cs               # Data structure representing each visitor
   └── SiteModel.cs             # Handles saving + retrieving data

Services/
   ├── IVisitCounter.cs         # Counter interface
   └── PersonalCounter.cs       # Visit counter logic

Views/
   └── Home/
        ├── Index.cshtml        # Shows all visitors
        └── Register.cshtml     # Form to register a new visit

site.db                         # SQLite database
Program.cs                      # Dependency injection + routing setup
---------------------------------------------------------------------------------------------------------------------------------------------

🔄 MVC Workflow (Easy Explanation)
User visits /Home/Register
View displays a registration form
User submits → POST request sent to HomeController
Controller sends data to SiteModel
Model saves data in SQLite
Controller redirects user back to Index view
Index page displays updated visitor list
---------------------------------------------------------------------------------------------------------------------------------------------
📸 Screenshots
1️⃣ All Visitors Page – (Index View)

Displays the list of all recorded visitors with their:
Name
Visit count
Recent visit time
Rating given
<img width="1920" height="1080" alt="Screenshot (189)" src="https://github.com/user-attachments/assets/5de9fb29-7e2c-4cdb-a4fd-97f5a3a568e5" />


2️⃣ Register Visitor Page – (Register View)
This form allows users to enter their name and rate their travel experience.
<img width="1920" height="1080" alt="Screenshot (190)" src="https://github.com/user-attachments/assets/a6e386bb-13d7-43e4-b0ae-e783560b6e1a" />
-----------------------------------------------------------------------------------------------------------------------------------------------

▶️ How to Run the Project
Clone the repository:
git clone <your-repo-url>
Navigate into the folder:
cd TravellingApp
Run the project:
dotnet run
Open in browser:
http://localhost:5000
-----------------------------------------------------------------------------------------------------------------------------------------------

🎯 Purpose of the Project
This project was created to understand:
How MVC works in ASP.NET
How controllers, models, and views communicate
How dependency injection is applied
How SQLite database operates with EF Core
How to structure a beginner-friendly .NET web application

